# Strata Management Portal Planning

Planning documents for a web portal serving a 12-building strata corporation on Salt Spring Island, British Columbia, Canada. The portal would provide owners (ages 60-80) with access to strata information, documents, maintenance tracking, meeting schedules, and minutes, while giving the council a backend for administration and BC Strata Property Act compliance.

These documents were produced by a multi-agent research team consisting of domain experts, UI/UX specialists, a database architect, a project manager, a technology consultant, and a devil's advocate reviewer.

## Documents (Suggested Reading Order)

### Phase 1: Domain Research

| # | Document | Focus |
|---|----------|-------|
| 01 | [Strata Compliance](01-research-strata-compliance.md) | BC Strata Property Act, Salt Spring Island regulations, PIPA privacy, depreciation report deadlines |
| 02 | [Document Management](02-research-document-management.md) | Document types, taxonomy, retention policies, accessibility-first search and retrieval |
| 03 | [Maintenance & Facilities](03-research-maintenance-facilities.md) | Work order workflows, contractor management, CRF tracking, island-specific logistics |
| 04 | [Meeting Governance](04-research-meetings-governance.md) | AGM/SGM rules, voting thresholds, proxy handling, quorum tracking under BC law |

### Phase 1: UI/UX & Architecture Research

| # | Document | Focus |
|---|----------|-------|
| 05 | [UI: Accessibility-First](05-research-ui-accessibility.md) | WCAG AAA, 48px touch targets, 7:1 contrast, wireframes for elderly users |
| 06 | [UI: Modern PWA](06-research-ui-modern-pwa.md) | SvelteKit approach, email digests, magic links, progressive enhancement |
| 07 | [UI: Simple Traditional](07-research-ui-simple-traditional.md) | Django + HTMX, ~$75/yr hosting, document-like feel, email-first design |
| 08 | [Database Architecture](08-research-database-architecture.md) | 42-table schema, PostgreSQL, RBAC with 7 roles, audit trails, backup strategy |

### Phase 2: Synthesis

| # | Document | Focus |
|---|----------|-------|
| 09 | [Project Plan](09-PROJECT-PLAN.md) | Final synthesis: Django + HTMX + PostgreSQL, 3 development phases over 35 weeks |

### Phase 3: Review

| # | Document | Focus |
|---|----------|-------|
| 10 | [Consultant Assessment](10-CONSULTANT-ASSESSMENT.md) | Independent review: NO-GO on custom build as scoped, build-vs-buy analysis, SaaS alternatives |
| 11 | [Devil's Advocate](11-DEVILS-ADVOCATE.md) | Challenges both the plan and the consultant, recommends owner survey + incremental approach |

## Key Takeaway

All three review perspectives converge on one point: **survey the 12 owners first** before committing to any approach. Start with the smallest possible investment that provides evidence for the next decision.
