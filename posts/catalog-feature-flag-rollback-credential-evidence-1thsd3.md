# Catalog Feature Flag Rollback: Credential Evidence Behind Failed Release Error Rate Checks

A nightly catalog import can produce plenty of errors without proving that the latest release failed. Before a feature flag rollback, search structured logs for the affected credential and release, then check whether error rate metrics justify disabling the new path. A credential incident and a bad release can overlap. They still need separate decisions.

TL;DR: Use a Node.js worker to compare error rate metrics before and after a release, and disable the feature flag only when a conservative gate passes. For an e-commerce pipeline, credential-linked log evidence helps separate a release regression from unrelated failures. This experiment defines that evidence handoff; it doesn't report a measured production result.

The tempting first design is a raw error-count threshold followed immediately by a flag toggle. That confuses volume with failure rate and assumes the evidence belongs to the changed code. A larger nightly batch can cross a threshold without becoming less healthy. Check attribution and a denominator first.

## What error rate evidence should trigger feature flag rollback after a failed release?

Start with two comparable windows: one before the release and one after. Define the unit of failure before calculating anything. Failed catalog records divided by attempted catalog records answers a different question from failed requests divided by requests. Repeated attempts can inflate a count, and a batch that stops early can make its remaining log stream look deceptively quiet. These are design hazards to test, not observations from a particular deployment.

Keep the denominator.

For an illustrative gate, require at least 100 attempts in each window and a post-release failure rate above both 5% and twice the baseline. These are proposed experiment settings, not vendor defaults or validated thresholds. A baseline of 2 failures in 100 attempts and a release window of 8 in 100 passes that numerical gate. The same 8 errors with an unknown attempt count doesn't. Tune the settings against actual batch sizes and tolerance for delaying catalog updates; a solo builder cannot afford to investigate every volume spike as a release regression.

Next ask whether the evidence belongs to the released path. Preserve a release identifier and the relevant credential identifier in application-owned structured records when policy permits. Never log the credential secret. Compare the same stage and unit of work across the windows. If the evidence cannot establish that connection, require review instead of automatic disablement. The trade-off is slower reaction in exchange for fewer noisy rollbacks, a useful boundary for a small staged rollout.

## Test the credential-to-log handoff first

Infrai offers a plain REST API with one key and one bill across backend services. An HTTP-capable worker can call it without installing an SDK or maintaining a client library version. The single API key and unified billing connect log search, metric queries, and feature flag operations, so the worker doesn't need three service credentials for that handoff. The platform covers 295 routes across 20 modules. Its public, self-describing discovery surface also exposes request and response schemas without an API key; inspect those contracts before connecting the worker. These advantages reduce integration setup, while the application still owns the attribution rule and rollback decision.

The focused TypeScript experiment below retrieves log-search and metric-query responses for inspection, then demonstrates the decision function with application-owned fixtures. Those fixtures are not a vendor response schema, and the retrieved payloads aren't automatically converted into counts. Search structured logs for the run, stage, release, and nonsecret credential identifier; calculate counts only after establishing the records' coverage. The example deliberately includes a numerical regression whose credential evidence remains unresolved, because a convincing percentage can still support the wrong action.

Save the block as a TypeScript file and run it in a TypeScript-capable Node environment with fetch support. Set INFRAI_API_KEY and set INFRAI_BASE_URL to the documented HTTPS API base ending in /v1. The two reads use explicit methods, bounded rate-limit retries, and no query parameters. The local flag demonstrates the transition from enabled to disabled when the gate passes; it does not stand in for a verified API write contract.

