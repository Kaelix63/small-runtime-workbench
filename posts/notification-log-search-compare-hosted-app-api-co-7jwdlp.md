# Notification Log Search: Compare Hosted App API Costs Through Delivery Evidence

Short answer: For a small media business tracking notification delivery failures, compare self-managed log search and hosted search APIs using the same delivery evidence. Require each option to reconstruct a failed notification, separate retries from distinct deliveries, and attribute its logging volume to a workload. Only then compare operating effort and charges. A storage quote alone cannot establish which option fits.

This experiment note proposes a bounded evaluation, not a measured winner. The constraint is that a solo builder must be able to explain both a delivery failure and the resources spent recording it. Start with one notification workflow. Keep the app event contract independent of the search backend so a storage decision does not spread through the delivery code. A hosted alternative needs to preserve that boundary too.

## How should a small business compare self-hosted and hosted app log search?

Begin with the operational question: which notification failed, which attempts belong to it, and what evidence identifies the last known outcome? For a media application, use an editorial notification workflow as the test case. Give the logical delivery an opaque identifier and record each attempt separately. A retry should remain connected to its original delivery, while its outcome and resource use remain distinguishable. That distinction is the proposed design's first acceptance condition.

Count the attempts.

A simple application-wide text stream is a useful baseline because it requires little event design. Its limitation appears when a search for a failure returns several retry messages without a stable delivery identifier. The investigator must infer relationships, and a volume report cannot cleanly distinguish one repeatedly attempted notification from several unrelated deliveries. More storage does not repair that missing relationship. The chosen design therefore adds explicit identifiers and workload fields before testing a different storage arrangement. This trades a small schema and validation obligation for a query whose meaning can survive a backend change.

Keep the accounting question separate from the delivery verdict. Logging volume attributable to a notification workflow isn't the total cost of sending notifications. It excludes resources that were never measured, and it does not automatically allocate shared infrastructure or human investigation time. Call the result attributed log volume until there is a documented rule for converting it into an allocation.

For the same reason, avoid treating a successful handoff as proof that a recipient received a notification. Define the outcome vocabulary around evidence the service actually has. In the proposed contract, accepted means the next component accepted the attempt; a later delivery confirmation requires its own evidence. Unknown is a useful state when that evidence is absent.

## One event contract, two storage experiments

The following TypeScript example is synthetic. Its identifiers, attempt numbers, and byte counts illustrate a contract; they are not production observations or a benchmark. The transport-specific measurement is supplied by the caller so the example doesn't pretend that a string's length equals billable ingestion.

```ts
type DeliveryEvent = {
  workload: "editorial-notifications";
  deliveryId: string;
  attempt: number;
  outcome: "accepted" | "failed" | "unknown";
  reason: "none" | "timeout" | "rejected";
  release: string;
};

type LogSink = {
  append(event: DeliveryEvent): Promise<void>;
};

type RecordedEvent = {
  event: DeliveryEvent;
  measuredBytes: number;
};

const fixture: RecordedEvent[] = [
  {
    event: {
      workload: "editorial-notifications",
      deliveryId: "delivery-demo-a",
      attempt: 1,
      outcome: "failed",
      reason: "timeout",
      release: "demo-a",
    },
    measuredBytes: 240,
  },
  {
    event: {
      workload: "editorial-notifications",
      deliveryId: "delivery-demo-a",
      attempt: 2,
      outcome: "accepted",
      reason: "none",
      release: "demo-a",
    },
    measuredBytes: 260,
  },
];

function summarize(rows: readonly RecordedEvent[]) {
  return {
    logicalDeliveries: new Set(rows.map(row => row.event.deliveryId)).size,
    attemptEvents: rows.length,
    failedAttemptEvents: rows.filter(
      row => row.event.outcome === "failed",
    ).length,
    attributedBytes: rows.reduce(
      (total, row) => total + row.measuredBytes, 0,
    ),
  };
}

async function replay(sink: LogSink): Promise<void> {
  for (const row of fixture) {
    await sink.append(row.event);
  }
}

const expected = summarize(fixture);
// One logical delivery, two attempt events, one failed attempt, 500 bytes.
```

The byte total is deliberately labeled as a fixture expectation.

Check the denominator.

