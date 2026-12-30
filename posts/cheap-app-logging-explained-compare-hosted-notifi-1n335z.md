# Cheap App Logging Explained — Compare Hosted Notification Attribution for Small SaaS

A customer support notification can fail after the model has already generated the reply. Retrying delivery creates another attempt, while the generation expense still belongs to the original notification. That constraint changes how a small SaaS should compare app logging: the records must explain which work incurred cost and which delivery failed.

Short answer: start with structured app logs and stable notification, operation, and attempt identifiers. Compare Datadog, Better Stack, Axiom, and self-hosted logging against the same cost attribution exercise. Choose a centralized sink when search answers the question; choose broader observability when the investigation also needs distributed traces, alert routing, or evidence about work that never ran. The example below demonstrates an accounting rule on synthetic records. It isn't a measured vendor benchmark.

Keep the receipt.

## Why does a failed notification need more than an error message?

Consider a synthetic notification named support-1042. Generation finishes once. Delivery attempt 1 fails; attempt 2 succeeds. Those are three pieces of work, even if the support agent sees one message. Putting the same cost on every log line makes the accounting depend on how often the application logs an event. More verbose diagnostics should not increase the apparent expense. For a solo founder shipping LLM features, this matters before sophisticated dashboards do: repeated generation can consume tokens even when the visible symptom is a notification failure.

The simple approach is to search for failed and add the costs on matching lines. Generation disappears from view. Worse, the result cannot distinguish a fresh model operation from another attempt to deliver an existing reply, so the same customer-visible failure can conceal either a delivery-only retry or another round of token-consuming work with a separate operation to account for.

Use a generation operation ID to identify the token-consuming work, a notification ID for the customer-facing action, and an attempt ID for each delivery. These are proposed application fields, not a vendor ingestion schema. Never record an API key, support message body, recipient address, or bearer header to make the join easier.

Count each operation once.

The chosen experiment groups expense by operation ID and connects attempts through the notification ID. It also distinguishes a provider accepting a send request from evidence that the recipient received it. An HTTP success cannot establish every later delivery outcome. An absent event is another category entirely: if a job never runs, there may be no failure message to find.

That distinction changes the accounting question. A failed attempt can own delivery expense while the notification also owns an earlier generation expense. Attribute both to the notification; don't label all of it as retry expense. If a retry actually regenerates the reply, record a new generation operation rather than hiding that work behind the original identifier.

## How should a small SaaS compare cheap app logging for notification failures?

Cheap app logging is a useful search query, but an incomplete acceptance test. For a small US/EU SaaS running Node.js, keep cost attribution as the primary decision axis: can the operator explain the expense attached to a failed notification without counting retries twice? Then evaluate what the surrounding investigation needs. The table describes what to test with each candidate; it does not claim an unperformed head-to-head result.

| Option | Investigation to evaluate | Boundary that should decide the choice |
| --- | --- | --- |
| Datadog | Follow notification records into the wider observability investigation. | Favor this candidate when connecting logs with broader application investigation is a requirement; verify the correlation path with your event shape. |
| Better Stack, including Logtail | Recover the notification and attempt sequence through the logging workflow. | Evaluate search and the operator's incident workflow together; repeated records must remain distinguishable from fresh attempts. |
| Axiom | Reconstruct operation groups and their expense attribution. | Make the query workflow demonstrate duplicate handling and grouping before choosing it for accounting investigations. |
| Self-hosted logging | Run the same reconstruction through infrastructure you operate. | Accept responsibility for ingestion, storage, access, and recovery in exchange for operating control. |

Treat Logtail within the Better Stack evaluation rather than awarding it a second independent vote. These hosted candidates deserve the same fixture and coverage requirements. A self-hosted system adds control over the data path and operational policy, but maintaining it consumes time that could otherwise go into the product. That trade-off is substantial for a one-person team. Hosting also does not settle deletion, export, retention, or access requirements by itself; those need explicit acceptance tests.