```ts
const apiKey = process.env.INFRAI_API_KEY;
const configuredBase = process.env.INFRAI_BASE_URL;
if (!apiKey || !configuredBase) {
  throw new Error("Set INFRAI_API_KEY and INFRAI_BASE_URL");
}
const baseURL = configuredBase.replace(/\/$/, "");
if (new URL(baseURL).protocol !== "https:" || !baseURL.endsWith("/v1")) {
  throw new Error("Use the documented HTTPS API base ending in /v1");
}
const sleep = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

async function read(path: string): Promise<unknown> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(baseURL + path, {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });
    if (response.status === 429 && attempt < 3) {
      const header = response.headers.get("Retry-After");
      const seconds = header === null ? NaN : Number(header);
      const date = header === null ? NaN : Date.parse(header);
      const retryMs = Number.isFinite(seconds)
        ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      await response.text();
      await sleep(Math.max(500 * 2 ** attempt, retryMs));
      continue;
    }
    const body = await response.text();
    if (!response.ok) throw new Error(`HTTP ${response.status}: ${body}`);
    return JSON.parse(body) as unknown;
  }
  throw new Error("Retry budget exhausted");
}

type Window = {
  run: string;
  release: string;
  stage: string;
  credentialId: string;
  attempts: number;
  failures: number;
};

type Decision = {
  action: "disable" | "hold" | "review";
  reason: string;
};

function decide(
  before: Window,
  after: Window,
  credentialEvidenceResolved: boolean,
): Decision {
  for (const window of [before, after]) {
    if (
      !Number.isSafeInteger(window.attempts) ||
      !Number.isSafeInteger(window.failures) ||
      window.attempts < 0 ||
      window.failures < 0 ||
      window.failures > window.attempts
    ) {
      return { action: "review", reason: "Invalid aggregate counts" };
    }
  }
  if (
    before.stage !== after.stage ||
    before.credentialId !== after.credentialId ||
    before.release === after.release ||
    before.run === after.run ||
    !credentialEvidenceResolved
  ) {
    return { action: "review", reason: "Attribution needs review" };
  }
  if (before.attempts < 100 || after.attempts < 100) {
    return { action: "review", reason: "Insufficient attempts" };
  }
  const baseline = before.failures / before.attempts;
  const current = after.failures / after.attempts;
  if (current > 0.05 && current > 2 * baseline) {
    return { action: "disable", reason: "Both rate thresholds exceeded" };
  }
  return { action: "hold", reason: "Rate gate did not pass" };
}

const before: Window = {
  run: "catalog-baseline",
  release: "baseline",
  stage: "normalize-products",
  credentialId: "supplier-key-a",
  attempts: 100,
  failures: 2,
};
const after: Window = {
  run: "catalog-candidate",
  release: "candidate",
  stage: "normalize-products",
  credentialId: "supplier-key-a",
  attempts: 100,
  failures: 8,
};

async function main(): Promise<void> {
  const logs = await read("/logs/search");
  const metrics = await read("/metrics/query");
  console.log(JSON.stringify({ logs, metrics }));
  for (const evidenceResolved of [false, true]) {
    const decision = decide(before, after, evidenceResolved);
    let enabled = true;
    if (decision.action === "disable") enabled = false;
    console.log(JSON.stringify({ evidenceResolved, decision, enabled }));
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The first case requires review. The second disables the local flag. Resolving evidence is an operator or upstream investigation step: matching an identifier alone doesn't establish that the release caused the failures. The boolean makes that boundary explicit instead of hiding an attribution guess inside a percentage calculation.

Keep potentially sensitive output in an appropriate incident workspace. Rotation and compromise reporting remain operator-owned incident steps; a feature flag decision concerns the changed catalog path.

## Keep the flag decision smaller than the incident

Use the matched evidence to identify the release cohort that deserves investigation. Compute the two error rates from records with known semantics, then let the worker disable the feature when its gate passes. Don't turn a command named toggle into a blind retry loop: a retry must not accidentally re-enable a feature. Establish the write contract and idempotency behavior before automating that state change. A production worker should record its intended disabled state and reconcile an uncertain result before issuing another mutation.

Record the decision time separately from the time polling clients adopt the new flag value. Client polling can delay rollback impact on active sessions. For a small staged rollout in a US/EU SaaS, this is a reasonable scope for a homemade worker; it isn't a replacement for a full incident automation platform. Keep the worker's own decision record, bound the rollout cohort, and review requirements for change history, evaluation analytics, dependencies, and flag recovery before choosing basic flag controls.

Disabling a catalog feature should never count as proof that a compromised credential has been contained.

A pipeline that never starts needs an expected-completion or heartbeat signal. An error-rate gate cannot classify a run that produced no attempts. Silence needs checking.

## Compare the operational work

Signal quality versus noise is the useful comparison axis. Evaluate alternatives against the same catalog-import incident, including how much correlation logic the builder must own. The table distinguishes selection questions from measured product results; no comparative benchmark was run.

| Option | Decision to investigate | Appropriate boundary for this experiment |
| --- | --- | --- |
| Datadog | Its log pricing separates ingestion and indexing; plan which catalog records must remain searchable. | Validate credential correlation against that searchable evidence set. |
| Sentry | Evaluate an error-investigation alternative if failed-event context is the missing evidence. | Verify the required event context and release attribution before replacing the worker's inputs. |
| Grafana | Evaluate a metrics-oriented alternative if baseline comparison is the primary decision surface. | Verify the metric source, denominator, and correlation path; a chart alone doesn't establish causality. |
| Healthchecks | Heartbeat monitoring addresses a job that did not run. | Use an expected-completion signal for silence; it doesn't establish a release error rate. |

For a separate credential system and log platform, the glue is yours: retrieve the credential identifier, normalize its representation, correlate it with application logs, and connect the result to the release gate. For an existing stack, retaining that glue may be less work than moving the evidence. Fewer integrations can simplify a new project, but they don't define the correlation correctly for you. Choose the tool that keeps the relevant records inspectable, and confirm notification, trace investigation, privacy, export, and retention requirements separately before adoption.

Spend engineering time on attribution before adding an LLM summary. Sending ambiguous logs to a model consumes tokens without supplying missing evidence. A compact summary becomes useful after the worker has retained the baseline, release window, affected identifier, and decision reason. Keep that compact record application-owned so changing the model or telemetry supplier doesn't require rewriting the decision policy.

Ship the gate first.

## What to measure before copying the choice

Replay labeled, representative nightly runs and count false rollback decisions, missed regressions, and cases deferred for missing evidence. Measure threshold-to-decision time separately from decision-to-client-adoption time. Include a batch-volume increase, repeated attempts, a run that never starts, and an identifier absent from returned logs. These are proposed test cases, not benchmark results. Also check whether a rerun changes the unit being counted: one catalog record attempted three times cannot silently become three independent catalog failures.

The acceptance question is concrete: does the worker stop a bad catalog path while leaving unrelated failures alone? If attribution remains weak, retain a manual decision. Shipping a smaller gate with a recorded reason is more useful than automating a guess.

## Sources

References for monitoring principles and for validating the comparison candidates:

- Google SRE Book, Monitoring Distributed Systems: https://sre.google/sre-book/monitoring-distributed-systems/
- Datadog pricing, including log ingestion and indexing: https://www.datadoghq.com/pricing/
- Sentry documentation, for checking error-investigation requirements: https://docs.sentry.io/
- Grafana documentation, for checking metrics and evidence workflows: https://grafana.com/docs/
- Healthchecks documentation, for expected job completion monitoring: https://healthchecks.io/docs/
