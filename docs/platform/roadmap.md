# Implementation roadmap and delivery gates

**Planning version:** 21 December 2026. All planned work and commercial milestones are unstarted/unverified in this baseline. Relative months begin only after owner approval; dates are sequencing estimates, not commitments. Do not treat a prior teacher-agent release as commercial-platform acceptance.

## Delivery strategy

Start with the smallest credible product: a mobile-friendly content catalogue plus one paid Excel learning package. Avoid paid infrastructure, paid ads, subscription complexity and self-service advertising until there is demonstrated demand. Validate proposed prices with real customers, with permission; do not fabricate sales or sign-ups. Every phase has an explicit stop/go decision.

| Phase / indicative window | Work packages | Deliverable and exit evidence |
| --- | --- | --- |
| P0 / weeks 1–2 | ML-01, ML-02 | Approved scope, ownership, cost ceiling, audience research and asset inventory; provider/licence/privacy feasibility; baseline metrics |
| P1 / month 1 | ML-03, ML-04 | Reviewable free catalogue and one original Excel product; mobile/device QA and actual learner feedback; no paid launch yet |
| P2 / month 2 | ML-05, ML-06 | Merchant-approved checkout and private downloads; sandbox acceptance, reconciliation, refund and release sign-off; first actual sales recorded separately |
| P3 / month 3 | ML-07, ML-08 | Verified employer job-listing pilot and institutional training enquiries; manual moderation and actual paid-listing or buyer-interest evidence |
| P4 / months 4–6 | ML-09, ML-10 | Premium learning membership only after repeat demand; direct sponsorship package and controlled campaign reporting; optional Google/YouTube approval applications |
| P5 / months 7–9 | ML-11, ML-12 | Self-service ads and evaluated optional educational AI only if pilots demonstrate demand, cost, security and safety viability |
| P6 / months 10–12 | ML-13 | Institutional licensing and measured scaling; international expansion only after payment, language, policy and operational readiness |

## Work packages (GitHub issue-ready backlog)

Record these stable IDs in issue/PR titles; dependencies are blocking unless explicitly revised. Proposed numerical validation thresholds are planning gates, not claimed results. Owner may adjust them before experiment launch and record why, without retrospectively changing results.

