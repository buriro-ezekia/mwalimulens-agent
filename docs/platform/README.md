# MwalimuLens commercial platform — planning baseline

- **Date:** 21 December 2026
- **Status:** proposed architecture and implementation plan; not a deployed service
- **Planning baseline:** `product-development` at `06f7e9046e88a6372b9ae7de5b460ddc296b4ef7`

## Vision and scope

Build a sustainable education and careers business originating in Tanzania, serving adults and professional learners initially and expanding internationally only after demand, operational capacity and compliance are verified. Own original educational content, distribution, customer relationships and the software supporting those services. Google advertising is optional supplementary revenue, not the business's sole dependency.

| Product division | Purpose | Initial route to market |
| --- | --- | --- |
| MwalimuLens Academy | Statistics, Excel, programming, data science and career preparation | Free tutorials and paid learning packages |
| MwalimuLens Store | Digital workbooks, datasets, notes and courses | One paid product and secure delivery |
| MwalimuLens Careers | Verified jobs, consultancies, internships, fellowships and research opportunities | Free job discovery; manually moderated employer listings |
| MwalimuLens Media | Authentic video tutorials and articles | YouTube and discoverable lesson pages |
| MwalimuLens Ads | Direct sponsorships, employer branding and managed ad placements | Manually agreed campaigns; self-service only after demand |
| MwalimuLens AI | Educational assistance and practice tools | Bounded, evaluated experiments; no automatic hiring or teacher decisions |
| Institutional services | Training and eventual content/software licensing | Direct conversations and paid pilots |

Other candidate revenue channels are premium subscriptions, affiliate referrals, YouTube advertising and website AdSense. Pricing, traffic, approval and customer acquisition assumptions are not established facts. Validate willingness to pay before expanding engineering scope.

## Start here

- [Implementation roadmap](roadmap.md) — phased work, dependencies, milestones, measurable exit criteria and work-package identifiers.
- [Technical architecture](architecture.md) — deployment topology, modules, data contracts, trust boundaries and legacy integration.
- [Business and measurement plan](business-model.md) — products, revenue hypotheses, validation, unit economics and KPIs.
- [Security, governance and acceptance](governance.md) — release gates, abuse controls, recruitment privacy and evidence requirements.

## Current code is not the proposed platform

The existing [teacher-decision architecture](../../ARCHITECTURE.md), [development roadmap](../product-roadmap.md), [source-release record](../release-status.md) and [private hosting guide](../application-hosting.md) remain authoritative for the existing teacher prototype. It is a separate synthetic-only workspace, with a simulated reviewer and explicit human approval. Its release does not establish real-school readiness or authorise public hosting, paid APIs or real-learner processing.

Use an isolated commercial application and data boundary. The repository layout and eventual separate app repository/licence must be decided before creating production code; no relocation or relicensing of existing code is proposed here. This repository is public; these documents contain planning material only, not credentials, contracts, real customer data or confidential commercial terms.

## Initial decision

Start with a reusable content-production pipeline, a free catalogue and one validated Excel product. Add a verified employer-listing pilot when demand is demonstrated. Build payment automation, subscriptions, self-service advertising and AI matching sequentially rather than all at once. All work is proposed until an accepted implementation PR and evidence establish otherwise.

Changes to the existing app, source release to `main`, website publication, external provisioning, production migrations and real-learner use are separate decisions governed by the existing engineering guide.
