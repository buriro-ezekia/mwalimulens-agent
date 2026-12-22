# Proposed commercial platform architecture

**Status:** design proposal; no components below should be represented as deployed or verified. The existing [teacher agent](../../ARCHITECTURE.md) remains a separate, local synthetic-data product.

## 1. Architectural decisions

- Start with a modular monolith, not a microservice fleet. Keep module interfaces explicit and use one transactional database with logically separated schemas and strict access rules. Split a module into a service only when measured load, security isolation or operational needs justify it.
- Use a mobile-first, accessible, low-bandwidth public web application. Stateless public pages may use static generation or cached server rendering; account, checkout and administrative actions require a trusted server.
- Proposed stack: TypeScript/Next.js for the commercial web application; PostgreSQL and Supabase Auth/storage as candidates for identity, database and artefacts; Python for content QA and batch analysis; a payment-provider adapter; Git-based CI. Select versions, providers, service limits, commercial usage terms, residency and costs at P0. These are candidates, not commitments or current installations.
- Preserve the existing Python/MCP/Ollama/Bedrock workspace and its human-only review gate. Never proxy its local review endpoint through the public site. No shared credential, user table, learner dataset or write path between teacher-agent and commercial platform. A future adapter requires independent approval, privacy review and contract tests.
- Use separate development/staging and production identities, storage, database and credentials; synthetic fixtures only during development. Inspect any existing Supabase schema read-only before proposing changes. Obtain explicit owner approval for migrations, external resources, payment activation and production releases; never run destructive SQL.

## 2. Context and deployment

```mermaid
flowchart TD
  Visitors["Learners / jobseekers"] --> Public["Public website and catalogue"]
  Employers["Employers / advertisers"] --> Portal["Authenticated organisation portal"]
  Staff["Platform staff"] --> Admin["Restricted administration"]
  Public --> API["Commercial application API"]
  Portal --> API
  Admin --> API
  API --> Learning["Academy / Store / Media"]
  API --> Careers["Careers and moderation"]
  API --> Ads["Direct campaigns and reporting"]
  API --> Commerce["Orders / entitlements / subscriptions"]
  Learning --> DB[("PostgreSQL")]
  Careers --> DB
  Ads --> DB
  Commerce --> DB
  Commerce --> Storage["Private product artefacts"]
  Commerce --> Payments["Merchant payment provider"]
  Payments --> Webhook["Verified webhook receiver"]
  Webhook --> Commerce
  API --> Events["First-party event intake"]
  Events --> DB
  DB --> Worker["Bounded background jobs and analytics"]
  Worker --> Admin
  Media["Windows content-production workspace"] --> QA["Human-reviewed publication artefacts"]
  QA --> Learning
  Learning --> YouTube["YouTube / approved ad partners"]
  Teacher["Existing synthetic teacher-agent boundary"]
  Teacher -. "Separate roadmap; no runtime integration" .- API
```

The dashed line denotes a planning relationship only, not a network connection. Third-party analytics/ads are disabled until consent, suitability, configuration and provider review are complete.

| Surface | Proposed routes | Boundary |
| --- | --- | --- |
| Public learning and jobs | `/learn`, `/products`, `/careers`, `/jobs/:slug` | Only published, reviewed material |
| Account | `/account`, `/library`, `/orders` | Own records and entitlements only |
| Employer console | `/employer/jobs`, `/employer/campaigns` | Verified organisation membership and scoped roles |
| Admin | `/admin/moderation`, `/admin/reconciliation`, `/admin/reports` | Staff permission checks, MFA and audited sensitive operations |
| Integrations | `/api/webhooks/payments/:provider`, `/api/events` | Verified signatures, replay protection and rate limits |

## 3. Modules and contracts

| Module | Owns | Explicit interface / rule |
| --- | --- | --- |
| Identity and organisations | Profiles, verified employers, organisation role memberships | Enforce permissions server-side on every request; never trust client role flags |
| Catalogue and content | Products, course versions, lessons, assets, publication reviews | Draft/approved/published/withdrawn; only published versions public |
| Commerce | Orders, payment attempts, refunds, reconciliations, entitlements, subscriptions | Money and entitlement state derived from verified payment events, not the browser |
| Careers | Jobs, employer verification, reports, moderation, optional applications later | Publish only approved, unexpired listings; initial applications link to verified external destination |
| Advertising | Advertisers, creative approval, campaigns, placements, impression/click events | Separate direct-ad accounting from Google/YouTube reports; no attribution to unverified events |
| Content production | Source manifest, workbook/test outputs, recording/subtitle artefacts, QA | No automatic publication of generated material; human review and versioning |
| AI (later) | Prompt versions, model runs, evaluations, feedback | Bounded task, latency and cost; clear uncertainty; no consequential automated decision |
| Analytics | Consented or otherwise appropriately governed events, reconciled metrics | No personal data in advertising/analytics payloads; only necessary aggregated reporting |

Proposed core entities:

| Domain | Entities and key constraints |
| --- | --- |
| Accounts | `profiles`, `organisations`, `org_memberships`, `verification_cases`; unique membership per organisation/user |
| Content | `products`, `product_versions`, `lessons`, `assets`, `publication_reviews`; immutable published version reference |
| Commerce | `orders`, `order_items`, `payment_attempts`, `payment_events`, `entitlements`, `refunds`, `subscriptions`; unique provider event ID and unique order-item entitlement; integer minor units plus ISO currency; immutable purchase-price snapshot |
| Careers | `jobs`, `job_reviews`, `job_reports`; organisation-scoped; explicit expiry and approval; optional `applications` deferred until consent and access review |
| Ads | `advertisers`, `campaigns`, `creatives`, `placements`, `ad_events`, `campaign_ledger`; server-enforced dates/budgets and unique event keys |
| Operations | `audit_events`, `outbox_jobs`, `analytics_events`; append-only audit records under restricted permissions and bounded retention |

This is a logical model, not SQL or an authorised migration. All tables containing user or organisation data need default-deny access and cross-account/tenant tests. Service-role keys remain server-side and outside Git.

## 4. Payment and delivery sequence

```mermaid
sequenceDiagram
  participant L as Learner
  participant A as Commercial API
  participant P as Payment provider
  participant D as Database
  participant S as Private storage
  L->>A: Request checkout
  A->>D: Create pending order with server-calculated price
  A->>P: Create payment with order reference
  P-->>L: Authorise payment
  P->>A: Signed event / status notification
  A->>P: Verify status when required
  A->>D: Atomic deduplication, amount/currency validation and entitlement
  L->>A: Request download
  A->>D: Check current entitlement and identity
  A->>S: Generate short-lived scoped URL
  S-->>L: Deliver authorised asset
```

Reject invalid signatures, mismatched currency/amount, unknown orders and duplicate or out-of-order state regressions; quarantine uncertain events and reconcile with provider statements. Redirect success pages are not proof of settlement. A refund or chargeback follows an audited policy and updates future access without pretending that previously downloaded files can be recalled. Payment methods, merchant onboarding, costs, settlement and refunds must be confirmed before accepting money. Do not store card details or mobile-money PINs.

## 5. Recruitment and direct advertising flows

- Careers: employer verification → job draft → moderation → approved publication → expiry/withdrawal → reporting. Jobseekers browse free and may follow an approved external application URL. Do not scrape or republish restricted listings or infer employer authorisation. First pilot uses employer-supplied listings; no candidate-CV upload, talent database or automated scoring.
- Direct ads: verified advertiser → creative and URL review → campaign agreement/payment → start/end and placement checks → signed/deduplicated view/click events → valid-event aggregation → advertiser report. Use clearly labelled sponsorships, contextual placement, frequency limits and a kill switch. Distinguish delivered events, filtered events and billable events. Never invent traffic, auto-click, refresh for revenue, incentivise clicks or mix Google inventory with a direct campaign counter.
- Initial pricing can use fixed-duration job and sponsorship packages to avoid premature CPC/CPM billing complexity. Enforce approved package and currency, publication dates and refund handling. Add budget-ledger settlement only after independent reconciliation tests.
- AI-supported CV feedback or job suggestions are optional future tools for adults, based on user-authorised data. Explain limitations, evaluate bias and provide human review and correction. No automatic candidate rejection, sensitive-trait inference, ranking by protected traits, or sale of profiles.

## 6. Publication and media production

Retain the established MwalimuLens narration standard: natural male British English (Kokoro `bm_george` when available and approved), normal speed, no background music; no silent voice substitution. Produce authentic screen recordings of actual software, synchronised captions and accurate worked examples. Capture source versions, checked expected answers, content licences, recording verification and human review. Use original or appropriately licensed datasets and visuals; avoid employer-restricted or personally identifiable data. Do not publish raw desktop recordings until privacy inspection passes.

A single validated lesson may yield a full tutorial, article, exercise pack and selected clips, each with genuine educational value. Do not mass-publish minimally varied content.

## 7. Proposed production acceptance and scalability

Target mobile usability, accessibility review, low-data pages, deterministic checkout and sensible recovery. Proposed performance starting points: p75 LCP at most 2.5 s on measured representative pages, p95 cached public response at most 500 ms on a defined staging load profile, and no known critical/high unresolved security finding before production. Publish measurement setup, results and exceptions; not present targets as achieved.

Use queues/outbox for retries, expiry, notifications, reconciliation and aggregate reporting. Rate-limit by appropriate identity/boundary with short retention of necessary abuse signals. Monitor error rate, checkout success, webhook lag, storage, compute spend and moderation backlog. Test database and object restore, document recovery objectives (initial proposed RPO 24 h / RTO 8 h; reassess before storing payment or application data), rotate credentials, and rehearse rollback without deleting business records. Only add caching, replicas, worker separation or infrastructure after measured need and approved costs.

## 8. Code and release boundary

A future commercial repository or isolated workspace could contain `apps/web`, `packages/domain`, `packages/contracts`, `workers/content`, `tests` and `docs`. Decide repository, licence and configuration at P0. This proposal creates no directory containing executable application code, no schema, no deployment and no external account. The current repo's existing `src/mwalimulens/`, historical evidence and branch conventions remain unchanged.