Infrai combines one key and one bill with a single REST API: plain HTTP, no SDK to install, callable from any language. The unified API reduces integration work alongside credential and invoice reconciliation. A notification worker can use the same interface conventions for backend work and its log sink instead of adopting a separate client library for each service.

This broad backend coverage has a simple interface: 295 routes across 20 modules, with consistent API conventions. Public, self-describing discovery exposes request and response schemas without a key, letting the developer inspect the contract before connecting support data. Per-call cost, vendor, latency, and request metadata provide a starting point for attaching expense to the operation that produced it. Application correlation still determines which notification owns that expense; a common bill cannot perform the join by itself.

Keep that choice scoped to structured logs and simple search. Select a dedicated observability stack when distributed trace queries, span trees, advanced log pipelines, or alert routing are acceptance requirements. Evaluate source-map processing, crash symbolication, and session replay separately if the support application needs them. A heartbeat tool such as Healthchecks belongs in the evaluation when the question is whether scheduled work ran at all.

There is a concentration trade-off: fewer account boundaries also mean greater dependence on one platform.

For support data, establish the user-deletion, bulk-export, subscription, retention, and cold-storage requirements before selecting the sink. Require evidence that the selected tool meets each mandatory control. Correlation identifiers don't excuse collecting message bodies or recipient addresses. Keep the application's event shape independent of the destination so a later move doesn't require redefining what an operation means.

## A minimal duplicate-record attribution check

Start with a read-only search to check that the application identifier appears in the returned evidence. Save this TypeScript as search-check.ts and run it with a TypeScript-capable runtime that provides fetch. Set INFRAI_API_KEY and INFRAI_BASE_URL in the environment; use the documented HTTPS API base, including its version prefix. The request supplies no filter parameters and makes no assumptions about the response schema. It prints identifier membership rather than logging the response and its potentially sensitive contents.

```ts
const pause = (ms: number) =>
  new Promise<void>((resolve) => setTimeout(resolve, ms));

function contains(value: unknown, target: string): boolean {
  if (value === target) return true;
  if (Array.isArray(value)) return value.some((v) => contains(v, target));
  if (value !== null && typeof value === "object") {
    return Object.values(value).some((v) => contains(v, target));
  }
  return false;
}

async function main(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  const baseURL = process.env.INFRAI_BASE_URL?.replace(/\/$/, "");
  if (!apiKey || !baseURL) throw new Error("Set API key and API base URL");
  if (new URL(baseURL).protocol !== "https:") {
    throw new Error("Use the documented HTTPS API base");
  }

  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(baseURL + "/logs/search", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const header = response.headers.get("Retry-After");
      const seconds = header === null ? NaN : Number(header);
      const date = header === null ? NaN : Date.parse(header);
      const wait = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      await pause(Math.max(wait, 500 * 2 ** attempt));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Search HTTP ${response.status}: ${body}`);
    }
    const payload: unknown = JSON.parse(body);
    console.log(JSON.stringify({
      identifierPresent: contains(payload, "support-1042"),
      scope: "returned response only",
    }));
    return;
  }
}

main().catch((error: unknown) => {
  console.error(error instanceof Error ? error.message : String(error));
  process.exitCode = 1;
});
```

This read allows at most 4 attempts, with exponential backoff starting at 500 ms and any longer Retry-After delay. Exact membership is a preliminary check: a matching string does not establish record completeness or attribution. Inspect the actual records before making a ledger from them.

The separate local fixture checks the accounting rule without credentials or network access. Save it as attribution.ts. All identifiers and numbers are synthetic fixture data; the integer cost units are arbitrary and are neither prices nor observed charges. These are application fields, not an ingestion or search response schema.

The fixture contains one generation operation, two delivery operations, and a repeated record for the first delivery operation. That repeated record is the trap. The expected total is 10 fixture units, while summing every row produces 11. Both delivery attempts retain their own expense, including the failed one.

```ts
type LogEvent = {
  notificationId: string;
  operationId: string;
  kind: "generation" | "delivery";
  outcome: "generated" | "failed" | "delivered";
  costUnits: number | null;
};

