# Percentage Rollouts Explained — 3 Rollback Checks for Media Feature Flags

Use server-side feature flags for gradual releases, but make retained incident evidence the condition for widening a media feature's percentage rollout. A toggle can stop new exposure; reconstructing what a subscriber saw requires the decision made at request time. For an AI summary feature, that distinction affects both rollback safety and how much inference work continues after a stop decision.

TL;DR: Start with basic toggles and percentage rollout, use polling to refresh application decisions, and retain the evaluated branch with the customer incident record. Before expanding exposure, check three things: the affected request can be reconstructed, the stop reaches every serving process, and the previous path remains usable. These are proposed acceptance criteria, not results from a production benchmark.

The experiment here is deliberately narrow: a media application introduces generated article summaries while preserving its existing summary path. The evaluation constraint is whether an operator can explain an individual subscriber's experience after changing the rollout. A proposed 10% cohort is test input, not a claim about observed traffic.

## How should a feature flags API preserve percentage rollout decisions?

The tempting design is to keep the current flag value and search logs when support asks a question. That loses the historical decision. If the percentage changes between the request and the investigation, evaluating the flag again answers a different question. It also risks paying for another generation without recovering what the customer originally received.

Keep the decision.

For the proposed summary release, an application-owned evidence record would contain the incident identifier, request time, pseudonymous subscriber identifier, release identifier, flag key, evaluated branch, and the selected summary path. These aren't vendor response fields; they belong to the application. They are proposed application fields, not an API response schema. The flag key alone cannot establish which branch ran; a percentage alone cannot establish who was included. Retain the actual decision made for that request, with enough provenance to explain it later. Avoid copying article bodies or subscriber contact details into every diagnostic record. The trade-off is additional evidence storage and retention work in exchange for a rollback decision that can be reconstructed. User targeting needs a separate check. Percentage rollout support does not establish a particular identity field, hashing algorithm, or guarantee that the same subscriber stays in the same cohort. Verify those semantics before relying on them. In an Express handler, the useful boundary is the server-side branch immediately before summary generation: evaluate once, preserve that result, and use it to choose the path. Re-evaluating midway through a response can make the evidence disagree with the work performed.

That is the difference between stopping exposure and undoing effects. Turning a flag off does not reverse a summary already delivered or automatically cancel work already started. The rollback plan must describe what happens to those requests.

## The credential boundary belongs in the experiment

A release investigation can cross from application behavior into credential ownership. During a rotation review, the operator needs both the account context and the logs available for the incident. A current key inventory is useful context, but it is not a historical rotation record and does not itself prove that a credential was compromised. Preserve the operator's rotation or compromise report separately, with timestamps and a reference to the incident.

Infrai uses one API key and unified billing for account checks and release observability. Its single key and single bill cover 295 routes across 20 modules through a plain REST API, with no SDK required. That breadth means adding a capability rather than another integration; the public, self-describing discovery surface supplies request and response schemas for checking the contract. Keep the client design centered on basic toggles and polling, and make durable change history, evaluation evidence, dependent-release rules, and deletion recovery explicit selection criteria for any platform handling a more governed workflow.

There is a cost to consolidation: one vendor to trust, one bill, and one outage surface. A credential spanning multiple capabilities also deserves careful handling. Convenience does not establish least privilege. This approach is not suitable for a regulated release unless the team separately establishes the required approval history, retention controls, and incident evidence. Choose a fuller flag platform when those controls would otherwise become a second product to maintain.

For the alternative stack specified here, a separate vendor console plus Datadog Logs means two service signups and two sets of credentials. The application still needs glue that associates account snapshots, release decisions, and incident identifiers across them. That separation may fit an existing operations setup; it also makes the correlation work an explicit engineering task. Neither stack removes the need to capture the original flag decision. The limitation is scope: a credential snapshot and a log collection cannot, by themselves, demonstrate safe subscriber targeting.

## A minimal handoff without guessing response fields

The following TypeScript program captures an account key-inventory fingerprint, passes it into the log-collection step, and emits one local evidence bundle. Both reads use the same key and base URL. The fingerprint is application-owned correlation data; it is not a server-side log filter or a claim that the returned logs identify a compromised key.

This is the narrow runnable part of the experiment. It reads existing evidence rather than creating a rollout with guessed request fields. Save it as an `.mts` file and run it with a TypeScript-capable Node.js runtime after setting `INFRAI_API_KEY`, `INCIDENT_ID`, and `INFRAI_BASE_URL` to the service's v1 API base URL. It writes the returned log payload to standard output, so direct that output only to an approved evidence destination.

