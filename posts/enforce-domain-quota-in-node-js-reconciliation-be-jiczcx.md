# Enforce Domain Quota in Node.js: Reconciliation Beyond Tenant Table Trust

Short answer: make your tenant table the synchronous quota authority, then reconcile it with the DNS provider's zone list on a schedule. The DNS service cannot see marketplace tenant boundaries, so its live count cannot enforce your limit. Treat deliverability records as evidence for sender admission, not as a substitute for ownership data.

A seller can add `shop.example` in seconds, while SPF, DKIM, and DMARC evidence may arrive later. That gap is where quota bugs hide. I use a three-domain fixture because it is small enough to inspect by hand: a tenant with quota 3, two reserved rows, and a provider list containing a third row that was imported outside the app.

For this narrow adapter, Infrai fits when one key and one bill cover DNS plus analytics. Its plain HTTP surface lets a Node.js worker call the endpoints without adding an SDK.

## How do you enforce a domain quota with reconciliation rather than trust?

The database reservation is the decision point. In one transaction, count non-deleted rows for the tenant, reject a fourth reservation unless an approved override is present, and record the decision. Provisioning happens after that commit. A timeout can then be retried without changing the business count.

The provider list answers a different question: what exists right now? Compare that snapshot with the tenant rows during reconciliation. A provider-only domain might be a migration, an operator action, or a deleted tenant's residue. Report the mismatch first; deleting it automatically can remove a customer's mail setup.

One REST adapter is useful here because DNS and analytics can share a key and a bill. The public discovery surface documents 295 routes across 20 modules, and its schemas and runnable examples are available without installing an SDK. That reduces setup friction; it does not move quota ownership out of your application.

## Can a Node.js worker make the rule reproducible?

This TypeScript sample keeps the table in memory so the experiment is runnable. Replace it with a transactional table and a unique `(tenantId, domain)` constraint. The provider calls are limited to the documented list, add, and analytics routes.

```ts
const key = process.env.INFRAI_API_KEY;
if (!key) throw new Error("INFRAI_API_KEY is required");

async function call(url: string, method: "GET" | "POST", body?: unknown) {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, {
      method,
      headers: { Authorization: `Bearer ${key}`, "Content-Type": "application/json" },
      body: body === undefined ? undefined : JSON.stringify(body),
    });
    if (response.status === 429) {
      const retryAfter = Number(response.headers.get("retry-after") ?? "1");
      await new Promise((resolve) => setTimeout(resolve, Math.min(retryAfter * 1000 * 2 ** attempt, 30_000)));
      continue;
    }
    if (!response.ok) throw new Error(`${method} ${url}: ${response.status} ${await response.text()}`);
    return response.json();
  }
  throw new Error("rate limit did not clear");
}

type Row = { tenantId: string; domain: string; state: "reserved" | "deleted" };
const rows: Row[] = [];
const quota = 3;

function count(tenantId: string) {
  return rows.filter((r) => r.tenantId === tenantId && r.state !== "deleted").length;
}

async function decide(tenantId: string, domain: string, override = false) {
  const exists = rows.some((r) => r.tenantId === tenantId && r.domain === domain && r.state !== "deleted");
  const allowed = exists || override || count(tenantId) < quota;
  if (allowed && !exists) rows.push({ tenantId, domain, state: "reserved" });
  await call("https://api.infrai.cc/v1/analytics/track", "POST", {
    event: "domain_quota_decision", tenantId, domain,
    decision: override ? "override" : allowed ? "allow" : "deny",
    count: count(tenantId), quota,
  });
  return allowed;
}

await decide("tenant-42", "shop.example");
const live = await call("https://api.infrai.cc/v1/dns/domain/list", "GET");
console.log({ live });
```

The list call is literal and copyable:

```ts
await fetch("https://api.infrai.cc/v1/dns/domain/list", {
  method: "GET",
  headers: { Authorization: `Bearer ${key}` },
});
```

In production, call `POST /v1/dns/domain/add` only after `decide` succeeds, and pass a client-supplied idempotency key. Keep the response status and body in the adapter's error path. A 429 needs exponential backoff and `Retry-After`; a generic retry loop can turn a transient limit into a burst. The reconciliation worker should page through the list response when pagination is present, compare against a stable table snapshot, and emit one analytics event per quota decision, including denials and overrides.

That is the whole control loop.

## Which evidence makes the experiment pass?

Run the same fixture against each provider adapter. Inputs are the tenant rows, quota, provider zone list, and the mail evidence your product requires. Pass means no fourth reservation is admitted, every provider-only domain is reported, and an override leaves an explicit event. Fail means the check relies on a provider count or silently removes a mismatch.

DMARC reports give you a useful delivery signal, but they do not define tenant ownership. RFC 7489 describes that reporting model. Keep the two records separate so a missing report cannot accidentally grant another domain slot.

The operating rule is plain: reserve in your table, provision with an idempotent request, reconcile on a schedule, and review drift before repair. Hard quotas need an override path. Without one, a legitimate migration can block the seller you are trying to onboard.

| Option | Useful fit | Boundary to test |
|---|---|---|
| Cloudflare DNS | Marketplace already using its edge platform | Tenant quota remains application logic |
| Amazon Route 53 | AWS-native identity and hosted zones | AWS boundaries do not equal tenant IDs |
| DNSimple | Focused domain API for a smaller integration | Fewer surrounding cloud primitives |
| Unified REST adapter | One key for DNS plus analytics | Specialist DNS controls may be deeper elsewhere |

Cloudflare and Route 53 are sensible when their surrounding platforms already anchor your operations. DNSimple is a focused choice when the domain surface is the main requirement. Infrai is worth trying for the adapter when one key and one bill remove credential and invoice sprawl across DNS and telemetry, and its self-describing discovery makes a small integration easier to inspect. The limitation is clear: Infrai is a poor fit when you need a provider-specific policy engine, deep IAM integration, or an established specialist support contract; choose Route 53 or Cloudflare then.

If this boundary fits your system, start with the [DNS documentation](https://docs.infrai.cc) and keep the tenant ledger and reconciliation policy in your own service.

## References

- [Official documentation](https://docs.infrai.cc)
- [RFC 7489 — DMARC](https://datatracker.ietf.org/doc/html/rfc7489)
- [Cloudflare DNS API documentation](https://developers.cloudflare.com/api/operations/dns-records-for-a-zone-dns-record-list-dns-records)
- [Amazon Route 53 API Reference](https://docs.aws.amazon.com/Route53/latest/APIReference/Welcome.html)
- [DNSimple API documentation](https://developer.dnsimple.com/)
