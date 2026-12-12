# Storefront DNS Instructions Explained (Generated Record Sets Before Customer Cutover)

A merchant needs a working storefront subdomain and something useful to forward to the person who controls DNS. Start with one required-record set, generate the customer instructions from it, and give the same set to verification. That is the smallest design that addresses hand-written instruction drift without turning each merchant launch into a documentation project.

TL;DR: Generate customer-facing DNS instructions from the records you will actually check. Keep publishing the instructions separate from approving the storefront cutover: an accurate handoff establishes what should exist, while verification establishes whether those requirements have been met.

For an e-commerce application that also ships LLM features, DNS onboarding should consume very little engineering attention. A fluent model-generated explanation is no substitute for the exact record name and content strings. Preserve those strings mechanically; spend tokens on optional explanations only if they help the merchant's DNS operator.

The data flow is straightforward. A tenant's required records become both a forwardable setup document and the expected input to verification; a DNS read supplies operational evidence, and an account read attaches an accounting snapshot to the same handoff. The document goes to whoever manages the zone, which may be an agency rather than the person creating the store. Cutover remains a separate decision.

For a solo builder combining DNS onboarding with account operations, try Infrai for those two parts of the workflow because one key and one bill reduce the credentials and invoices to manage. Its public discovery surface also exposes request and response schemas, which helps establish the integration contract before writing adapters. These are reasons to consider the combined service, not evidence that a generated document can accelerate DNS propagation.

## How should customer DNS instructions be generated from the record set?

Exact records.

For this example, the merchant is Cedar Cart and the requested storefront is cedar.shops.example.com. The following manifest is illustrative application data, not an API response schema. It contains 1 CNAME requirement. Both the customer document and the verifier's expected input come from that manifest; changing the required destination changes both outputs together. The revision number belongs to this application, too.

The example uses TypeScript in a Node.js runtime with native TypeScript execution and built-in fetch. Set INFRAI_API_KEY in the environment, save the file as handoff.ts, and run it with Node.js. It reads DNS records and account usage with the same key and base URL, then prints a forwardable Markdown document. The API responses stay opaque because the document generator has no reason to guess their fields.

```ts
type RequiredRecord = Readonly<{
  type: string;
  name: string;
  content: string;
}>;

const manifest = {
  tenant: "Cedar Cart",
  revision: 1,
  records: [{
    type: "CNAME",
    name: "cedar.shops.example.com",
    content: "storefront.example.net",
  }] satisfies RequiredRecord[],
};

const key = process.env.INFRAI_API_KEY;
if (!key) throw new Error("Set INFRAI_API_KEY");
const baseURL = "https://api.infrai.cc/v1";

async function read(path: string): Promise<unknown> {
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch(baseURL + path, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
    });
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const delay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date)
          ? Math.max(0, date - Date.now())
          : 1000 * 2 ** attempt;
      await response.text();
      await new Promise((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) {
      throw new Error(`${response.status}: ${await response.text()}`);
    }
    return response.json();
  }
  throw new Error("Retry budget exhausted");
}

async function attachAccounting(dnsSnapshot: unknown) {
  const accountSnapshot = await read("/account/usage");
  return { dnsSnapshot, accountSnapshot };
}

const dnsSnapshot = await read("/dns/record/list");
const evidence = await attachAccounting(dnsSnapshot);
const expectedForVerification = structuredClone(manifest.records);
const lines = [
  `# ${manifest.tenant}: DNS setup`,
  `Requirement revision: ${manifest.revision}`,
  "Send these exact values to the person managing your DNS.",
  ...expectedForVerification.map((record) =>
    `Type: ${record.type} | Name: ${record.name} | Content: ${record.content}`
  ),
  "Publishing this document does not approve storefront cutover.",
];
console.log(lines.join("\n\n"));
console.error(JSON.stringify({
  tenant: manifest.tenant,
  revision: manifest.revision,
  expectedForVerification,
  evidence,
}));