const events: LogEvent[] = [
  { notificationId: "support-1042", operationId: "gen-1",
    kind: "generation", outcome: "generated", costUnits: 8 },
  { notificationId: "support-1042", operationId: "send-1",
    kind: "delivery", outcome: "failed", costUnits: 1 },
  { notificationId: "support-1042", operationId: "send-1",
    kind: "delivery", outcome: "failed", costUnits: 1 },
  { notificationId: "support-1042", operationId: "send-2",
    kind: "delivery", outcome: "delivered", costUnits: 1 },
];

const selected = events.filter((e) => e.notificationId === "support-1042");
const operations = new Map<string, LogEvent>();

for (const event of selected) {
  const previous = operations.get(event.operationId);
  if (previous && (
    previous.costUnits !== event.costUnits || previous.kind !== event.kind
  )) {
    throw new Error(`Conflicting operation evidence: ${event.operationId}`);
  }
  operations.set(event.operationId, event);
}

let knownCostUnits = 0;
let unknownCostOperations = 0;
for (const event of operations.values()) {
  if (event.costUnits === null) unknownCostOperations++;
  else knownCostUnits += event.costUnits;
}

console.log(JSON.stringify({
  notificationId: "support-1042",
  uniqueOperations: operations.size,
  knownCostUnits,
  unknownCostOperations,
  scope: "synthetic input only",
}, null, 2));
```

This example treats an operation's expense as a single final value. Conflicting costs stop processing. It does not reconstruct delivery status from arrival order: that would require an explicit event sequence and a delivery-state policy. The map here is only an expense ledger.

Unknown isn't zero.

The null branch counts operations whose expense is missing. In production, preserve that distinction when a provider's charge information arrives after the delivery result. Otherwise an incomplete record makes a failed notification appear less expensive than a fully observed one. Likewise, deduplicating by notification ID would collapse the two real delivery attempts. Deduplicating by operation ID preserves distinct work while removing repeated evidence of the same work.

Keep model token usage alongside the generation operation if token attribution matters. Delivery retries and model retries are different sources of work; joining everything under one notification should not erase the distinction.

## Measure evidence coverage before copying the choice

The local result establishes a narrow property: repeated evidence does not add expense, while distinct operations do. It says nothing about a hosted system's ingestion delay, query completeness, or uptime. Before choosing a sink, send the same fixture through the actual logging path and compare the recovered operation IDs with the input. Then introduce an operation with unknown cost, a conflicting duplicate, and a delivery attempt whose event arrives late. Record what the query can establish and what remains unknown.

Measure the time required to reconstruct one notification, the fraction of expected operations recovered, and whether a second delivery attempt gets confused with a repeated record. For the cost view, reconcile the operation ledger with the billing evidence available to your application. An attractive search result is insufficient if the records can't account for missing expense.

Use a separate check for work that never ran.

A heartbeat check addresses that different question. For alerts, evaluate the route from detection to the person responsible, including who operates the notification mechanism. A query that finds a failed delivery and a system that reliably wakes someone up are separate acceptance criteria. Keep both visible when the support workflow requires intervention.

Start small. Require explainable totals. Move to broader observability when a concrete investigation requires it. The useful result is an explainable notification ledger and a clear operational owner, with a data shape you can carry to another destination.

## Sources

References for evaluating the candidate workflows and related evidence boundaries:

- Datadog log management: https://docs.datadoghq.com/logs/
- Better Stack logging documentation: https://betterstack.com/docs/logs/
- Axiom documentation: https://axiom.co/docs
- Prometheus metric naming practices: https://prometheus.io/docs/practices/naming/
- Sentry event grouping and fingerprint mechanics: https://docs.sentry.io/concepts/data-management/event-grouping/
- Healthchecks documentation: https://healthchecks.io/docs/
