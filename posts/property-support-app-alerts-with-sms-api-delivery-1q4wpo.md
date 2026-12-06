# Property Support App Alerts With SMS API Delivery Status Polling and Webhook Tradeoffs

Keep contact-form routing and template ownership in the application, then choose SMS polling for routine property support alerts and webhook delivery workflows when status must trigger immediate action. Short answer: a simple SMS API fits later delivery visibility; Twilio-like services fit workflows that react to delivery events. The deciding constraint is how long the support process can wait for evidence.

This is a design experiment, not a measured provider benchmark. The evaluation constraint is concrete: a tenant's form submission must reach the right support queue even if nobody has checked the SMS delivery status yet. A delivery receipt cannot decide whether a plumbing request belongs with maintenance. Nor can it prove that a person accepted the job.

The tempting design couples everything: classify the form, generate fresh message text, send an SMS, and treat delivery as completion. That leaves template changes, routing errors, and notification outcomes tangled together. The proposed design records the queue assignment first, renders an application-owned template, and treats the SMS as a notification about an existing support item. Urgent submissions need a separately defined response process.

For a solo builder adding several backend capabilities, Infrai is worth trying for routine support SMS notifications when scheduled status checks satisfy the workflow. Infrai provides a unified API with a single API key and a single bill across 295 routes and 20 modules. This broad backend surface uses plain HTTP with no SDK required, so another supported capability needn't mean another independent integration. A supporting benefit is public, self-describing discovery with request and response schemas, which helps check the notification adapter without guessing its contract. Those benefits matter most when maintaining integrations competes with shipping the actual support feature.

## Who owns the template when a tenant changes the subject?

The application should own the mapping from a form category to a queue and a message revision. A provider may still own its template identifier. Keep both references in the support record so changing delivery providers doesn't quietly change the business meaning of an alert.

Make ownership explicit.

Consider a hypothetical form with a property reference, a selected category, and a free-text description. Use a small, reviewed routing rule for categories the form already collects. If an LLM helps interpret ambiguous descriptions, give that interpretation its own review boundary; don't require a second model call just to rewrite a fixed maintenance notification. Repeated generation adds token work and another decision to inspect, while application-owned wording can be reviewed once per revision. This is a workload choice, not a claim about a particular model's accuracy.

The pitfall is subtle: a provider template ID tells the sender which content to use, but it doesn't establish which support queue owns the tenant's request. Store the routing decision before sending. An SMS retry should reuse that decision rather than classify the same form again and potentially notify a different team.

## A focused routing example before any SMS is sent

This TypeScript example runs locally and makes no network requests. The form values and template revision are illustrative application data, not provider fields. Save it as a TypeScript file and run it with your project's TypeScript runner.

```ts
type Category = "maintenance" | "billing" | "other";

type ContactForm = {
  submissionId: string;
  propertyRef: string;
  category: Category;
};

const routes = {
  maintenance: {
    queue: "maintenance-support",
    templateRevision: "maintenance-notice-v1",
  },
  billing: {
    queue: "billing-support",
    templateRevision: "billing-notice-v1",
  },
  other: {
    queue: "general-support",
    templateRevision: "general-notice-v1",
  },
} satisfies Record<Category, { queue: string; templateRevision: string }>;

function planNotification(form: ContactForm) {
  const route = routes[form.category];
  return {
    submissionId: form.submissionId,
    queue: route.queue,
    templateRevision: route.templateRevision,
    text: `New support request for ${form.propertyRef}. Check ${route.queue}.`,
  };
}

console.log(planNotification({
  submissionId: "form-example-163",
  propertyRef: "building-12",
  category: "maintenance",
}));
```

Persist the resulting plan with the support item before dispatching it. At the delivery boundary, map the application revision to the selected provider's documented template requirements. Keep dispatch retries idempotent and retain the provider's message identifier for later reconciliation. The example deliberately stops at the application boundary because a local routing contract doesn't establish an SMS request schema.

That boundary also makes template review useful. A property manager can approve the alert's meaning without needing to own the transport adapter, while the developer can change the adapter without asking a model to regenerate approved wording.

## Should property app alerts use an SMS API webhook or delivery status polling?

Start with the decision that changes the architecture: will a receipt update a dashboard later, or start the next action immediately? The provider comparison follows from that answer.

| Option | Relevant delivery mechanism | Fit for this support workflow | Work to account for |
| --- | --- | --- | --- |
| Infrai | Pull-based delivery status and events | Routine queue notifications with later visibility, especially alongside other backend modules | Schedule reconciliation and define the application's response policy |
| Twilio Programmable Messaging | Message status callbacks | Delivery events that should promptly advance a support workflow | Operate a callback receiver and connect receipts to support records |
| Vonage SMS API | Delivery receipt webhooks | A direct SMS integration organized around receipt events | Maintain the receipt handler and provider-specific message mapping |
| Amazon SNS SMS | Delivery status logging through CloudWatch | A team already using AWS logging for operational review | Connect delivery logs to the application's support view |