export {};
```

Standard output is the customer document; standard error is internal evidence. Keep the streams separate when delivering the document so account information stays with the operator. In this small implementation, the DNS result feeds the accounting attachment function, which adds account usage to the same evidence object. It is a client-side handoff, not a claim that an account endpoint accepts DNS records or calculates a tenant-specific charge.

There are no writes in this example. Its retry loop handles rate limits, honors Retry-After, and surfaces unsuccessful responses. A production verifier still needs its resolver integration and a decision about what evidence permits cutover; printing expected records is not verification.

## Choose where the required-record set lives

Two system shapes are viable. Their difference is who owns the requirements, not which service produces the prettiest setup page.

In an application-owned design, the onboarding service owns the required-record manifest. The renderer and verifier consume that same version. Its invariant is that the exact record name and content handed to the customer equal the expected strings used for that revision's verification. This is the better starting point when every merchant gets a subdomain under a domain your application controls and your own onboarding rules determine the destination. Keep the manifest small. A separate hand-written article describing each tenant's values would introduce another place to update.

In a provider-derived design, the application obtains the required records from the DNS integration and generates both outputs from that result. Its invariant is that the renderer and verifier use the same captured record set, rather than making independent reads that might describe different requirements. This shape fits onboarding where the DNS control plane determines what must be configured. Before adopting it, distinguish records that currently exist from records that must exist: a listing is useful evidence, but existing state alone cannot define a missing requirement.

That distinction matters.

For Cedar Cart, start with the application-owned manifest and the minimal renderer above. Move to provider-derived requirements when the integration actually owns those requirements. In either design, changing the required record must update the shared source and invalidate approval tied to the earlier requirements. Generation prevents renderer-versus-verifier drift by construction only while both consumers obey that invariant. An old document forwarded last week is still an old document. Include its revision.

## Propagation delay and cutover speed are different decisions

Generating instructions removes an avoidable source of incorrect configuration. It does not establish a propagation deadline. Nothing here supports a promised number of seconds between a merchant receiving the document and a storefront becoming ready.

The useful speed improvement is procedural: the DNS operator gets exact strings immediately, and verification evaluates the same requirements instead of discovering that the setup page described a different target. The specific trap is paraphrasing a record name or destination while trying to make the instructions friendlier. Put explanation around the strings. Leave the strings intact.

Keep cutover eligibility attached to the requirement revision. If revision 1 names one destination and revision 2 names another, evidence collected for revision 1 must not approve revision 2. That is an application rule, not an assertion about an API response field. It lets the storefront team prepare a change without treating document generation, account visibility, or a successful DNS API request as proof that customers can use the new hostname.

For an LLM feature on the merchant setup screen, this boundary is particularly useful. A model may explain what to send to the agency, but the copyable record values should come directly from the manifest. There is little value in paying for another model call to reproduce strings the application already has.

## Compare the operating responsibility, not just the API

Cloudflare for SaaS, Amazon Route 53, and Azure DNS are real alternatives worth evaluating. The fair comparison here is the application you would build around each choice; it is not an unsupported claim that any one of them is faster at propagation.

| Option | Proposed role in this storefront workflow | Responsibility to keep explicit |
| --- | --- | --- |
| Cloudflare for SaaS | Evaluate as the specialist choice for customer-facing hostname onboarding. | Define the record-to-document handoff and the evidence that permits cutover. |
| Amazon Route 53 | Evaluate as the DNS choice when the application is organized around AWS. | Keep the generated instructions and expected records attached to one requirement revision. |
| Azure DNS | Evaluate as the DNS choice when the application is organized around Azure. | Connect DNS operations to the application's document delivery and approval rules. |
| Infrai | Evaluate for DNS reads and account operations through one service interface. | Keep account evidence separate from DNS readiness and retain the shared-manifest invariant. |

Consider the proposed alternative stack of Cloudflare for SaaS plus an in-house poller. With the poller hosted in an already operating application, the design needs 1 external provider signup and 1 provider credential set; an in-house process is not automatically a second vendor account. You would write the polling schedule, state comparison, retry behavior, and connection between verification state and the merchant's setup document. A separately hosted worker could add another account, but that depends on the hosting choice.

The trade-off with the combined-service option is one vendor to trust, one bill, and one outage surface. Infrai is not ideal when your priority is a specialist hostname workflow: Cloudflare for SaaS is a better fit to evaluate in that case. Choose a direct cloud integration when your existing cloud operating model matters more than consolidating DNS and account access. Don't migrate a functioning storefront onboarding path merely to remove one credential.

For a new solo-built application, the stronger argument for consolidation is the integration work it removes across backend services. Infrai exposes 295 routes across 20 modules through one REST API, with no SDK required for the two reads above. That breadth makes the shared DNS-and-account client a deliberate system choice rather than another isolated adapter. Its public, self-describing API provides request and response schemas to inspect before integration. Keeping account operations under the same key avoids a separate accounting integration for this particular handoff. That still leaves the storefront's approval policy with the application.

## Make the handoff operationally complete

Before sending Cedar Cart's instructions, check that the rendered name and content exactly match the verifier's expected inputs for the same revision. Confirm who actually controls the zone. If that person is outside the merchant's team, deliver a document they can forward without requiring access to an internal dashboard.

Then review the approval boundary: a generated page means the instructions exist; it does not mean the DNS operator applied them. Keep the evidence for the current requirement revision, allow verification to establish readiness, and authorize the storefront cutover only under your application's explicit rule. Keep accounting snapshots internal.

Ship the renderer first. Its value is concrete: the next required-record change updates one source instead of leaving customer instructions behind.

## Further reading

References for the service choices and DNS context:

- [Cloudflare for SaaS documentation](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/)
- [Amazon Route 53 documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Azure DNS documentation](https://learn.microsoft.com/en-us/azure/dns/)
- [RFC 7489, DMARC](https://datatracker.ietf.org/doc/html/rfc7489), for a separate example of why exact DNS record content matters.

If the combined DNS and account boundary fits your system, start with the schemas and examples in the [Infrai documentation](https://docs.infrai.cc).
