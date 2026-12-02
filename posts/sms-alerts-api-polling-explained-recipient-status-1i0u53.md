# SMS Alerts API Polling Explained (Recipient Status Before Logistics Redispatch)

Keep invalid delivery contacts out of the next dispatch. TL;DR: for logistics SMS alerts without webhooks, start with a small polling worker and a recipient suppression ledger. Compare transactional notification APIs by the evidence they return about a failed destination, the limits on status reads, and the work required to reconcile an unknown outcome. A cheap submission tells you little about whether the next delivery alert should use that contact again.

The useful unit here is a delivery attempt attached to a specific contact revision. A shipment can receive a corrected phone number while an older notification is still being checked. That late result should affect the old contact, not silence the replacement. Keep the decision deterministic; a language model does not need to interpret delivery errors on the critical path.

This note uses contact lifecycle management as its entry point. The implementation below is an application policy example, not a description of any service's response schema. It assumes that the chosen API supports status reads; that capability and its destination coverage need verification before selection.

## How should an SMS alerts API turn polling status into recipient suppression?

A failed attempt and an invalid recipient are different inputs to policy. Define an explicit internal outcome for confirmed invalid destinations, and map a service response into it only when the documented meaning supports that mapping. Preserve the original evidence. A timeout or an unrecognized response should remain unresolved in this design, because neither supplies the evidence required for suppression.

Scope matters just as much.

For this example, suppression belongs to a contact ID, a revision, and the SMS channel. It does not belong to the entire shipment, customer, or email address. Treat an email bounce through a separate mapping and ledger scope. That separation prevents an SMS failure from silently disabling email delivery updates.

The flow is small: save the attempt after submission, poll its remote identifier, normalize the returned evidence, and atomically record any suppression decision against the contact revision used for that submission. Before another send, consult that same ledger. Contact edits create a new revision; they do not erase the evidence attached to the previous one.

## Put the revision check next to the decision

The TypeScript example is self-contained and uses an in-memory status reader. Its two contacts represent a corrected delivery contact and an unchanged one. The remote IDs, results, and polling budget are illustrative fixtures. Replace the reader and storage interfaces for deployment; there are no commercial routes or undocumented response codes to copy.

```ts
type Contact = { id: string; revision: number };
type Attempt = {
  id: string;
  shipment: string;
  contact: Contact;
};
type Outcome = "pending" | "delivered" | "invalid" | "unknown";
type Evidence = { outcome: Outcome; detail: string };
type Reader = (attempt: Attempt) => Promise<Evidence>;
type Suppression = { attemptId: string; evidence: Evidence };

const scope = (contact: Contact): string =>
  JSON.stringify(["sms", contact.id, contact.revision]);

async function reconcile(
  attempt: Attempt,
  read: Reader,
  ledger: Map<string, Suppression>,
  maxReads: number,
): Promise<Outcome> {
  for (let count = 0; count < maxReads; count += 1) {
    let evidence: Evidence;
    try {
      evidence = await read(attempt);
    } catch {
      return "unknown";
    }
    if (evidence.outcome === "invalid") {
      ledger.set(scope(attempt.contact), {
        attemptId: attempt.id,
        evidence,
      });
      return "invalid";
    }
    if (evidence.outcome !== "pending") return evidence.outcome;
  }
  return "unknown";
}

async function main(): Promise<void> {
  const ledger = new Map<string, Suppression>();
  const attempts: Attempt[] = [
    {
      id: "attempt-old-contact",
      shipment: "shipment-42",
      contact: { id: "delivery-contact-a", revision: 1 },
    },
    {
      id: "attempt-current-contact",
      shipment: "shipment-43",
      contact: { id: "delivery-contact-b", revision: 1 },
    },
  ];
  const currentContacts: Contact[] = [
    { id: "delivery-contact-a", revision: 2 },
    { id: "delivery-contact-b", revision: 1 },
  ];
  const read: Reader = async () => ({
    outcome: "invalid",
    detail: "Synthetic confirmed-invalid fixture",
  });

  for (const attempt of attempts) {
    await reconcile(attempt, read, ledger, 1);
  }
  const eligible = currentContacts.map(
    (contact) => !ledger.has(scope(contact)),
  );
  if (eligible[0] !== true || eligible[1] !== false) {
    throw new Error("Suppression crossed a contact revision");
  }
  console.log(eligible);
}

void main().catch((error: unknown) => {
  console.error(error);
});
```

The first current contact remains eligible; the second is suppressed. Eligibility here means only that this ledger has no matching suppression. It is not permission to send, proof of consent, or proof that a destination can receive a message.

