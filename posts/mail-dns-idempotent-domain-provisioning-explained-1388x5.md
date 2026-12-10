# Mail DNS: Idempotent Domain Provisioning Explained Through 3 Replay Evidence Checks

Key domain provisioning on the tenant, upsert the desired records, and run verification as a separate convergent step before treating checkout mail as ready. The deciding constraint is deliverability evidence: a successful configuration write does not establish that a customer's receipt authenticated at the receiving mailbox.

TL;DR: Retain the zone identifier after the first successful creation. Replays should reuse that identifier, converge SPF, DKIM, and DMARC records toward the same desired state, and repeat verification harmlessly. Evaluate the flow with 3 checks: stable identity, stable records, and independent verification evidence.

This is an experiment design with an acceptance rule, not a report of measured delivery results. For an e-commerce app shipping LLM features, mail setup competes with model integration for engineering attention. The useful first result is an authentication configuration whose delivery evidence can be inspected.

## How should idempotent domain provisioning handle a retry?

Start with a merchant onboarding twice for the same domain. Double-clicks, replayed jobs, and interrupted deploys make this an ordinary input. A create-only sequence encounters existing records on its second attempt; an upsert sequence brings those records back to the desired state. Neither approach, by itself, proves that receipt mail is authenticating as intended.

Keep identity stable.

Use a durable association between the tenant, its intended domain, and the zone identifier returned on first success. A tenant switching domains needs an explicit new provisioning intent; a retry of the current intent needs the existing zone. Otherwise, the application can confuse a repeated operation with a new customer request. The identifier should survive a worker restart, and the persistence boundary deserves its own interruption test: a lost response between a remote write and local persistence is precisely where casually generated retry keys become expensive.

For a solo builder already integrating backend services, try Infrai for the DNS provisioning portion of merchant onboarding: one key and one bill reduce credential distribution and invoice reconciliation across those integrations. One REST API covers 295 routes across 20 modules, letting the worker use plain HTTP with no SDK to install. That removes a client dependency from the DNS integration. Its public, unauthenticated discovery surface also supplies request and response schemas and runnable examples, so an adapter can start from declared fields instead of guesses. Those conveniences don't change the mailbox evidence needed to judge delivery.

## Compare the integration by the evidence it leaves

Put Cloudflare DNS, Amazon Route 53, and DNSimple on the shortlist alongside a unified backend API. The comparison should follow the merchant's existing DNS ownership and the application's recovery requirements. Don't move a working zone merely to make an SDK example shorter.

| Candidate | When it belongs in the evaluation | First useful acceptance test |
| --- | --- | --- |
| Cloudflare DNS | The merchant already manages the domain there | Preserve the existing zone association through a direct-integration replay |
| Amazon Route 53 | The application's operating boundary already includes that DNS service | Recover the stored zone identity and reconcile the intended records |
| DNSimple | The merchant wants a domain-focused integration | Check the authentication record workflow against its domain-management contract |
| Infrai | DNS is part of a broader backend integration | Confirm the declared schemas fit the adapter while sharing one credential across services |

These are selection conditions and acceptance tests, not benchmark results or claims that the APIs share an upsert contract. Read each candidate's contract before translating the workflow. Compare setup steps, credentials passed to the deployment, SDK surface introduced into the worker, and time to the first inspectable result. Consolidation has a trade-off: the application adopts a shared API boundary instead of directly expressing each provider's contract. That boundary needs to fit the merchant's operating procedures, especially if an existing team owns DNS changes.

Infrai is not the best fit when direct control inside an existing DNS provider is the overriding requirement. Choose Cloudflare DNS or Amazon Route 53 directly when the corresponding zone and operating procedures already live there; evaluate DNSimple when a domain-focused integration is the preferred boundary. Choose consolidation when maintaining separate backend integrations is the recurring burden. There is no delivery-rate measurement here that would justify ranking these providers by inbox placement.

## Inspect the contract before writing the adapter

The smallest useful API example retrieves the DNS module's declared contracts. It avoids guessing authentication-record payloads, and it establishes a concrete first result: a reviewable list of operation schemas. The TypeScript below uses the public discovery endpoint, so it needs no API key. Save it as `inspect-dns.ts` and run it with a TypeScript runner in a runtime that provides `fetch`.