In this fixture, 240 bytes for the failed attempt plus 260 bytes for the accepted retry produce 500 attributed bytes, while the shared identifier keeps the logical delivery count at one even though the attempt count is two; dividing by attempt count answers a different question from dividing by logical delivery count. Neither calculation establishes successful receipt. The summary also counts recorded events, so it assumes the fixture has no duplicate records. A real pipeline needs a stable event identity and an explicit duplicate-handling rule before these counts can serve as delivery metrics. If a duplicate is introduced during the trial, preserve it as a test case and verify the deduplication policy before interpreting any change in failure rate or volume per delivery.

Implement the sink separately for each candidate and replay the same fixture. Then search for the delivery identifier and check that both attempts remain available with their release and reason fields. Record an acceptance failure if either backend loses that relationship. This makes the experiment about evidence retrieval rather than the appeal of a particular query syntax.

A shared write interface does not guarantee portable queries.

Test field filtering, export, and the return shape separately. If the application needs those capabilities during an incident, put them in the evaluation rather than assuming that the word API covers them.

## Compare the ownership boundary before the bill

Use the same retention target, event set, access requirements, and search questions for both storage arrangements. Otherwise the comparison changes the problem along with the backend. The table is a responsibility checklist for the experiment, not a claim that every hosted service or self-managed installation behaves alike.

| Decision | Self-managed evaluation | Hosted API evaluation |
| --- | --- | --- |
| Failure reconstruction | Verify the deployed schema and queries | Verify accepted fields and query behavior |
| Operational ownership | Assign capacity, recovery, and upgrade work | Identify the service boundary and retained application duties |
| Attribution | Measure pipeline volume and define shared-resource allocation | Reconcile measured volume with documented billing units |
| Exit path | Exercise export and restore | Exercise export and verify usable output |

The operational burden matters for a solo builder shipping model-backed features alongside notifications. Every extra subsystem needs an owner even if that owner is the same person. Favor a bounded trial that can answer a real failure question without requiring a complete observability platform first. Expand the trial only when missing evidence or operational constraints justify it.

There is a cost trade-off here, but no universal cheapest answer.

A hosted ingestion charge is one input; the public pricing reference documents per-GB log ingestion charges. A self-managed comparison needs an explicit account of the resources and maintenance work assigned to it. Neither a synthetic byte count nor an advertised ingestion unit establishes the total cost of this notification workload. Keep current rates outside application code and compare them only after reconciling measurement boundaries.

Avoid logging notification bodies merely to make search feel complete. GDPR Article 5 includes data minimization and storage limitation principles. Where personal data is involved, establish which fields are necessary for the investigation purpose and how long they need to remain available. Opaque identifiers reduce the need to repeat recipient details, but they should not be assumed to remove all privacy obligations. Retention and access decisions still need their own justification.

## Measure these things before copying the design

Run failure-oriented tests before widening deployment: an attempt that times out, a later accepted retry, a duplicate event, and a missing outcome. These are proposed test cases. They don't establish that any particular storage system passes. Check that an investigator can distinguish a failed attempt from an unresolved logical delivery using the recorded evidence.

Logging can fail too.

Choose and test the application's behavior when its log sink rejects a write. The example propagates that error to its caller; it deliberately leaves delivery policy to the application. Before using that boundary in production, decide how much buffering, delay, and evidence loss the notification workflow can tolerate. Don't accidentally turn an observability write into an unreviewed delivery dependency. Test the chosen policy during rollout and retain a way to detect missing log evidence.

For each candidate, record time until an event becomes searchable, time to reconstruct the fixture, missing or duplicate records, attributable ingestion volume, and the work needed to operate and export the data. Use workload-specific targets chosen before the trial. Measure under the expected notification burst pattern as well as ordinary traffic; don't substitute an invented latency promise for an acceptance target.

Ship the smallest contract that preserves delivery identity, attempts, and outcomes. Keep it if the trial reconstructs failures and the attribution figures can be reconciled to their measurement boundary. Change the design when evidence is missing or operational work exceeds the time available. That gives a small business a defensible hosting decision while keeping delivery investigation as the primary requirement.

## References

GDPR Article 5 supports the discussion of data minimization and storage limitation. The ingestion pricing reference supports the narrow observation that per-GB log ingestion charges are a billing dimension; it does not establish a comparative price ranking. The event contract, fixture, and acceptance tests above are proposed engineering choices.

- GDPR Article 5, principles relating to processing of personal data: https://gdpr-info.eu/art-5-gdpr/
- Amazon CloudWatch pricing, log ingestion billing reference: https://aws.amazon.com/cloudwatch/pricing/

## Further reading

- https://gdpr-info.eu/art-5-gdpr/
- https://aws.amazon.com/cloudwatch/pricing/
