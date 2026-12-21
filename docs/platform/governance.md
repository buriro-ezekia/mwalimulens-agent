# Security, responsible operation and release acceptance

**Status:** proposed requirements; this document is not a security assessment, legal clearance or test report.

## Data and access

| Data class | Examples | Handling |
| --- | --- | --- |
| Public approved content | Published tutorials, approved job details, ad creative | Human moderation and publishing rights |
| Restricted commercial | Account contact, orders/invoices, employer verification | Minimum collection, scoped authorisation, encryption, access logs |
| Highly sensitive / deferred | CVs, candidate screening records, school/learner records | Not required for initial release; separate review, data purpose, consent/other appropriate basis, access and retention decisions |
| Secrets | Signing keys, merchant and service keys, model credentials | Managed secret store, least privilege, rotation, never repository or logs |
| Synthetic | Fake demo customers, tests, fictional listings | Clearly labelled and isolated from production |

Keep the existing teacher agent synthetic-only. No school/minor records in the commercial platform, no learner advertising profiles, and no applicant data in public GitHub or model prompts by default. Initial platform targets adult professional education. If future audience includes minors, establish age-appropriate design, restrictions on profiling and ads, school governance and qualified legal review first.

Authentication: secure sessions, verified organisation roles, MFA for sensitive admin tasks, server-side resource-level authorisation and default-deny database row policies. Test cross-user and cross-tenant access via UI and direct API calls. Sanitize inputs and rendering, restrict uploads by size/type and scan them, verify outbound URLs, prevent open redirects, use secure cookies/CSRF controls as applicable, enforce TLS, and rate-limit public APIs and authentication. Tenant isolation must hold through reporting/export and storage links.

Retention: define category-specific duration, purpose, access, deletion/rectification workflows, legal/financial record requirements and backup expiry before launch. Do not promise deletion of records that must be retained; restrict them and record the reason. Maintain incident contacts and breach-response plan. Consult applicable Tanzanian and destination-market requirements with qualified support before real-data collection, marketing or sales; no assertion of compliance is made here.

## Recruitment trust

Verification and human moderation before publishing: confirm organisation control and legitimacy, listing ownership/permission, employer identity, accurate job description and dates, safe destination and transparent application process. Prohibit scams, application fees charged by purported employers through the platform, impersonation and discriminatory or harmful content; record review reason and evidence in restricted storage. Allow report/withdrawal and timely escalation. Job expiry must remove listing from active search. Do not promise employment or use referral clicks as hiring counts.

Candidate applications initially occur on verified external employer pages; disclose that transition. Do not offer CV/profile sale, sensitive inference, automated applicant ranking or auto-rejection. Any future CV upload or AI suggestions require separate privacy and fairness review, human oversight, user choice, deletion/retention controls and negative-path evaluation. Keep educational purchases separate from hiring eligibility; never imply that buying a course guarantees a job.

## Advertising trust

Publish only approved creatives with advertiser verification, destination URL and run period; visibly label sponsorship/affiliate content; block misleading, unsafe or discriminatory targeting/claims. Contextual placement by page/topic is preferred; no targeting using learner/candidate sensitive data. Do not place advertising that confuses navigation, downloads or application buttons. Require incident takedown, pause, expiry, caps, integrity checks and invalid-event quarantine. Direct ads and Google ads have separate identifiers, counters and reporting. Never simulate live ad clicks during tests; use test fixtures or provider test mode and label results.

## Acceptance matrix (proposed release gates)

| ID | Gate / test | Required evidence |
| --- | --- | --- |
| G01 | Documentation and scope | Reviewed PR, relative links, implementation vs proposal clearly labelled, no historical evidence modified |
| G02 | Content quality | Source licences and frozen answers, independent formula/statistical checks, authentic captures, synced narration/subtitles, every selected lesson reviewed; no silent voice substitution |
| G03 | Account isolation | Unauthorised and cross-tenant API/RLS/storage access denied, admin role and session/revocation negative tests |
| G04 | Commerce integrity | Provider sandbox success/failure/pending paths, duplicate/forged/out-of-order/mismatched events, one entitlement per verified order item, reconciliation, refund handling, unauthorised download denial |
| G05 | Recruitment safety | Verified employer & approved post required, report/scam workflows, malicious destination denial, expiry/withdrawal, cross-employer access denial |
| G06 | Ad accounting | Approved creative, schedule, pause, cap, event deduplication, invalid traffic quarantine and valid-only report/ledger reconciliation |
| G07 | Accessibility and device | Representative desktop and low-bandwidth mobile checks, keyboard/focus, contrast, zoom, captions, no clipping or privacy leaks |
| G08 | Reliability and cost | Load profile/results, monitoring, error recovery, restore/rollback drill, approved resource costs and budget alerts |
| G09 | Privacy and operations | Data inventory, retention, access/revocation, support/refund and moderation process, legal/policy checks; production approval |
| G10 | AI readiness (if enabled) | Held-out correctness, abstention, prompt-injection/privacy and fairness tests, cost/latency caps, manual review, disable switch; no automated hiring decisions |
| G11 | Legacy isolation | No modification to original evidence, branch release or teacher runtime; no commercial access to simulated review endpoints; legacy approval gates preserved |
| G12 | Business validation | Real, permission-based feedback and reconciled pilot results; distinguish leads, commitments and sales; report failures and stop/go decision |

Scope gates to feature being released (e.g. do not require ad tests to launch a free catalogue with ads disabled). Record exact target commit, environment, command, date, expected/observed results, failures, residual risk, reviewer and evidence location. Required tests are proposed; this planning PR does not execute them. Never present passing tests from a historical teacher-agent commit as new platform evidence.

## Change control

Start on a feature/docs branch based on `product-development`; review in PR before integration. Preserve `main`, the original submission snapshot, `gh-pages`, historical evidence and existing human-only teacher decision pathway. Do not merge a source release to `main` without explicit owner authorisation. Never expose the existing loopback app through public hosting. Separate approvals required for creating infrastructure, altering an existing database, activating payments, publishing jobs/ads or deploying a public production service. No new live model campaign without explicit request and bounded test plan.

Before a production feature, use environment-specific configuration, least privilege credentials, reviewed reversible migrations, synthetic staging acceptance, independent code review, CI and monitored cutover. Restore/rollback should preserve payment/audit history; avoid destructive SQL. Track security findings and owner-approved residual risks without publishing exploitable details or personal data. A documentation-only PR is verified by its exact diff and link checks, not by inventing new software tests.
