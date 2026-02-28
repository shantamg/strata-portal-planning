# Independent Technology Consulting Assessment

## Salt Spring Island Strata Management Portal

**Prepared by:** Senior Technology Consultant
**Date:** February 27, 2026
**Classification:** Confidential -- For Strata Council Review Only
**Engagement:** Independent Risk and Benefit Assessment of Proposed Custom Portal Development

---

## Disclaimer

This assessment is an independent review of the project plan dated February 27, 2026, and its eight supporting research documents. The purpose is to provide the strata council with an honest, unvarnished evaluation of the proposed approach, identify risks the plan may understate, and present alternative paths. This assessment is intended to protect the strata corporation from avoidable financial and operational risk.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Strategic Assessment: Is Custom the Right Approach?](#2-strategic-assessment-is-custom-the-right-approach)
3. [Build vs. Buy Analysis](#3-build-vs-buy-analysis)
4. [Technical Risk Assessment](#4-technical-risk-assessment)
5. [Security Risk Assessment](#5-security-risk-assessment)
6. [Operational Risk Assessment](#6-operational-risk-assessment)
7. [Cost-Benefit Analysis](#7-cost-benefit-analysis)
8. [User Adoption Risk](#8-user-adoption-risk)
9. [Recommendations](#9-recommendations)
10. [Alternative Approaches](#10-alternative-approaches)
11. [Go/No-Go Recommendation](#11-gono-go-recommendation)

---

## 1. Executive Summary

The strata corporation proposes building a custom web portal using Django, PostgreSQL, and HTMX to replace paper records, email chains, and filing cabinets for a 12-building bare land strata on Salt Spring Island. The plan is well-researched, thoughtfully architected, and grounded in legitimate needs. The research documents are among the most thorough I have seen for a project of this scale.

**However, my assessment is that the project as currently scoped carries significant risk and is likely the wrong approach for this strata corporation.** The core issues are:

1. **The scope is vastly disproportionate to the organization.** The plan describes 35 weeks of full-time development across 3 phases for an organization of 12 units. This is enterprise-grade scope for a volunteer-run micro-organization.

2. **Existing SaaS solutions cover 70-80% of the requirements** at a fraction of the cost, with zero development risk and zero maintenance burden.

3. **The bus factor is critical.** A custom application requires ongoing technical stewardship. A 12-unit strata with elderly owners has no credible plan for this over a 10-year horizon.

4. **The estimated development cost ($70,000-$140,000+ CAD) dwarfs decades of SaaS subscription fees.** Even the most expensive SaaS option would take 15-30+ years to equal the custom development cost.

5. **User adoption risk is high.** Research shows that even with excellent design, technology adoption among 60-80 year olds faces significant barriers. The portal may be built and barely used.

The plan is a solution looking for a problem at a scale that does not justify it. The strata's actual needs -- document storage, meeting notices, maintenance tracking, and owner communication -- are well-served by existing tools.

---

## 2. Strategic Assessment: Is Custom the Right Approach?

### 2.1 What the Plan Gets Right

The project plan and its research are genuinely impressive:

- **Legal compliance research is thorough.** The SPA, PIPA, and CRT requirements are well-understood and correctly mapped to features.
- **The user-centric design philosophy is sound.** Prioritizing accessibility, large fonts, simple navigation, and email-first communication for elderly users is exactly the right instinct.
- **The technology choices are sensible.** Django with HTMX and server-rendered HTML is a mature, low-complexity stack. The rejection of React/SvelteKit SPA approaches was the correct call.
- **The phased approach is prudent.** Starting with an MVP and iterating based on user feedback is best practice.

### 2.2 What the Plan Gets Wrong

**The fundamental strategic error is treating a 12-unit strata as if it were a software company building a product.** Specifically:

1. **Scale mismatch.** The plan describes a system with 30+ database tables, role-based access control with 5 roles, automated compliance tracking, financial projections with what-if scenarios, CRF funding model tracking with 30-year projections, Form B/F auto-generation, real-time quorum tracking, resolution lifecycle management, contractor insurance expiry alerts, preventive maintenance scheduling with seasonal templates, asset registers, and depreciation report integration. This is a comprehensive strata management platform. For 12 units.

2. **The problem is not technology.** The strata's actual problems are likely: "Where did we put those meeting minutes?" and "How do we tell everyone about the AGM?" and "Can we track who paid their strata fees?" These are solved problems. Every existing strata management platform addresses them.

3. **Custom development is a liability, not an asset.** Once built, the strata corporation is responsible for maintaining, securing, patching, hosting, and upgrading this software forever. This is a permanent ongoing obligation that volunteer council members did not sign up for.

4. **The "accessibility gap" argument does not justify custom development.** The plan argues that no existing platform offers accessibility-first design for elderly users. This is partially true but overstated. While commercial platforms are not specifically designed for 80-year-olds, they are functional, tested, and refined products that millions of users of all ages navigate successfully. A custom portal designed by a developer (no matter how well-intentioned) is not inherently more accessible than a commercial product with years of user testing and iteration.

### 2.3 Existing SaaS Solutions Available in BC

The plan's research document on existing solutions is incomplete and somewhat dismissive. Here is a more thorough landscape:

| Solution | Target Market | BC Compliance | Price for 12 Units | Key Strengths |
|----------|--------------|---------------|---------------------|---------------|
| **StrataPress** | BC stratas (self-managed focus) | Full (Form B/F, SPA) | $120-180/year | BC-specific, Form B/F automation, document sales revenue offsets cost |
| **PowerStrata** | BC stratas | Full | ~$420/year ($35/month) | Document management, communication, meetings, endorsed by CHOA executives |
| **StrataCommons Organizer** | BC self-managed stratas | Full (SPA, PIPA) | Contact for pricing (free trial) | Purpose-built for self-managed BC stratas, Canadian-owned and hosted |
| **eStrataHub** | BC self-managed stratas | Partial | Free (document ordering) | Zero cost for basic document management |
| **StrataRAM** | BC stratas (AI-powered) | Full | Contact for pricing | AI document search, maintenance tracking, fee collection |
| **Condo Control** | Canadian condos/stratas | Partial (not BC-specific) | ~$1,200-2,400/year (estimated) | Comprehensive features, Canadian company |
| **BuildingLink** | Multi-unit residential | Limited | ~$432-1,440/year ($3/unit x 12) | Industry leader, strong document management |
| **Shiftsuite** | Condos/stratas (Canada) | Moderate | $5,100/year ($425/month) | Full-featured, but overpriced for 12 units |

**Key finding: StrataPress ($120-180/year) and PowerStrata ($420/year) together provide 70-80% of the portal's planned functionality at a combined cost of $540-600/year.** This is less than a single week of developer time.

### 2.4 What SaaS Solutions Do Not Cover

Honestly, the gaps in existing solutions are:

- **WCAG AAA accessibility with 18px+ fonts and senior-specific design** -- No existing platform is optimized for 80-year-olds
- **Automated vote threshold calculation with one-week hold enforcement** -- Most platforms handle votes manually
- **30-year CRF funding model tracking with what-if scenarios** -- This is a spreadsheet exercise, not a portal feature
- **Preventive maintenance scheduling with seasonal Salt Spring Island templates** -- Specialty feature with minimal real-world usage
- **Reply-by-email for voting and RSVP** -- Clever but not available in commercial tools

The question is: **Are these gaps worth $70,000-$140,000+ in development cost and permanent maintenance liability?**

The answer, for a 12-unit strata, is no.

---

## 3. Build vs. Buy Analysis

### 3.1 True Cost of Building Custom

The project plan estimates 35 weeks of developer time across 3 phases. Let us apply market rates.

**Developer cost estimates (Canadian market, 2025-2026):**

| Developer Level | Hourly Rate (CAD) | Weekly Rate (40h) | 35-Week Total |
|----------------|-------------------|--------------------|---------------|
| Junior developer | $70-90/hr | $2,800-3,600 | $98,000-126,000 |
| Mid-level developer | $100-130/hr | $4,000-5,200 | $140,000-182,000 |
| Senior developer | $140-200+/hr | $5,600-8,000+ | $196,000-280,000+ |

**Realistic scenario:** A competent mid-level Django developer billing $110/hr CAD, which is the midpoint for Canadian freelancers. At 35 weeks full-time: **$154,000 CAD.**

**But 35 weeks is optimistic.** Software projects routinely take 1.5-2x their initial estimates due to:
- Requirements clarification and rework
- Edge cases not captured in planning
- Testing and bug fixing taking longer than expected
- BC legal compliance nuances requiring iteration
- Accessibility auditing and remediation
- Data migration complications from existing paper records

**More realistic estimate: 45-55 weeks, or $198,000-242,000 CAD.**

**Ongoing annual costs for custom portal:**

| Item | Annual Cost (CAD) |
|------|-------------------|
| Hosting (VPS + backups) | $215 |
| Domain and SSL | $15 |
| Maintenance developer (estimated 20-40 hours/year) | $2,200-4,400 |
| Security patches and Django upgrades | Included in above |
| Emergency support (estimated 5-10 hours/year) | $550-1,100 |
| **Annual Total** | **$2,980-5,730** |

**10-year total cost of ownership (custom):**

| Component | Cost (CAD) |
|-----------|-----------|
| Development (realistic) | $154,000-242,000 |
| 10 years of maintenance | $29,800-57,300 |
| **10-Year Total** | **$183,800-299,300** |

### 3.2 True Cost of SaaS

**Option A: StrataPress alone ($15/unit/year on 1-year term)**

| Period | Annual Cost (CAD) | Cumulative |
|--------|-------------------|------------|
| Year 1 | $180 | $180 |
| Year 5 | $180 | $900 |
| Year 10 | $180 | $1,800 |
| Year 20 | $180 | $3,600 |
| Year 50 | $180 | $9,000 |

**Option B: StrataPress + PowerStrata (combined)**

| Period | Annual Cost (CAD) | Cumulative |
|--------|-------------------|------------|
| Year 1 | $600 | $600 |
| Year 5 | $600 | $3,000 |
| Year 10 | $600 | $6,000 |
| Year 20 | $600 | $12,000 |

**Option C: Condo Control (estimated mid-tier)**

| Period | Annual Cost (CAD) | Cumulative |
|--------|-------------------|------------|
| Year 1 | $2,400 | $2,400 |
| Year 5 | $2,400 | $12,000 |
| Year 10 | $2,400 | $24,000 |

### 3.3 Break-Even Analysis

**At what point does custom development become cheaper than SaaS?**

Using the lowest custom estimate ($183,800 over 10 years) vs. the most expensive SaaS option (Condo Control at $2,400/year):

- Break-even: **77 years.** The strata portal would need to run for 77 years to justify the custom development cost over Condo Control.
- Against StrataPress + PowerStrata ($600/year): Break-even at **306 years.**
- Against StrataPress alone ($180/year): Break-even at **1,021 years.**

**The numbers are inescapable.** Custom development cannot be justified on cost grounds for a 12-unit strata.

---

## 4. Technical Risk Assessment

### 4.1 Architecture Risks

**The architecture is sound but over-engineered for the use case.**

| Risk | Severity | Assessment |
|------|----------|------------|
| **Database complexity** | Medium | 30+ tables with temporal tracking, soft deletes, and polymorphic document references is enterprise-grade data modeling for 12 users. A simpler schema (10-15 tables) would suffice and be more maintainable. |
| **PostgreSQL vs. SQLite disagreement** | Low | The research documents contradict each other (database research recommends PostgreSQL; traditional UI research recommends SQLite). The plan chose PostgreSQL. For 12 users, either works. PostgreSQL is slightly over-spec but not harmful. |
| **PDF generation with WeasyPrint** | Medium | WeasyPrint has complex system dependencies (cairo, pango, libffi). These create deployment headaches on VPS environments. PDF generation is a common source of bugs and maintenance burden. |
| **Full-text PDF search** | Medium | Indexing PDF content for full-text search requires OCR, PDF parsing, and search indexing. This is a non-trivial feature that the plan allocates only 1 week for. Realistic: 2-3 weeks with edge cases. |
| **Email parsing for reply-by-email** | High | Parsing inbound emails for votes and RSVPs is a complex, fragile feature. Email formats vary wildly. Spam filtering, encoding issues, and multi-part messages make this unreliable. This feature should be cut or significantly simplified. |
| **Magic link authentication** | Low-Medium | Magic links are a good choice for this demographic, but they depend on email deliverability. If an owner's email provider delays or spam-filters the login email, they are locked out. Need a fallback. |

### 4.2 Technology Longevity

The plan correctly identifies Django LTS as a long-lived, stable choice. Django has been in development since 2005 and has a proven track record. The choice of HTMX for progressive enhancement is also sound.

**However:** The plan claims a "$0 maintenance month" goal. This is misleading. While Django LTS receives security patches, the application itself accumulates maintenance needs:

- Python version upgrades (every ~2 years)
- Django LTS version transitions (every ~2 years)
- Operating system updates on the VPS
- SSL certificate renewal (automated but can break)
- Database vacuum and index maintenance
- Responding to failed backups
- Addressing performance degradation over time
- Fixing bugs reported by users

Someone technical must be available, even if infrequently. For a volunteer-run strata, this is a significant assumption.

### 4.3 Contradictions Between Research Documents

The research documents have several unresolved contradictions that suggest insufficient synthesis:

1. **SvelteKit vs. Django+HTMX**: The PWA research recommends SvelteKit with shadcn-svelte, Tailwind CSS, and a full SPA architecture. The traditional web research recommends Django with server-rendered HTML and no JavaScript framework. The plan chose the traditional approach (correctly), but the PWA research was essentially wasted effort and its recommendations ignored. This raises questions about the research process.

2. **PostgreSQL vs. SQLite**: As noted, the database research recommends PostgreSQL with row-level security and full-text search, while the traditional UI research recommends SQLite with Litestream backups. The plan chose PostgreSQL. Both are defensible but the disagreement was not explicitly resolved.

3. **Scope vs. simplicity**: The plan repeatedly emphasizes simplicity and minimal complexity, yet specifies 35 weeks of features including CRF funding models, asset registers, depreciation report integration, and automated compliance alerts. These are not simple features.

---

## 5. Security Risk Assessment

### 5.1 Strengths

The plan's security posture is actually quite good for a small application:

- **Magic link authentication** eliminates password-related vulnerabilities (the #1 attack vector for consumer applications)
- **Django's built-in security** handles CSRF, XSS, SQL injection, and clickjacking protection by default
- **HTTPS enforcement** is standard
- **Role-based access control** limits data exposure
- **Canadian data residency** satisfies PIPA requirements
- **No public API** means no API-based attack surface
- **Minimal JavaScript** means minimal client-side attack surface

### 5.2 Concerns

| Concern | Severity | Details |
|---------|----------|---------|
| **Magic link email interception** | Medium | If an owner's email is compromised, the attacker can log in. This is true for any email-based auth, but the plan relies exclusively on email. No MFA option is documented. |
| **Single-server architecture** | Medium | Database, application, and documents on one VPS. A server compromise exposes everything. No defense-in-depth at the infrastructure level. Acceptable for this scale but worth noting. |
| **Personal information exposure** | Medium | The portal stores owner names, addresses, phone numbers, email, unit ownership history, and financial information (strata fee payments, arrears). Under PIPA, a breach requires notification to the OIPC. |
| **No penetration testing budget** | Medium | The plan does not mention penetration testing. Before launch, a security audit ($2,000-5,000 CAD) should be conducted. |
| **VPS patch management** | Low-Medium | The VPS operating system requires security patches. The plan mentions automated updates but does not address who monitors for failed updates or kernel vulnerabilities. |
| **Backup encryption** | Low | The plan mentions off-site backups to Backblaze B2 but does not specify whether backups are encrypted at rest. Database dumps containing personal information must be encrypted. |

### 5.3 Comparison to SaaS Security

Commercial SaaS platforms like StrataPress, PowerStrata, and Condo Control:

- Employ dedicated security teams
- Undergo regular security audits and penetration testing
- Maintain compliance certifications
- Handle patching, upgrades, and infrastructure security
- Have incident response procedures
- Carry insurance for data breaches

A custom portal maintained by a volunteer offers none of these. The strata council assumes personal liability for security outcomes.

---

## 6. Operational Risk Assessment

### 6.1 The Bus Factor Problem

**This is the single biggest risk in the entire project.**

The "bus factor" measures how many people must be unavailable before a project is in jeopardy. For this portal, the bus factor is **1** -- the developer who built it.

The plan acknowledges this risk (Risk #3 in the risk register) and mitigates with "Django is mainstream, code is documented, deployment is documented." This mitigation is insufficient for the following reasons:

1. **Finding a Django developer willing to maintain a 12-unit strata portal is not easy.** The work is intermittent (a few hours per quarter), unglamorous, and pays poorly. It is not the kind of project that attracts competent developers.

2. **Knowledge transfer requires more than documentation.** Every custom codebase has implicit knowledge: why certain decisions were made, what edge cases exist, which features are fragile. Documentation captures maybe 30-40% of this knowledge.

3. **The council members are 60-80 years old.** They cannot maintain this software themselves. Over a 10-year horizon, council membership will change. The institutional memory of why the portal was built, how it works, and who to call when it breaks will fade.

4. **Salt Spring Island has a limited technical labor pool.** Finding a Django developer on Salt Spring Island is not realistic. Remote support is possible but adds friction and cost.

### 6.2 Council Turnover

Strata council members serve 1-year terms and are often re-elected, but turnover is inevitable. Each new council must:

- Learn how to use the admin interface
- Understand the portal's capabilities
- Know who to contact for technical issues
- Maintain the hosting account and domain registration
- Keep backup procedures running

For a SaaS product, onboarding a new council member means showing them a login page. For a custom portal, it means understanding a bespoke system with custom workflows.

### 6.3 Long-Term Viability (10-20 Year Horizon)

| Year | Risk Scenario | SaaS Impact | Custom Impact |
|------|---------------|-------------|---------------|
| Year 2 | Original developer unavailable | None | Must find new developer; handoff period |
| Year 5 | Django LTS version reaches end of life | None | Requires major version upgrade |
| Year 7 | Python version reaches EOL | None | Requires Python upgrade + testing |
| Year 10 | Hosting provider changes pricing or shuts down | None (vendor manages) | Must migrate to new VPS |
| Year 12 | All original council members have rotated off | None | No one knows how the system works |
| Year 15 | Portal looks dated; owners request modernization | Vendor handles | Requires significant redevelopment |

### 6.4 What Happens When Things Go Wrong

Scenario: It is 2031. The developer who built the portal moved to Ontario three years ago. The VPS hosting company sends a notice that the server's operating system is end-of-life and must be upgraded. The current council president is 78 years old and has no idea what this means. The portal is running Django 5.2 (which stopped receiving security updates in 2028). Python 3.12 is out of support.

**With SaaS:** The vendor handles all of this. The council notices nothing.

**With custom:** The council must find a developer, explain the system, pay for an upgrade, and hope nothing breaks. Estimated cost: $5,000-15,000 CAD for a major version upgrade with migration.

---

## 7. Cost-Benefit Analysis

### 7.1 Estimated Development Cost

| Scenario | Cost (CAD) |
|----------|-----------|
| **Optimistic** (35 weeks at $100/hr junior rate) | $140,000 |
| **Realistic** (45 weeks at $110/hr mid-level rate) | $198,000 |
| **Conservative** (55 weeks at $130/hr experienced rate) | $286,000 |

I will use the realistic estimate of **$198,000** for the analysis below.

### 7.2 Annual Operating Costs Comparison

| Cost Category | Custom Portal | SaaS (StrataPress + PowerStrata) |
|---------------|---------------|----------------------------------|
| Hosting | $215 | $0 (included) |
| Maintenance developer (20-40 hrs) | $2,200-4,400 | $0 (included) |
| Emergency support (5-10 hrs) | $550-1,100 | $0 (included) |
| Software subscription | $0 | $600 |
| **Annual Total** | **$2,965-5,715** | **$600** |

### 7.3 10-Year Total Cost of Ownership

| Scenario | Custom Portal | SaaS |
|----------|---------------|------|
| Development | $198,000 | $0 |
| 10 years operations | $29,650-57,150 | $6,000 |
| **10-Year Total** | **$227,650-255,150** | **$6,000** |

**The custom portal costs 38-42x more than SaaS over 10 years.**

### 7.4 Per-Owner Cost

| Metric | Custom Portal | SaaS |
|--------|---------------|------|
| Development cost per owner (12 units) | $16,500 | $0 |
| Annual cost per owner | $247-476 | $50 |
| 10-year cost per owner | $18,971-21,263 | $500 |

### 7.5 What the Strata Gets for the Money

**For $198,000 (custom portal), the strata gets:**
- A bespoke web application tailored to their exact needs
- Full control over features and design
- WCAG AAA accessibility optimized for elderly users
- BC-specific compliance automation
- An ongoing maintenance obligation

**For $6,000 over 10 years (SaaS), the strata gets:**
- Document management with owner portal
- Meeting notices and communication tools
- Form B/F generation (StrataPress)
- Maintenance tracking
- BC compliance features
- No maintenance burden
- Professional security and updates
- Zero technical liability

### 7.6 Value of Unique Custom Features

The plan identifies features not available in SaaS. Let us honestly assess their value:

| Feature | Estimated Dev Cost | Realistic Usage | Value Assessment |
|---------|-------------------|-----------------|------------------|
| WCAG AAA for 80-year-olds | $10,000-15,000 | Meaningful for ~4-5 owners | Valuable but solvable with training |
| Vote threshold auto-calculation | $8,000-12,000 | Used 2-3 times/year at meetings | A calculator or spreadsheet does this |
| 30-year CRF funding model tracker | $8,000-12,000 | Reviewed once/year | Excel spreadsheet does this better |
| One-week resolution hold tracking | $3,000-5,000 | Triggered maybe once/year | A calendar reminder does this |
| Reply-by-email voting | $8,000-12,000 | If it works reliably, useful | High technical risk, fragile |
| Seasonal maintenance templates | $5,000-8,000 | Council reviews quarterly | A shared Google Doc does this |
| Asset register with depreciation link | $8,000-12,000 | Updated annually | Spreadsheet is more flexible |

Total estimated cost of "unique" features: **$50,000-76,000 CAD** for capabilities that are either rarerly used, achievable with simpler tools, or of marginal value to end users.

---

## 8. User Adoption Risk

### 8.1 Technology Adoption Among 60-80 Year Olds

Recent research from AARP (2025-2026) shows:

- **71% of adults 50+ bought technology in 2025**, up from 67% in 2024
- **But the biggest barriers are:** privacy concerns (33%), ease of use (20%), setup/support (19%), cost (16%)
- **Adults 80+** have the lowest adoption rates and highest digital isolation
- **Income and education levels** significantly affect adoption

For Salt Spring Island (a semi-rural island community with a mix of retirees and artists), realistic adoption expectations:

- **High adopters (comfortable with technology):** 3-4 out of 12 owners -- will use the portal regularly
- **Moderate adopters (use email, basic web):** 4-5 out of 12 -- will read email notifications, occasionally visit portal
- **Low/non-adopters (prefer paper/phone):** 3-4 out of 12 -- will not use the portal at all

### 8.2 The Email-First Strategy Is Correct But...

The plan wisely proposes email as the primary channel, with the portal as a secondary archive. This is the right instinct. However, it means:

**If email is where owners actually engage, and the portal is just an archive, then the portal is a very expensive filing cabinet.** A shared Google Drive or Dropbox folder achieves the archive function at zero cost.

### 8.3 Training and Onboarding

The plan mentions:
- A one-page printed user guide
- A council member available by phone
- A training session

For 60-80 year olds, this is the bare minimum. Successful technology adoption in this demographic requires:

- **In-person, hands-on training** (not a printed guide)
- **Repeated training** (not a single session)
- **A patient, available helper** for the first 3-6 months
- **Extreme patience** with varied skill levels (some will need help every time)
- **A phone number to call** when confused (the plan includes this -- good)
- **Acceptance that 25-33% may never adopt** and the system must work for them anyway

### 8.4 The Real Question

**If the strata builds the portal and 4 out of 12 owners use it regularly, while the rest rely on email and phone calls, was it worth $198,000?**

For context, $198,000 divided among 12 owners is $16,500 per owner. That is a meaningful special levy for a feature that one-third of owners may never touch.

---

## 9. Recommendations

### Critical Priority (Must Do Before Any Development)

| # | Recommendation | Rationale |
|---|---------------|-----------|
| C1 | **Conduct a formal needs assessment with all 12 owners** before committing to any approach. Survey what problems they actually experience, how they currently access strata information, and what their technology comfort level is. | The plan was developed by researchers and a project manager, but there is no evidence that owners were consulted on whether they want a portal. |
| C2 | **Trial StrataPress ($180/year) for 6 months** before making any build decision. Set it up, upload existing documents, send owners invitations, and observe actual usage. | This costs $90 (half a year) and provides real data on whether owners will use a digital portal at all. If adoption is poor with a free trial, a $198,000 custom build will not do better. |
| C3 | **Get a firm, fixed-price quote from at least two Django developers** for Phase 1 only (the 12-week MVP). Do not proceed without a written contract with milestones and payment terms. | The plan contains effort estimates but no binding cost commitment. Software estimates are notoriously optimistic. |

### High Priority (If Build Decision Is Made)

| # | Recommendation | Rationale |
|---|---------------|-----------|
| H1 | **Cut the scope by 60%.** Build Phase 1 only: document archive, meeting calendar, maintenance request form, email notifications, owner dashboard. Defer Phase 2 and Phase 3 indefinitely until Phase 1 has been in production for 6+ months with proven adoption. | 35 weeks of development is excessive. A 10-12 week MVP is the maximum that should be committed to initially. |
| H2 | **Eliminate the following features from all phases:** reply-by-email parsing, 30-year CRF funding model projections, asset register, depreciation report integration, preventive maintenance scheduling with templates, contractor insurance expiry tracking, quorum live tracking. | These features are expensive to build, rarely used, and achievable with simpler tools (spreadsheets, calendar reminders, shared documents). |
| H3 | **Budget $5,000 for a security audit** before launch. Engage a Canadian cybersecurity firm to conduct a basic penetration test and vulnerability assessment. | The portal will store personal information protected by PIPA. A breach exposes the strata council to complaints to the OIPC. |
| H4 | **Establish a maintenance contract with a developer** before launch, not after. Agree on an annual retainer ($2,000-3,000/year) for 10-20 hours of maintenance, with guaranteed response times. | The bus factor problem must be addressed proactively, not reactively. |
| H5 | **Require two council members to have admin access and basic deployment knowledge.** Conduct a knowledge transfer session and document the "break glass" procedures. | Redundancy is essential for a volunteer organization. |

### Medium Priority (Risk Mitigations)

| # | Recommendation | Rationale |
|---|---------------|-----------|
| M1 | **Add traditional password authentication as the primary login method**, with magic links as the alternative. Many 60-80 year olds are actually comfortable with passwords (they use them for email, banking, etc.) and uncomfortable with "click this link in your email to log in" which feels phishing-like. | Magic links are a good idea in theory but may confuse the target demographic. Test this assumption with actual users before committing. |
| M2 | **Use a managed database service** (DigitalOcean Managed PostgreSQL, $15/month) instead of running PostgreSQL on the same VPS. | Separating the database from the application server improves security (compromise of the web app does not immediately expose the database) and eliminates database administration from the volunteer's responsibilities. |
| M3 | **Pre-build a data export tool** that can export all portal data (documents, database) to a standard format (ZIP of PDFs + CSV). | If the portal is ever abandoned, the strata must be able to extract its records. Data portability is non-negotiable. |
| M4 | **Obtain strata council liability insurance (D&O) that explicitly covers technology-related decisions** if not already in place. | Building custom software is a council decision. If it fails, costs overrun, or a data breach occurs, council members may face personal liability. |

### Low Priority (Nice-to-Have If Budget Allows)

| # | Recommendation | Rationale |
|---|---------------|-----------|
| L1 | Consider adding PWA installability (web app manifest + basic service worker) to Phase 1 for offline document access. | Low-cost addition that helps with Salt Spring Island's intermittent connectivity. |
| L2 | Create a video walkthrough (5-10 minutes) in addition to the printed user guide. | Video tutorials are effective for elderly users who learn by watching. |

---

## 10. Alternative Approaches

### Alternative A: SaaS-Only (Recommended)

**Approach:** Use StrataPress for document management and Form B/F generation. Use PowerStrata for communication and meeting management. Use a shared Google Workspace (Drive + Docs + Sheets) for financials, maintenance tracking, and internal council documents.

| Component | Tool | Annual Cost |
|-----------|------|-------------|
| Document management + Form B/F | StrataPress | $180 |
| Communication + meetings | PowerStrata | $420 |
| Financial tracking | Google Sheets | $0 (free tier) |
| Maintenance request tracking | Google Forms + Sheets | $0 |
| Email notifications | StrataPress + PowerStrata built-in | $0 |
| **Total** | | **$600/year** |

**Pros:** Zero development cost, zero maintenance burden, immediate availability, professional security, vendor handles updates.

**Cons:** Not specifically designed for 80-year-olds, no single unified portal, some manual processes for financials, two separate logins.

**Timeline:** 2-4 weeks to set up and migrate existing documents.

### Alternative B: SaaS + Custom Landing Page

**Approach:** Use SaaS tools for the heavy lifting, but build a simple custom landing page that aggregates links and key information for owners in a senior-friendly design.

| Component | Tool | Cost |
|-----------|------|------|
| Document management + Form B/F | StrataPress | $180/year |
| Communication | PowerStrata | $420/year |
| Custom landing page (Django, 2-3 weeks dev) | Custom | $6,000-10,000 one-time |
| **Year 1 Total** | | **$6,600-10,600** |
| **Annual ongoing** | | **$600 + minimal hosting** |

The custom landing page would be:
- A single-page website with large fonts, high contrast
- Links to StrataPress (documents), PowerStrata (meetings), and Google Drive (financials)
- Emergency contacts, upcoming meetings, recent notices
- Print-friendly layout
- Extremely simple to maintain (essentially a static HTML page)

**Pros:** Gets the senior-friendly design benefit at 3-5% of the full custom cost. SaaS handles all complex functionality.

**Cons:** Owners still need to navigate to separate platforms for different functions. Not a fully unified experience.

### Alternative C: Phased Custom Build (Plan as Written, De-Risked)

**Approach:** Proceed with the plan but implement only Phase 1, with a hard stop-and-evaluate after 6 months of production use.

| Component | Cost |
|-----------|------|
| Phase 1 development (12 weeks, realistic 16) | $70,400 |
| Security audit | $5,000 |
| Developer retainer (Year 1) | $3,000 |
| Hosting | $215 |
| **Year 1 Total** | **$78,615** |
| **Decision point:** After 6 months, evaluate adoption and decide whether to continue. | |

**Pros:** Limits initial financial exposure to ~$79,000. Gets the accessibility and UX benefits. Real user data informs Phase 2 decisions.

**Cons:** Still $79,000 vs. $600/year for SaaS. If adoption is poor, $79,000 is sunk cost.

### Alternative D: Do Nothing (Minimum Viable Governance)

**Approach:** Continue with current paper/email processes. Invest in a good filing cabinet, a shared Google Drive, and a standardized email distribution list.

| Component | Cost |
|-----------|------|
| Google Workspace (for Google Drive) | $0 (personal accounts) or $84/year (business) |
| Filing cabinet and binders | $200 one-time |
| Printed owner directory | $20/year |
| **Annual Total** | **$0-84** |

**Pros:** Zero cost, zero technical risk, zero maintenance burden.

**Cons:** Does not solve the paper records problem. Does not provide easy owner access to documents. Does not automate any compliance tracking. Relies on council member diligence.

**Assessment:** This is actually how most small stratas in BC operate, and they manage fine. If the strata has functioned for years without a portal, the urgency of building one should be questioned.

---

## 11. Go/No-Go Recommendation

### Recommendation: NO-GO on Custom Development as Currently Scoped

The custom portal project should **not proceed** in its current form. The risks (cost, maintenance, adoption, bus factor) significantly outweigh the benefits for a 12-unit strata corporation with elderly owners.

### Conditional GO: Under the Following Conditions

The project could proceed, with a **Conditional GO**, if and only if ALL of the following conditions are met:

1. **A formal owner survey confirms demand.** At least 8 of 12 owners (67%) indicate they would use a digital portal and prefer it over current paper/email processes.

2. **A 6-month SaaS trial is conducted first.** StrataPress is set up, documents are uploaded, and owner usage is tracked. If usage is poor, the custom build is cancelled.

3. **Scope is reduced to Phase 1 only (12-week MVP).** Phase 2 and Phase 3 are removed from the budget and committed to only after 6 months of production Phase 1 usage with demonstrated adoption.

4. **A fixed-price development contract is secured** with milestone-based payments, not hourly billing. Maximum budget: $80,000 CAD for Phase 1.

5. **A maintenance retainer is signed** before development begins, ensuring ongoing support for at least 2 years post-launch.

6. **A security audit is budgeted** ($5,000) and scheduled before launch.

7. **At least 2 council members commit to admin training** and can perform basic operations (upload documents, add users, restart the application).

8. **A data export tool is included in Phase 1** so the strata can migrate away from the custom portal if it fails.

9. **The strata council obtains explicit legal advice** on liability exposure for building and operating a system that stores personal information under PIPA.

### If Conditions Are Not Met

Adopt **Alternative A (SaaS-Only)** or **Alternative B (SaaS + Custom Landing Page)**. These approaches deliver 70-80% of the value at 0.3-5% of the cost, with no technical maintenance burden and no bus factor risk.

---

## Appendix: Research Quality Assessment

The eight research documents supporting this project plan are of genuinely high quality. The compliance research, in particular, demonstrates a thorough understanding of the BC Strata Property Act and its implications for a portal. The accessibility research is well-grounded in evidence. The maintenance and facilities research is comprehensive.

However, the research collectively suffers from a common consulting problem: **it answers the question "How should we build this?" without adequately questioning "Should we build this at all?"** Every research document assumes custom development is the correct path and optimizes within that assumption. A more balanced research process would have included a dedicated "buy vs. build" investigation with the same rigor applied to the compliance and accessibility research.

The contradictions between the PWA research (recommending SvelteKit) and the traditional web research (recommending Django + HTMX) suggest that the research was conducted in parallel without sufficient coordination. The project manager resolved these contradictions in the plan, but the duplicated effort represents wasted research cycles.

---

## Appendix: Sources

- [StrataPress - Self-Managed Stratas](https://stratapress.com/self-managed-stratas/) -- BC-specific, $10-15/unit/year
- [PowerStrata - Strata Management Software](https://www.powerstrata.com/) -- $35/month for 25-unit strata
- [StrataCommons Organizer](https://stratacommons.ca/organizer) -- BC self-managed strata tool
- [eStrataHub - Self-Managed](https://www.estratahub.com/selfmanaged.html) -- Free document ordering
- [StrataRAM - AI Strata Manager](https://www.strataram.com) -- AI-powered strata management
- [BuildingLink Pricing](https://www.trustradius.com/products/buildinglink/pricing) -- Starting at $3/unit/month
- [Condo Control](https://www.condocontrol.com/) -- Canadian condo/strata management
- [Shiftsuite](https://shiftsuite.com/) -- Starting at $425/month
- [Freelance Developer Rates Canada 2026](https://freel.ca/cost/how-much-does-it-cost-to-hire-web-developer) -- $65-220+ CAD/hr
- [Software Development Cost in Canada 2025](https://appinventiv.com/blog/software-development-cost-in-canada/) -- Comprehensive cost guide
- [AARP 2026 Technology Trends for Older Adults](https://www.aarp.org/pri/topics/technology/internet-media-devices/2026-technology-trends-older-adults/) -- 71% of 50+ bought tech in 2025
- [AARP 2025 Technology Trends](https://www.aarp.org/pri/topics/technology/internet-media-devices/2025-technology-trends-older-adults/) -- Privacy is #1 barrier (33%)
- [Bus Factor - Wikipedia](https://en.wikipedia.org/wiki/Bus_factor) -- Key personnel risk metric

---

*This assessment represents the independent professional opinion of the consulting team. It is intended to inform the strata council's decision-making process. The final decision rests with the council and the strata corporation's owners.*