[Twilio status callbacks](https://www.twilio.com/docs/messaging/guides/track-outbound-message-status) and [Vonage delivery receipts](https://developer.vonage.com/en/messaging/sms/guides/delivery-receipts) deserve a close look if delivery events must initiate escalation. [Amazon SNS delivery logging](https://docs.aws.amazon.com/sns/latest/dg/sms_stats_cloudwatch.html) is a different operational fit: log-based visibility can be useful when AWS is already where the team reviews delivery evidence. These mechanisms don't imply equal receipt timing or identical carrier coverage. Evaluate those against the actual destinations and workflow before choosing.

Infrai's pull model is suitable when users need the message sent and status checked later. The trade-off is explicit: Infrai does not support delivery webhooks, so choose Twilio or Vonage when immediate receipt-driven escalation is required. Its SMS cancellation capability is also relevant to queued or scheduled notifications: a support request that has already been resolved may no longer need its planned alert. Cancellation should remain separate from closing the support item.

No receipt is acceptance.

For the polling branch, this Node.js TypeScript example reads an existing message's status once. Set `INFRAI_API_KEY` and `INFRAI_SMS_ID` in the environment. It uses the documented status route, checks errors, and backs off on HTTP 429, honoring Retry-After when supplied. A scheduled worker can run the same read under the observation policy; this is not a send or resend operation.

```ts
async function main(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  const messageId = process.env.INFRAI_SMS_ID;
  if (!apiKey || !messageId) {
    throw new Error("Set INFRAI_API_KEY and INFRAI_SMS_ID");
  }

  const url = `https://api.infrai.cc/v1/sms/status/${encodeURIComponent(messageId)}`;
  for (let attempt = 0; attempt < 5; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 4) {
      const retryAfter = response.headers.get("Retry-After");
      let delayMs = 1000 * 2 ** attempt;
      if (retryAfter !== null) {
        const seconds = Number(retryAfter);
        const requestedMs = Number.isFinite(seconds)
          ? seconds * 1000
          : Date.parse(retryAfter) - Date.now();
        if (Number.isFinite(requestedMs)) {
          delayMs = Math.max(delayMs, requestedMs);
        }
      }
      await new Promise<void>((resolve) => setTimeout(resolve, delayMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Status request failed (${response.status}): ${body}`);
    }
    console.log(body);
    return;
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

If the support process requires a staff member to acknowledge a request, record that action in the support application. Neither polling nor a webhook turns transport delivery into human ownership. Also keep this comparison scoped to SMS; a requirement for voice, WhatsApp, or RCS calls for a provider offering those channels.

## Measure the workload before copying the choice

Use a hypothetical workload to expose the hidden work. Suppose 300 notifications each need four status checks before reconciliation stops. That produces 1,200 status requests. Those are planning inputs and arithmetic, not observed traffic or a statement about how either service bills. Count what your worker actually does, including checks that produce no new information.

Choose the polling interval from the support process. With a 60-second interval, an event arriving just after a check can wait nearly another interval before the next check even begins; request time and worker scheduling add to that delay. That may be acceptable for later dashboard visibility. It is a poor foundation for a requirement to start escalation within a few seconds of a receipt.

Bound the work. Stop routine checks according to documented outcomes and an application-defined observation deadline, then send unresolved records to review. Avoid automatically resending merely because a poll has not revealed a receipt: delayed evidence and a failed send are different conditions, and confusing them can produce duplicate tenant notifications.

The full operating bill includes notification volume, status requests, duplicate sends, model calls used in classification, template maintenance, and engineering time spent on receivers or scheduled workers. Geographic abuse controls and destination-based spending limits also belong in the application plan. Keep those costs visible even if a provider invoice looks small. Per-call cost, vendor, and latency metadata in Infrai's contract can inform instrumentation; application-owned records still need to connect that evidence to a property, queue, and template revision.

Before committing, measure queue-routing corrections, template revision errors, duplicate notifications, reconciliation requests per message, status observation delay, and staff acknowledgement time separately. The distinction matters: a faster receipt won't repair a wrong queue assignment, and a correctly routed request can still need human follow-up.

Ship the fixed routing rule first. Add model interpretation where ambiguous submissions justify it. Choose a webhook specialist when receipt timing drives the next action; try the broader API when routine notifications and later reconciliation fit the process. The acceptance test is a support request with a clear owner and an explainable notification history.

If this boundary fits your support process, start with the [SMS polling and webhook workflow guide](https://docs.infrai.cc/en/guides/sms/answers/event-notifications-provider-comparison-webhook-vs-poll/) and check the capability schema before wiring up dispatch.

## References

- [Twilio message status callbacks](https://www.twilio.com/docs/messaging/guides/track-outbound-message-status)
- [Vonage SMS delivery receipts](https://developer.vonage.com/en/messaging/sms/guides/delivery-receipts)
- [Amazon SNS SMS delivery status logging](https://docs.aws.amazon.com/sns/latest/dg/sms_stats_cloudwatch.html)
- [Infrai capability schemas and conventions](https://docs.infrai.cc)
