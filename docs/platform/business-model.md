# Business model, validation and measurement

**Status:** assumptions to test; no proof of market demand, approved advertising account or revenue is implied.

## Revenue map

| Channel | First sellable offer | Validation |
| --- | --- | --- |
| Digital resources | Original Excel workbook + worked answers + tutorial | Purchase intention, then settled sales and refund/support burden |
| Premium courses | Structured Excel/statistics/data-science learning paths | Course completion and feedback; paid demand |
| Institutional training | Scoped applied Excel, statistics or analytics training | Qualified buyer, signed scope and settled invoice separately |
| Careers | Verified employer job post, featured listing or employer branding | Employers willing to pay; genuine listings, useful candidate referrals |
| Direct sponsorships | Fixed term clearly labelled placements | Signed sponsor agreement, delivery evidence and renewal |
| Memberships | Access to premium learning library | Repeat-use and renewal evidence |
| AI software / licences | Evaluated bounded tools or institutional licence | Buyer need, per-user cost, safety acceptance and contract |
| YouTube advertising | Approved monetised original videos | YouTube Studio eligibility/review and actual statements |
| Website ads | Approved AdSense placements | Provider review, suitable pages, valid traffic and actual statements |
| Affiliate marketing | Clearly disclosed relevant referral | Partner approval, actual commission confirmations and user benefit |

Google Ads is paid customer acquisition, not publisher income. Do not assume Google AdSense or YouTube acceptance, a paid domain's availability, or any specific RPM. Consult official [AdSense eligibility](https://support.google.com/adsense/answer/9724), [invalid traffic](https://support.google.com/adsense/answer/16737), [YouTube Partner Programme](https://support.google.com/youtube/answer/72851) and [monetisation policies](https://support.google.com/youtube/answer/1311392) before applying; check current country/payment and platform conditions. Do not click own ads, incentivise clicks, generate false impressions or use untrusted traffic sources. Do not use public analytics/advertising integration on the existing teacher prototype.

## Commercial validation

Run a small adult-professional learning pilot starting with original Excel tasks and a free downloadable sample. Offer a clear paid package and collect honest feedback. An earlier proposed indicative price was TZS 15,000 for a larger workbook/masterclass; validate deliverable scope and price before making an offer. Careers packages may include fixed-duration standard and featured listings; keep jobseekers' browsing and external applications free, validate employer demand and publish pricing only after owner approval.

The public repository must not contain customer contracts, payment secrets, negotiation details, individual candidate records or revenue records with personal information. Maintain confidential business evidence in an authorised restricted location.

## Revenue model

All amounts in TZS unless flagged otherwise. Illustrative arithmetic, not a forecast or claim of results:

- 100 digital product units at TZS 15,000 = TZS 1,500,000 gross receipts before refunds, fees, tax and other costs.
- 10 verified employer listings at a hypothetical TZS 30,000 = TZS 300,000 gross receipts.
- Combined illustrative gross = TZS 1,800,000, assuming both sets of transactions settle and there is no overlap. An unsuccessful launch could return zero revenue.

Recognise gross sales, discounts, refunds, chargebacks, processor fees, tax provisions, delivery/hosting/model costs and staff/content/support costs separately. Do not equate gross revenue with profit. Define reporting periods and currencies; mixed-currency reports require documented exchange-rate source/date. Direct ad billing and Google/YouTube third-party earnings are separate and reconciled to provider/merchant statements. Do not count invoices, pending payments or hypothetical traffic as settled cash.

Website ad estimate = page views / 1,000 × assumed page RPM. Video revenue estimate = eligible reporting-basis views / 1,000 × corresponding reported or explicitly hypothetical RPM. Advertising forecasts remain sensitivity scenarios, not guaranteed income. Use actual provider reports when available.

## Measurement and event contract

| KPI | Calculation / units | Main source |
| --- | --- | --- |
| Product conversion | Settled unique buying sessions / eligible sessions, same cohort/window | First-party analytics joined to orders in aggregate |
| Gross receipts | Sum verified settled amounts by currency / period | Payment ledger + reconciliation |
| Contribution | Receipts less refunds, processor and directly incurred delivery costs (report accounting assumptions) | Reconciled ledger and cost records |
| CAC | Attributable acquisition spend / new paying customers; show unattributed spend and denominator | Campaign spend + deduplicated new customers |
| Retention | Cohort repeat buyers or active membership renewals / eligible initial cohort | Entitlements/subscriptions |
| MRR | Active recurring contracted monthly-normalised revenue; exclude one-off sales | Verified subscription records |
| Churn | Starting active subscribers lost during period / starting active subscribers | Subscription lifecycle |
| Job quality | Approved listings, employer verification coverage, reports/resolution, valid outbound application referral clicks | Careers ledger; clicks are not hires |
| Campaign delivery | Valid impressions, valid clicks, filtered counts, CTR = valid clicks / valid impressions | Direct-ad event ledger |
| Educational quality | Correctness/rubric results, completion and feedback; no unsupported learning impact claim | QA and opt-in feedback |
| Operating health | Errors, checkout success, webhook/reconciliation lag, spend and moderation turnaround | Observability and work queue |

Use server-generated event identifiers; record event name/version, UTC occurrence and receipt times, source, pseudonymous session ID where permitted, consent state, content/campaign/job reference, and deduplication key. Payment events also carry authoritative order and provider references in restricted storage. Do not send names, emails, CVs, precise addresses, payment details or learner records to advertising/analytics systems. Collect necessary events only; review retention and purpose before launch. Attribute campaign and product metrics by cohort and time window; disclose missing, blocked or invalid events and avoid circular attribution.

## Cost and expansion decisions

Start with commercially permitted free/low-cost staging resources only if approved; provider free tiers and usage conditions may change. Website publication, hosting, payment processing, domain, merchant settlement, storage, model inference, marketing and support can create costs. Use explicit spending limits/alerts and halt paid work pending owner approval. Check tax/accounting and payment compliance with appropriate qualified local professionals before launch. Prioritise actual customer validation and measured contribution over ambitious speculative traffic targets.
