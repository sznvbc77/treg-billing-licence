# Is treg.to legit? Who runs it, what one call actually costs, and what the "open source" licence really permits (terms, licence and billing checked)

treg.to is a real, operating service. The company named in its terms, privacy policy and support page is **Superdesign Dev Pty Ltd**, an Australian private company in New South Wales whose ABN has been active since **4 September 2025**, and its source code has sat in a public GitHub repository since **15 July 2026**.

The part worth knowing before you attach a company card: the hosted product is in early access, and the terms state plainly that there is **no uptime commitment and no support commitment**. What follows is who is behind it, what a call really costs across the catalog, and the limits that only show up in the licence file and the fine print.

> **Quick read:** worth a top-up if you already run an agent in Claude Code, Cursor or similar and burn a few hundred lookups a month across vendors you would otherwise buy seats for. New accounts get **$1.00 of credit once**, there is **no subscription**, and metered spend carries a default ceiling of **$5 per team per day**. 👉 [Start with the $1.00 credit and a prepaid balance](https://go.treg.to/frvps)

## Billing facts: what you actually sign up for

There is no plan ladder to compare. treg runs one prepaid balance account, metered per call at whatever the upstream provider charges. So the useful table is the billing rules, not a pricing tier grid.

| Item | What's verified (checked 2 December 2026) |
| --- | --- |
| How you pay | Prepaid balance, metered per call. No seats, no monthly minimum, no annual plan to compare. |
| Markup | 0%. Calls bill at the provider's own rate, and the rate is visible before the call (`treg catalog get <id>`); the actual charge comes back in the `X-Treg-Cost-Micro` response header. |
| Free credit | **$1.00**, once, for a new team. |
| Your own provider keys | Never metered. A key your team registers is used first. |
| Spend caps | Default **$5 per team per day** on metered spend (support page), plus per-member daily call caps set by an admin. A routed-tool attempt is capped at $1 by default. |
| Failures | Provider errors, timeouts and treg's own 503s bill $0. A miss on a per-success tool settles at $0.00. A per-call tool bills the call whatever comes back. |
| Empty balance | Returns a 402 with a top-up link; calls on your own keys keep working. |
| Refunds | The terms don't say whether unspent purchased balance can be refunded. Promotional and referral credit is never refundable or redeemable for cash. |
| Payment handling | Card payments run through Stripe; treg doesn't touch card numbers. Nothing is charged to a card you haven't saved, and auto top-up only runs if you switch it on. |
| Opening an account | [Create a team and claim the $1.00 credit](https://go.treg.to/frvps) |

Two details in the billing mechanics are easy to miss and change the maths. Repeat questions served from treg's cache are billed at a tenth of the price, and a team can opt out of that archive. Retries sent with the same `Idempotency-Key` return the stored answer and charge nothing.

## Who is behind treg.to?

| Check | What we found |
| --- | --- |
| Operator | Superdesign Dev Pty Ltd, named as operator in the terms, privacy policy and support page. |
| Registration | ABN Lookup lists it as an Australian private company in New South Wales, ABN active since 4 September 2025. |
| Founders | Jason Zhou. In an October 2026 podcast he described treg as a spin-out of an internal data service built for an earlier product, with founding engineer Tianxin Shi joining him. |
| Funding | Australian seed fund Side Stage Ventures lists Superdesign in its portfolio. No round size or other investors have been announced publicly. |
| Code | `superdesigndev/treg` holds server, CLI, skills and docs: 10.1k stars and 6,612 commits on 2 December 2026, latest release `v1.0.0-beta.5`, marked pre-release. |
| Terms | Effective 22 July 2026, last updated 20 November 2026. |
| Support | Email to dev@treg.to with a stated aim of two working days; bugs go to public GitHub issues. No SLA. |
| Reviews | Product Hunt: 4.5 from 2 reviews, both written by founders of other products. Trustpilot: profile unclaimed, zero reviews. |

That set of evidence supports one conclusion and not another. A registered company with a public repo, a named founder and a fund that lists it is a real business shipping real code. None of it says the service stays up during your nightly job, and the terms are explicit that it might not.

## Does a three-month-old domain mean it's a scam?

The domain was registered on **13 August 2026** through Porkbun and expires 13 August 2027, which makes it roughly four months old at the time of writing. Automated scanners handle that fact differently. One gives treg.to a scam score of 16/100 (low risk) while flagging the domain age as a caution. Another scores it 0/100 with nine security engines returning clean, then its AI deep-dive returns 41/100 "suspicious" on a single flag: unknown domain age.

Neither result is a certification and neither is an accusation. New domains are structurally penalised by these tools because most scam sites are new, and the same scoring gives no credit for an ABN, a public repository or a signed payment processor. One scanner also mentions "threat detection: medium" without naming a single vendor that flagged the site, which is not something you can act on.

## What one call actually costs

treg publishes run receipts, and they are the most useful numbers on the site because they show total metered spend for a whole job rather than a per-call fantasy.

- 50-keyword research run: **$0.11**
- 100 backlink summaries via Serpstat: **$0.25**
- 100 keyword-volume requests via DataForSEO: **$9.00**
- Lead list: 50 companies in, 27 kept by a filter gate before any paid step, 20 verified deliverable leads out, **$2.33 total (about $0.12 per lead)**. The same filter without the gate cost $3.62 for 27.

The spread between providers doing the same job is the part that decides whether this saves you money. A backlink summary costs **$0.0025** on Serpstat and about **$0.0133** on Moz. A work-email lookup costs **$0.00483** on QuickEnrich (100% success rate across 600,414 calls) against **$0.0245** on Hunter.

Which brings up the homepage panel that adds Semrush, Moz, Crunchbase and Hunter seats to "$371/mo of seats → cents per call." Checked against the live catalog on 2 December 2026: Semrush and Crunchbase entries only run on your own key, and Hunter's own email find is $0.0245, not $0.004. The cheap per-call numbers come from different providers doing a similar job. That's a fair comparison of tasks and a misleading one of brands. If your team trusts Semrush's numbers specifically, you will keep paying for Semrush either way.

Prices move, and the catalog grows. On **2 December 2026** it listed **4,292 endpoints across 145 providers**, heaviest in people and company data, social platforms and SEO. Treat that as a snapshot and check the live catalog before you budget.

👉 [Claim the $1.00 credit and price your own workflow against the live catalog](https://go.treg.to/frvps)

## Four things the marketing pages don't spell out

**The licence carries extra terms.** The site footer says "100% open source · AGPL." The LICENSE file says Apache 2.0 with added terms, and GitHub classifies it as non-standard. You can use it commercially and self-host it for your own organisation; you cannot offer it to others as a competing hosted service without written permission. If you run an agency or a SaaS and were planning to resell access, that clause is your blocker, not the price.

**The refund clause is blank where it matters.** Nothing in the terms says whether unspent purchased balance is returnable. Promotional and referral credit is never refundable and never convertible to cash. Assume top-ups are committed money until someone at treg tells you otherwise in writing.

**The audit log is not your billing record.** The integration guide states that audit rows get shed under load. The billing ledger is the authoritative record of what you spent; the call log is best-effort. Reconcile invoices against charges, not against logs.

**Data retention has no public answer.** The privacy policy says credentials, skills and connected-account data are never sold and never used to train models, names its processors including Render for hosting and Intercom for support, and states GDPR. Whether request and response bodies are written to disk, and for how long, was raised publicly in September 2026 and I could not find a published answer. If you plan to route client emails or prospect lists through it, get that in writing first.

👉 [Open a team account and test the caps before you commit a card](https://go.treg.to/frvps)

## It is not an LLM router

Search the catalog for "chat completions" and the only hit is Exa's cited-answer tool. Search "Anthropic Claude" and you get nothing. Same for ElevenLabs. treg sells data endpoints to agents, not model inference. If you wanted one balance to cover Claude calls and a backlink lookup, that isn't this product; Locus Pro is the hosted option built the other way round, starting from a zero balance.

## Who shouldn't pay for this

- **Anyone whose revenue depends on its nightly jobs.** No SLA, and treg's own published receipt admits Tomba ran out of capacity mid-run. The same receipt notes that of 19 generated outreach openers, 4 rated decent or better.
- **Content teams.** The 50-keyword run cost $0.11. The data was never the expensive part of writing.
- **Anyone who needs to bill their own customers per call.** That's an Enterprise conversation, not something the standard balance does.

A September 2026 third-party review scored it 5/5 on price per call, catalog breadth, setup speed and bring-your-own-key fairness, then 2/5 on reliability and SLA and 2/5 on data and compliance documentation, with the verdict that it suits pilots and side pipelines and needs a fallback wherever revenue is on the line. That split matches everything in the terms.

## How to decide

A few dozen lookups a month: spend the $1.00 credit on a task you actually have, and you will probably never top up. A few hundred lookups across many vendors: top up small, send `X-Treg-Route-Max-Cost` on every call so a bad route can't clear your balance, and leave auto top-up off until you've watched a week of charges land. Selling access to other people: read the added licence terms before you read the price.

Two questions to settle before you pay. Can you live without an uptime or support commitment for the workload you have in mind? And have you got a written answer on retention if personal data is in the payload? If both come back acceptable, the metering itself is honest: you can see the price before the call, the charge after it, and a ceiling on what any single attempt will take.

👉 [Start with the $1.00 credit and see what your own agent spends](https://go.treg.to/frvps)