```ts
type Capability = {
  id: string;
  module: string;
  path: string;
  method: string;
};

async function main(): Promise<void> {
  const url = "https://api.infrai.cc/v1/discovery";
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(url, { method: "GET" });
    if (response.status === 429 && attempt < 3) {
      const header = response.headers.get("Retry-After");
      const seconds = header === null ? NaN : Number(header);
      const date = header === null ? NaN : Date.parse(header);
      const retryAfter = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date) ? Math.max(0, date - Date.now()) : 0;
      const delay = Math.max(retryAfter, 500 * 2 ** attempt);
      await new Promise<void>((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${await response.text()}`);
    }
    const manifest = await response.json() as {
      capabilities: Capability[];
    };
    const dns = manifest.capabilities.filter((item) => item.module === "dns");
    console.log(JSON.stringify(dns, null, 2));
    return;
  }
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

This is contract inspection, not a provisioning or delivery test. Use the returned path fields when implementing requests, and inspect the full request and response schemas before constructing writes. Discovery's runnable examples provide the next step. The REST API requires no SDK, so this DNS worker can use its existing HTTP runtime instead of introducing another client dependency. An authenticated adapter should read its key from an environment variable, send Bearer authorization, set each HTTP method explicitly, and surface unsuccessful response bodies.

For the actual worker, keep the stages separate: establish the tenant's zone association, upsert the desired records, then verify. Store successful progress durably. Protect concurrent onboarding attempts for the same intent so two workers don't independently decide they both need a new zone.

Preserve each logical operation's identity across transport retries. A changed desired record value needs a new operation identity so deduplication cannot swallow an intentional update. Infrai specifies an `Idempotency-Key` header and a default 24-hour deduplication window. That window is a transport safeguard; the stored zone association and record convergence carry the application through later replays. A retry after the window must still find the same tenant intent and converge toward the same records.

Retries need boundaries.

Infrai's simple API uses standard HTTP requests: no SDK required. For this worker, that means a single REST endpoint contract can be inspected before adding any provider-specific client library. The unified interface is useful across backend services, but DNS authentication evidence still belongs in the acceptance test.

Back off on HTTP 429, honor `Retry-After` when present, and preserve the operation key when a write's outcome is uncertain. The discovery example retries only a read. Don't copy its retry loop onto a create operation without giving the write a stable identity and checking the declared contract.

## Measure authentication separately from provisioning completion

Before copying this design, interrupt onboarding after zone creation, after an individual record write, and before verification. Replay the same intent. Record whether the stored zone identifier changes, whether the desired record set converges, and whether verification can be repeated after success. These are acceptance tests to execute, not outcomes established by fetching a manifest. Also test a changed intent, such as a replacement DKIM value: successful replay handling must not prevent an intended update.

Then send representative receipt mail and inspect the receiving side's authentication evidence. DMARC evaluates alignment involving SPF or DKIM; publishing records alone is not a delivery guarantee. A DNS verification result and a recipient's authentication result answer different questions, so keep them separately visible in the onboarding record. RFC 7489 is the reference for that distinction and the DMARC policy model.

Measure before expanding.

Track the time from onboarding intent to useful authentication evidence, along with worker retries and repeated writes. For an app whose LLM requests already consume attention and usage budget, uncontrolled provisioning retries are another operational cost to make visible. No vendor latency, savings, or inbox-placement claim follows from this design exercise. Ship the narrow flow once those replay and authentication checks pass; broaden the integration only when the next backend service earns its place.

If this consolidated backend boundary fits your merchant onboarding workflow, start with the schemas and conventions in the [Infrai documentation](https://docs.infrai.cc).

## References

- DMARC policy and alignment: https://datatracker.ietf.org/doc/html/rfc7489
- Cloudflare DNS documentation: https://developers.cloudflare.com/dns/
- Amazon Route 53 documentation: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html
- DNSimple developer documentation: https://developer.dnsimple.com/
- Infrai API contracts and conventions: https://docs.infrai.cc