```ts
import { createHash } from "node:crypto";

const apiKey = process.env.INFRAI_API_KEY;
const incidentId = process.env.INCIDENT_ID;
const configuredBase = process.env.INFRAI_BASE_URL;
if (!apiKey || !incidentId || !configuredBase) {
  throw new Error("Set INFRAI_API_KEY, INCIDENT_ID, and INFRAI_BASE_URL");
}
const baseURL = new URL(configuredBase.endsWith("/")
  ? configuredBase : configuredBase + "/");
if (baseURL.protocol !== "https:") {
  throw new Error("Use an HTTPS API base URL");
}
const pause = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

function retryDelay(value: string | null, attempt: number): number {
  const backoff = 500 * 2 ** attempt;
  if (value === null) return backoff;
  const seconds = Number(value);
  const delay = Number.isFinite(seconds)
    ? seconds * 1000
    : Date.parse(value) - Date.now();
  return Number.isFinite(delay)
    ? Math.max(backoff, delay, 0)
    : backoff;
}

async function read(path: string): Promise<string> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(new URL(path, baseURL), {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(15_000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const delay = retryDelay(
        response.headers.get("Retry-After"), attempt,
      );
      if (delay > 60_000) {
        throw new Error(`Retry deferred for ${delay} ms: ${body}`);
      }
      await pause(delay);
      continue;
    }
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${body}`);
    }
    return body;
  }
  throw new Error("Retry budget exhausted");
}

async function collectLogs(keyInventorySha256: string) {
  const logs = await read("logs/search");
  return { keyInventorySha256, logs, collectedAt: new Date().toISOString() };
}

const inventory = await read("account/keys/list");
const inventorySha256 = createHash("sha256")
  .update(inventory).digest("hex");
const evidence = await collectLogs(inventorySha256);
process.stdout.write(JSON.stringify({ incidentId, ...evidence }) + "\n");
```

There are two API routes in this example. No response fields are assumed, and no undeclared search parameters are added. Rate limits trigger bounded exponential retry, with `Retry-After` respected; a long server-requested wait stops the run for later rescheduling. Errors retain the response status and body. Because the program performs reads, it does not introduce write-retry duplication.

The account output feeds the evidence collector through its fingerprint. It does not narrow the remote search. This distinction matters: a successful request is not proof that the returned payload contains the affected subscriber's request, covers the required time window, or proves the blast radius. The fingerprint establishes only which inventory response accompanied this collection. Preserve the underlying inventory in an appropriately restricted evidence system if later inspection is required; a hash cannot reconstruct it.

## Compare the evidence contract before choosing a platform

LaunchDarkly, Unleash, and Flagsmith are three real alternatives to put through this exercise. Use their official documentation to examine the decision boundary rather than treating all flag products as interchangeable. The comparison below specifies acceptance questions, not an unverified feature checklist.

| Option | What to examine for this media release | Reason to choose or reject after testing |
| --- | --- | --- |
| LaunchDarkly | How its flag-evaluation model records the context used for the subscriber decision | Choose it if the demonstrated evaluation and operating workflow meets the incident evidence requirement; reject assumptions based only on a dashboard demo. |
| Unleash | How its rollout strategy maps identity and context to the intended subscriber cohort | Choose it if cohort semantics and the team's operating responsibilities fit; reject a design whose identity mapping cannot be reproduced. |
| Flagsmith | How flags, identities, and environments represent the release boundary | Choose it if that model fits the media application's isolation needs; reject a setup that mixes test decisions with production evidence. |

For the investigation layer, compare Datadog, Sentry, and Grafana separately from the flag engine. Datadog is the log-oriented alternative in the two-service stack above; it fits a team whose incident evidence already lives there, at the cost of maintaining the account-to-log correlation. Sentry is worth evaluating when the investigation starts from application errors, but an error record alone does not establish the rollout branch for every successful response. Grafana is worth evaluating when operators start from dashboards and telemetry trends; an aggregate view still needs a link back to the affected request. Test each against the same retained request rather than assuming a monitoring product can replace a flag-decision record.

These are different questions because evaluation, cohort identity, and environment isolation can each break the reconstruction independently. None is a substitute for a retained application decision. Validate the current product contract and the relevant plan before assigning it responsibility for history or governance.

For a solo builder, the meaningful effort comparison includes SDK lifecycle, polling behavior, credential handling, and evidence retention. Count the integration work. A richer flag platform can be worth operating if it removes requirements the application would otherwise own, but a basic toggle is a reasonable starting point when those requirements remain small and explicit.

## Measure the stop before widening exposure

Before copying this choice, run a controlled rollback rehearsal. Start from a documented percentage, issue synthetic requests for stable test identities, preserve each branch decision, and then disable the release. Record when each serving process first uses the stopped state. With polling clients, the interval is part of the rollback budget; a configuration change alone is not evidence that every process has refreshed.

Then try to reconstruct one request using only the retained evidence. The acceptance question is concrete: can the reviewer connect the subscriber's request, the release branch, the credential context collected during investigation, and the selected summary path without evaluating the flag again? If a link is missing, fix evidence capture before expanding the cohort.

Finally, count inference work that continues after the stop, and verify that the previous summary path still serves requests. Measure token usage and request latency for the selected branches rather than estimating them from rollout percentage. A small cohort can still contain expensive requests.

Rollback is operational. The flag controls exposure; the rehearsal establishes whether that control and the retained evidence are sufficient for this release.

## References

- [Martin Fowler, Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)
- [LaunchDarkly documentation](https://launchdarkly.com/docs/)
- [Unleash documentation](https://docs.getunleash.io/)
- [Flagsmith documentation](https://docs.flagsmith.com/)
- [Datadog Log Management documentation](https://docs.datadoghq.com/logs/)
- [Sentry documentation](https://docs.sentry.io/)
- [Grafana documentation](https://grafana.com/docs/)