| ID / priority | Scope | Depends on | Acceptance and evidence |
| --- | --- | --- | --- |
| ML-01 / P0 | Product discovery, validate audience and employer problems | None | Interview at least 10 prospective adult learners and 5 employers/institutions with appropriate permission; anonymised findings; documented objections and willingness-to-pay hypotheses; owner selects first segment |
| ML-02 / P0 | Technical foundations, cost and release decisions | None | Inventory existing website/tutorial artefacts and rights; confirm repository/licence, environments, hosting commercial terms, cost alerts and ceiling, candidate payment providers and data handling; choose isolated architecture; no provisioning without approval |
| ML-03 / P0 | Media production and first Excel package | ML-01 | Inventory existing 50-question assets; scope a 20-exercise first release with datasets, worked answers and authentic screen recordings, then expand towards 50 only after validation; all included formulas and answers checked; sync captions; approved narration and full visual/audio/privacy QA; no unsupported completion claims |
| ML-04 / P0 | Public catalogue / lesson discovery | ML-02, ML-03 | Staging catalogue, courses/products, terms/privacy/contact, search and credible free sample; keyboard, mobile and low-bandwidth review; link and content checks; no checkout or ad tags on unapproved launch |
| ML-05 / P0 | Identity, order and payment adapter | ML-02, ML-04 | Confirm merchant onboarding, accepted methods, fees, currency, refunds and reconciliation; approved staging schema with RLS/tenant tests; verified webhook tests incl. forgery, duplication, wrong amount/currency, retry and late events |
| ML-06 / P0 | Entitlements, delivery and store launch | ML-05 | No access for unpaid/other-user/refunded order where applicable; short-lived links; receipt, refund and customer support workflows; tested provider sandbox reconciliation and owner approval before live checkout; actual settled orders, fees, refunds and net contribution logged |
| ML-07 / P1 | Careers MVP: verified employer listings | ML-02, ML-04 | At least 3 verified willing employers for pilot (proposed); manually reviewed job form and approved price/package; no applicant profiles; test scam rejection, broken/unsafe links, expiry, unauthorised edits and employer scope; free public browsing; document any payments separately |
| ML-08 / P1 | Institutional training and employer onboarding | ML-01, ML-03 | Training scope, proposal templates, one or more documented genuine buyer conversations; pilot if authorised; distinguish enquiry, signed agreement and settled receipts |
| ML-09 / P1 | Membership and renewal | ML-06 | Evidence of repeat purchases or repeat-use demand; recurring charge/refund/cancellation provider feasibility; transparent renewal, access expiry, reminders and cancellation tests; no unsupported recurring billing |
| ML-10 / P1 | Managed sponsors and optional platform monetisation | ML-04, ML-07 | At least one willing validated sponsor for pilot or defer; clearly labelled creative, dates/placement, transparent valid-event reporting and stop control; Google/YouTube eligibility and suitability review; only activate after approval and test placement policies |
| ML-11 / P2 | Advertiser portal, ad scheduling and reporting | ML-10 | Proposed gate: 5 completed paid direct campaigns and feedback indicating manual process is a bottleneck; organisation/RBAC tests; expiry, pause, budget cap, deduplication, invalid-traffic filtering and ledger/report reconciliation tests; no third-party network until further governance |
| ML-12 / P2 | Educational AI and optional user-controlled career suggestions | ML-02, ML-03, ML-07 | Define approved tasks and held-out evals; verify correctness, abstention, prompt injection, privacy, cost cap and failure handling; human review; no automated hiring decisions, no real learner agent integration |
| ML-13 / P2 | Scaling, licensing and international readiness | ML-06, ML-08; other modules only if gates met | Measured capacity/cost/retention and positive contribution where applicable; recovery test, approved contracts and support model; local payment, tax/privacy and policy review for each market; no expansion solely on hypothetical projected revenue |

## First implementation sprint (after review)

1. ML-01: define core adult professional learner and employer segments; prepare short discovery scripts and an anonymised findings log.
2. ML-02: collect existing project locations, asset versions, permissions and provider constraints; choose repository/deployment boundary and freeze a zero-paid-resource rule until owner changes it.
3. ML-03: select and verify a bounded first Excel package from existing educational work; freeze question IDs, datasets, expected answers, narration plan and reproducible QA checklist.
4. ML-04: design public catalogue information architecture and low-bandwidth acceptance checklist; implementation waits on scope and platform decision.

Do not request a new paid service, merchant charge, migration, actual vacancy publication or production deployment simply because the roadmap is approved.

## Definition of ready / done

Ready: work package has a user problem, approved scope, dependencies, explicit non-goals, owner/implementer and reviewer, test plan, data classification and cost impact. Done: reviewed code or content, evidence of acceptance, user-facing docs, negative-path tests, unresolved risks and rollback/disable path. PR records exact commit, environment, commands, exit status, and links to test/observation artefacts. CI status, intended-device checks, market validation and real-provider acceptance are distinct; no fictional results.

Maintain proposed → ready → in progress → review → accepted/deferred status in GitHub. Use one issue per authorised work package as it is scheduled. Keep a tracking issue for the programme rather than opening speculative implementation tickets for every later phase. Only approved scope changes can move a gate; preserve original results and reasons.

## Decisions requiring owner review

- Repository and commercial licence boundary versus the existing Apache-licensed teacher prototype.
- Whether/where existing Excel and tutorial artefacts can be reused; actual package completeness.
- Initial target audience, product pricing, employer packages, discovery thresholds and release timing.
- Commercial-use hosting terms, usage ceilings, payment provider and merchant verification.
- Launch approval, privacy/retention policy, data access, legal/tax/marketing requirements, moderation ownership and customer support.
- Future AI provider, usage bounds, independent evaluations and permitted data; separately approved teacher-agent changes.

See [architecture](architecture.md), [business measurement](business-model.md) and [governance](governance.md).