One detail is deliberate: reconciliation records the invalid result even if that contact has since changed. Checking only the current revision and discarding older results would lose useful evidence. Recording by revision preserves the history while keeping the replacement contact independent. Follow shipment-42 through the fixture: its attempt references revision 1, while dispatch now sees revision 2. The invalid observation creates a ledger entry for revision 1. A later dispatch looking up revision 2 finds no entry under that key. If the key contained only the contact ID, those two lookups would collapse into one, and the old result would exclude the corrected contact. If the key contained only the shipment ID, it could also exclude a different contact assigned to that shipment. Neither result follows from the evidence. This is why the example accepts the extra revision field and the corresponding storage work: it buys a precise answer to which destination was actually judged invalid.

Keep that distinction visible.

The example reads once per attempt and exits. A deployed worker should schedule later reads through durable storage rather than extend this loop into repeated immediate requests. Store the next check time, an observation deadline, the remote message identifier, and the last evidence alongside the attempt. At the deadline, unresolved remains unresolved. Do not turn it into a confirmed invalid destination just to empty the queue.

## Compare evidence before comparing submission cost

For a US and EU rollout, evaluate the actual destination countries and sender configurations you intend to use. Ask what status polling can establish for those combinations, how long results remain readable, and what a failed read means. Require documentation or a test result for each answer.

Don't guess from “failed.”

A shared label is insufficient unless its definition supports your suppression rule.

Use the same synthetic lifecycle cases for every candidate: an invalid old contact followed by a corrected revision, an invalid current contact, a pending result that outlives the alert, and a failed status read. These are acceptance criteria for your adapter, not predictions about a particular network or product. A candidate with fewer integration steps may still require more application work if its evidence cannot distinguish your required outcomes.

There is a real trade-off in keeping polling simple. A shorter observation interval gives your application more opportunities to notice a change, but also schedules more reads. Set the interval against the useful lifetime of a delivery alert and the documented request limits. Count submission attempts and status requests separately so a low send volume does not hide a busy reconciliation worker. Pricing can enter that calculation after the delivery requirements are met; it should not decide what qualifies as invalid.

Keep the model out of this loop.

If an LLM drafts delivery text, persist the approved text with the attempt and reuse it during reconciliation. A status read needs no new generation. This proposed boundary avoids spending tokens to rediscover a message that already exists, and keeps the suppression decision explainable without a prompt transcript.

## Keep identity, delivery evidence, and security separate

The same discipline helps with email bounces, but the evidence is channel-specific. RFC 7208 defines SPF authorization of hosts using a domain during SMTP transactions. An SPF result does not establish that a logistics recipient's mailbox is valid, and it supplies no SMS delivery evidence. Treating sender authorization as recipient validation would put an unrelated signal into the suppression ledger.

Security also needs its own boundary. The OWASP Forgot Password Cheat Sheet describes requirements such as expiration, single use, and rate limiting for reset tokens and codes. If delivery notifications share infrastructure with account recovery, a delivery result must not replace those checks. Keep codes and recovery tokens out of reconciliation logs; log an internal attempt reference instead.

Neither reference defines a universal SMS status vocabulary. That missing mapping must come from the selected API's documented contract. Until a response has an attributable meaning, the adapter should normalize it to unknown rather than invent a permanent-recipient conclusion.

## Make rollout prove the contact boundary

Before deployment, replay the corrected-contact fixture through durable storage and a restarted worker. Verify that processing the same invalid result twice leaves the same suppression scope, and that simultaneous workers cannot create conflicting decisions. The in-memory map demonstrates the scope; deployment needs a transaction or an equivalent atomic write around the stored decision.

Then test the dispatch boundary. A suppression recorded before dispatch should prevent that contact revision from being selected. Define how the sender handles an already authorized attempt racing with a new suppression, and preserve enough ordering evidence to explain the outcome. Reconciliation alone cannot enforce a check the sender never performs.

Start with a limited rollout. Observe unresolved attempts, status-read errors, suppression decisions by reason, and alerts whose usefulness expired before reconciliation completed. Retain only the evidence needed for investigation under a defined retention policy. If the ledger cannot explain why a contact was excluded, pause expansion and repair that decision path first. The release criterion is specific: an invalid destination stops receiving new attempts while a corrected contact remains independently eligible.

## References

The sources below support the sender-authorization and account-recovery boundaries. The contact-revision ledger, synthetic fixtures, and polling policy are proposed implementation choices; neither source specifies SMS delivery guarantees.

## Further reading

- RFC 7208, Sender Policy Framework: https://datatracker.ietf.org/doc/html/rfc7208
- OWASP Forgot Password Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
