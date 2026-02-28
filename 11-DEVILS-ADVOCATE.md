# Devil's Advocate Challenge

## Stress-Testing the Plan, the Consultant, and Every Assumption

**Date:** February 27, 2026
**Purpose:** An adversarial review of both the proposed custom portal development and the consultant's counter-recommendation. Neither side gets a free pass.

---

## Table of Contents

1. [Challenging the Project Plan](#1-challenging-the-project-plan)
2. [Challenging the Consultant](#2-challenging-the-consultant)
3. [Assumption Challenges](#3-assumption-challenges)
4. [Failure Modes](#4-failure-modes)
5. [Hidden Costs](#5-hidden-costs)
6. [Simpler Alternatives](#6-simpler-alternatives)
7. [The Hard Questions](#7-the-hard-questions)
8. [Security and Privacy Reality Check](#8-security-and-privacy-reality-check)
9. [The Verdict](#9-the-verdict)

---

## 1. Challenging the Project Plan

### 1.1 Is 42 Tables and 35 Weeks Needed for 12 Units?

**No. This is absurd scope for the problem.**

The database research document proposes 42 tables including `privacy_consents`, `privacy_settings`, `data_access_requests`, `data_retention_policies`, `limited_common_property`, `role_permissions`, `permissions`, and a `JSONB`-based audit trail with PostgreSQL triggers. This is a data model you would see at a mid-size property management company serving 500+ units, not a 12-building strata where the council president knows every owner by first name.

Let us count what is actually needed for 12 units:

| What you need | Tables |
|---------------|--------|
| Users (owners + council) | 1 |
| Units/Lots | 1 |
| Documents | 1 |
| Meetings | 1 |
| Meeting minutes (could be a document) | 0-1 |
| Maintenance requests | 1 |
| Contractors | 1 |
| Financial transactions | 1 |
| Notifications/preferences | 1 |
| **Total** | **8-9** |

You could model the entire operational reality of this strata in 10 tables. The remaining 32 tables exist because the research documents asked "what would a comprehensive strata management system look like?" rather than "what does this specific strata actually need?"

**What would need to be true to justify 42 tables:** The strata would need to be processing hundreds of transactions monthly, handling complex multi-party votes regularly, managing dozens of contractors, and facing active regulatory scrutiny. A 12-unit strata on Salt Spring Island faces none of this.

**The 35-week estimate follows from the over-scoped database.** If you right-size the data model to 10 tables and cut features to match (no CRF funding model projections, no asset register, no contractor insurance expiry tracking, no reply-by-email parsing), you are looking at 8-12 weeks for a competent developer. The plan inflated itself.

### 1.2 Is Django the Right Choice, or Still Over-Engineering?

**Django is defensible, but the plan does not follow through on its own simplicity principle.**

The plan repeatedly invokes the mantra "simplicity above all else" and then proceeds to specify:
- PostgreSQL with row-level security policies
- Full-text search with tsvector indexing across PDF content
- Trigger-based audit logging with JSONB change tracking
- WeasyPrint for PDF generation with system-level C dependencies
- Automated compliance tracking with deadline alerting
- 7-tier RBAC with a permissions matrix

This is not simplicity. This is enterprise architecture with a "simplicity" sticker on it.

If the plan genuinely prioritized simplicity, it would use:
- SQLite (the traditional UI research got this right)
- Django's built-in auth with groups (not a custom 7-role RBAC system)
- File-based document storage with folder organization
- No PDF generation (just upload PDFs manually)
- No full-text search (browsing + basic filename search is fine for 12 users)

**The contradiction:** The plan says "Can a 75-year-old use this?" but the technical architecture is designed as if maintaining it is also for 75-year-olds (it is not). The complexity should be evaluated on the maintenance axis, not the user-facing axis. Django templates with HTMX is simple to use. PostgreSQL with RLS, trigger-based auditing, and WeasyPrint is not simple to maintain.

**What would need to be true to justify this complexity:** A regulatory audit was imminent, the strata had experienced data integrity issues, or the system would eventually serve multiple strata corporations.

### 1.3 Are Compliance Requirements Being Gold-Plated?

**Yes, significantly.**

The compliance research is thorough and accurate. The problem is not that the legal analysis is wrong -- it is that the plan treats every legal requirement as a software requirement.

Consider the SPA s.35 record-keeping obligation. The law says the strata must keep certain records for 6 years. The plan interprets this as: build automated retention period tracking with administrator alerts when documents approach expiry.

**Reality for 12 units:** Put PDFs in dated folders on a shared drive. Do not delete anything. Legal obligation met. Total development cost: $0.

Consider the one-week implementation hold for 3/4 resolutions passed with <50% total votes (SPA s.50). The plan builds an automated countdown timer with enforcement logic. **This scenario occurs perhaps once per decade at a 12-unit strata.** A council member writing "reminder: wait until March 22 before acting on this" in the minutes is sufficient compliance.

Consider Form B/F generation. The plan proposes automated assembly of Form B packages from stored documents with PDF generation. **A 12-unit strata issues maybe 1-2 Form B certificates per year** (when someone sells). Manually assembling a PDF package from a shared Drive folder takes 30 minutes. Over 10 years, that is 5-10 hours of manual work versus $8,000-12,000 in development cost.

**The gold-plating pattern:** Every legal requirement has been translated into automated software, regardless of frequency of occurrence or practical necessity. The compliance checklist in the plan has 30+ items, each mapped to a feature. For a volunteer-run 12-unit strata, "we keep good records in a shared folder and the secretary knows the deadlines" is compliant.

**What would need to be true to justify automation:** The strata had missed critical deadlines, faced CRT complaints, or had council transitions where compliance knowledge was lost. Even then, a checklist in a shared Google Doc costs $0.

### 1.4 Would Owners Actually Use Magic Links?

**This is more uncertain than the plan admits.**

The plan correctly identifies passwords as a barrier for elderly users and proposes magic links as the solution. The consultant pushes back, suggesting passwords might actually be more familiar. Both are partially right, and both are partially wrong.

**The case against magic links for this demographic:**
- "Click this link in your email to log in" sounds exactly like a phishing email. Owners aged 70+ have been trained (by banks, by family, by news media) to never click links in emails. The portal would need to overcome years of anti-phishing conditioning.
- The flow requires switching between two applications (email client and browser). This is a significant cognitive task for users who keep only one window open at a time.
- Email delivery is not instantaneous. A 30-second wait for a login email feels broken to users accustomed to typing a password and pressing Enter.
- Gmail and Outlook sometimes route automated emails to spam/promotions tabs. An owner who cannot find their login email will call the council president. Every time.

**The case against passwords for this demographic:**
- They forget them. They write them on sticky notes. They use "password123."
- Password reset flows are their own UX nightmare for elderly users.

**What neither the plan nor the consultant addresses:** The most accessible authentication for this demographic might be no authentication at all for most content. Meeting minutes, bylaws, financial statements, and most documents are not private -- they are records that every owner is legally entitled to inspect (SPA s.36). A public (or semi-public with a simple shared access code) document archive covers 80% of the use case without any login.

**What would need to be true for magic links to work:** Hands-on training with each owner. A printed card explaining "this is NOT a phishing email." A phone support line for the first 3 months. Testing with actual owners before committing to the approach.

---

## 2. Challenging the Consultant

### 2.1 Is the $198K-$242K Cost Estimate Realistic or Inflated?

**It is inflated, likely by 2-3x, because it prices the plan as written rather than a rational scope.**

The consultant takes the project plan's 35-week estimate, applies a 1.5-2x overrun multiplier (reasonable for software), and prices it at mid-level Canadian freelancer rates ($110/hr). The math is correct, but the premise is wrong.

The 35-week estimate prices 42 database tables, 30+ compliance automations, reply-by-email parsing, CRF funding models, asset registers, and contractor insurance tracking. But nobody should build all of that. If you scope an MVP properly (document archive, meeting calendar, maintenance requests, email notifications, basic auth), you are looking at:

| Approach | Weeks | Cost (at $100/hr) |
|----------|-------|--------------------|
| Plan as written (all 3 phases) | 35-55 | $140,000-$220,000 |
| Phase 1 only (as consultant suggests) | 12-16 | $48,000-$64,000 |
| **Rational MVP (8-10 tables, core features only)** | **6-10** | **$24,000-$40,000** |
| Single capable developer doing it as a side project | 4-8 | **$10,000-$20,000** |

The consultant's cost estimate is accurate for the plan as written, but dishonest as a representation of "what custom development costs." It would be like pricing a car by specifying a Rolls-Royce and then concluding "cars are too expensive; take the bus."

A capable Django developer building a document archive + meeting calendar + maintenance request form + email notifications + magic link auth could deliver a working system in 6-8 weeks. At $100/hr, that is $24,000-$32,000. Still expensive for 12 units, but a far cry from $198,000.

**What would need to be true for the consultant's estimate to be fair:** The strata council had committed to building all 3 phases as scoped and would not accept a reduced scope.

### 2.2 Are the SaaS Alternatives Actually Good Enough?

**The consultant has not tested any of them with elderly users, and the evidence suggests they may not be.**

The consultant recommends StrataPress ($180/year) and PowerStrata ($420/year) as the SaaS solution. The recommendation is presented with the confidence of someone who has read marketing pages but has not sat next to a 78-year-old trying to use these platforms.

**Specific concerns about StrataPress:**
- StrataPress is primarily a Form B/F document sales platform for realtors and lawyers. The owner-facing portal is secondary to the revenue-generating document ordering system.
- The interface is designed for property managers, not elderly self-managed council members.
- There is no publicly available evidence of WCAG AA accessibility, let alone the AAA standard the project plan targets.
- The consultant lists it as "$120-180/year" without verifying whether the self-managed strata pricing tier actually includes all the features claimed.

**Specific concerns about PowerStrata:**
- The consultant's own assessment says "limited publicly available feature documentation" and "unclear mobile/responsive design capabilities."
- "Endorsed by CHOA executives" means it is popular with professional property managers. Self-managed stratas with 75-year-old volunteer council members are a very different user.
- There is zero publicly available information about the platform's accessibility features.

**The accessibility gap is real, not imagined.** The project plan's research on elderly user accessibility is genuinely excellent. The 18px+ fonts, 7:1 contrast ratios, single-column layouts, and print-first design are not vanity features -- they are the difference between a system 10 out of 12 owners can use and one that 4 out of 12 can use. No commercial strata management platform has been designed for this demographic. The consultant dismisses this with "solvable with training," but that is the same consultant who warns about user adoption risk. You cannot simultaneously argue "they might not adopt a custom portal designed for them" and "they will definitely adopt a commercial platform not designed for them with some training."

**What would need to be true for SaaS to be good enough:** Someone from the strata actually trials StrataPress and PowerStrata with the real owners and demonstrates acceptable usability. Not theoretical -- actual testing with Margaret, age 74, on her iPad.

### 2.3 Is the Consultant Being Too Conservative?

**In some respects, yes. The consultant has a clear bias toward inaction.**

The consultant's framing is consistently adversarial toward the custom build:
- Costs are presented at the maximum credible estimate
- SaaS costs are presented at the minimum
- Break-even analysis uses the most extreme comparison ($180/year StrataPress vs. $242,000 custom)
- Risk scenarios assume worst-case outcomes for custom (developer leaves, Django EOL, VPS migration) while assuming SaaS vendors never have problems

The consultant does not address:
- What happens when StrataPress shuts down or is acquired?
- What happens when PowerStrata raises prices 3x because they have 12 hostages locked in?
- What happens when the SaaS vendor's compliance features do not actually meet the strata's needs and there is no recourse?
- What is the cost of vendor lock-in for a volunteer organization that cannot easily migrate?
- What is the productivity cost of managing 3 separate tools (StrataPress + PowerStrata + Google Drive) with different logins, different interfaces, and no integration?

The consultant's "Alternative D: Do Nothing" section is also revealing. The consultant writes: "This is actually how most small stratas in BC operate, and they manage fine." This is survivorship bias. We do not hear from the stratas that failed because they lost records, missed deadlines, or had council transitions where everything fell apart. The BC CRT handles hundreds of strata disputes annually, many stemming from poor record-keeping and communication failures.

**What would need to be true for the consultant's conservatism to be justified:** The strata is functioning well today, has no pressing governance or communication problems, and this project is being driven by a single enthusiast rather than a collective need.

### 2.4 Does the SaaS Recommendation Actually Solve Compliance?

**Partially, but the consultant exaggerates coverage.**

The consultant claims SaaS covers "70-80% of requirements." Let us audit this:

| Requirement | StrataPress | PowerStrata | Google Drive | Gap |
|-------------|:-----------:|:-----------:|:------------:|-----|
| Document storage | Yes | Yes | Yes | Covered |
| Form B/F generation | Yes | No | No | Partial |
| Meeting scheduling | No | Partial | No | Gap |
| Meeting notice distribution (14-day enforcement) | No | Partial | No | Gap |
| Minutes recording and distribution | No | No | No | Gap |
| Vote threshold calculation | No | No | No | Gap |
| Quorum tracking | No | No | No | Gap |
| Maintenance request tracking | No | Partial | No | Partial |
| Financial reporting | No | No | Spreadsheet | Manual |
| Owner communication | Partial | Yes | No | Partial |
| Access control (PIPA) | Partial | Partial | Weak | Gap |
| Document retention tracking | No | No | No | Gap |
| Compliance deadline tracking | No | No | No | Gap |

**Honest coverage assessment: 40-50%, not 70-80%.** The SaaS tools cover document storage and basic communication well. They do not cover governance (meetings, votes, quorum, resolutions), financial reporting, compliance tracking, or maintenance workflows -- which are the features that distinguish a strata management system from a shared Dropbox folder.

The "70-80%" figure works only if you weight document storage as 50%+ of the total value. For a strata that needs governance tools, the coverage is much lower.

**What would need to be true for SaaS to achieve 70-80%:** The strata's primary need is genuinely just document storage and communication, with governance, financial, and compliance needs handled through manual processes.

---

## 3. Assumption Challenges

### Assumption 1: "Owners aged 60-80 cannot use technology effectively."

**Challenge:** This assumption drives both the plan (build something simple) and the consultant (they might not use it anyway). But it may be outdated. Adults 65-74 now have smartphone penetration above 80% in Canada. They use online banking, video calling, and email daily. "Elderly" in 2026 is not what it was in 2010. Some of these owners may be perfectly capable of using a commercial SaaS product with a 30-minute orientation. The plan's user persona "Margaret, age 74" is a stereotype that may not match the actual owners.

**What would need to be true:** Someone actually surveys the 12 owners to determine their real technology comfort level, not their assumed one.

### Assumption 2: "The strata will remain self-managed for the foreseeable future."

**Challenge:** The entire project assumes self-management continues. But 12 buildings with aging owners is exactly the profile of a strata that eventually hires a property manager. If a property manager is hired within 3-5 years, they will bring their own software (Shiftsuite, Condo Control, etc.) and the custom portal becomes redundant. The consultant's SaaS recommendation has the same vulnerability -- a new property manager will not use StrataPress.

**What would need to be true:** The strata council has a stated commitment to self-management for at least 5-10 years, or the solution is portable enough to hand off to a manager.

### Assumption 3: "BC compliance requirements necessitate a software system."

**Challenge:** Thousands of small BC stratas comply with the Strata Property Act using filing cabinets, binders, and email. The act requires keeping records, not digitizing them. The portal is a convenience, not a legal necessity. The plan frames compliance automation as essential, but the SPA's record-keeping requirements are met by any organized storage system, digital or physical.

**What would need to be true:** The strata has experienced compliance failures (missed deadlines, lost records, CRT complaints) that a digital system would prevent.

### Assumption 4: "12 buildings is too small for commercial software to be worthwhile."

**Challenge:** Commercial strata software like StrataPress explicitly targets self-managed stratas as small as 2 units. The "$180/year for 12 units" price is designed for this exact market segment. The plan's argument that "no existing platform serves elderly users" may be true for accessibility, but the implicit argument that "12 units is too small for SaaS" is false.

**What would need to be true:** The specific accessibility and governance needs genuinely cannot be met at any price point by existing tools.

### Assumption 5: "A technical council member will always be available."

**Challenge:** Both the plan and the consultant acknowledge the bus factor but do not resolve it. The plan says "Django is mainstream, documentation exists." The consultant says "sign a maintenance retainer." Neither addresses the deeper problem: this project exists because someone on the current council is technically motivated. When that person leaves (or passes away -- these are 60-80-year-olds), the motivation to maintain any digital system, custom or SaaS, may evaporate. The next council may prefer paper.

**What would need to be true:** At least 2-3 owners (not just council members) are digitally engaged and motivated to sustain a digital system regardless of council composition.

### Assumption 6: "The developer will build what the plan describes."

**Challenge:** The plan is 1,400+ lines of detailed specification written by a project planner, not by the developer who will build it. In practice, the developer will make hundreds of implementation decisions that diverge from the plan -- different field names, different workflows, different UI choices. The plan's level of detail creates an expectation gap. The council will compare the delivered system to the plan and find discrepancies. This is the #1 source of conflict in custom software projects.

**What would need to be true:** The developer is involved in refining the plan before committing to scope, or the plan is explicitly positioned as directional rather than prescriptive.

---

## 4. Failure Modes

### 4.1 Custom Build Failure Modes

| Failure Mode | Likelihood | Impact | Prevention |
|-------------|-----------|--------|------------|
| Developer quits or becomes unavailable mid-project | Medium | High -- partially built system with no one to finish | Fixed-price contract with milestone deliveries |
| Project costs 2x the estimate | Medium-High | High -- strata faces a special levy for a website | Capped budget with scope flexibility |
| System is built but fewer than 6 owners use it regularly | High | Medium -- expensive system sits underused | Pilot test with StrataPress first |
| Django/Python version reaches EOL before someone upgrades | Medium | Medium -- security vulnerability exposure | Maintenance retainer contract |
| The person maintaining the server stops doing so | High (over 10 years) | High -- system goes down with no recovery plan | Automated backups + documented recovery procedures |
| A data breach exposes owner personal information | Low | Very High -- PIPA complaints, reputational damage, personal liability | Security audit before launch |
| Council turns over and no one knows how to administer the system | Medium-High | High -- system becomes read-only archive or abandoned | At least 2 trained admins, detailed operations manual |
| The portal becomes a contentious strata political issue | Medium | Medium -- owners who did not want it vote to defund it | Formal owner approval (3/4 vote) before committing funds |

### 4.2 SaaS Failure Modes

| Failure Mode | Likelihood | Impact | Prevention |
|-------------|-----------|--------|------------|
| StrataPress or PowerStrata shuts down or is acquired | Low-Medium (over 10 years) | High -- data migration panic | Regular data exports; avoid deep lock-in |
| Vendor raises prices significantly | Medium | Low-Medium -- still cheap in absolute terms | Accept the risk; alternative vendors exist |
| SaaS UX is unusable for the elderly owners | Medium-High | High -- low adoption, wasted effort | Trial period before committing |
| SaaS does not cover a compliance need the strata later discovers | Medium | Medium -- need manual workaround or second tool | Comprehensive requirements mapping before committing |
| Two or three separate tools create login fatigue and confusion | Medium | Medium -- owners give up and call the council president | Single landing page with links; accept some friction |
| Vendor data is stored in the US, violating PIPA preferences | Low-Medium | Low -- PIPA requires reasonable measures, not absolute control | Verify Canadian data residency |

### 4.3 Hybrid Approach Failure Modes

| Failure Mode | Likelihood | Impact | Prevention |
|-------------|-----------|--------|------------|
| The "simple landing page" scope-creeps into a full portal | High | Medium -- you end up building the full system anyway | Rigid scope definition with no Phase 2 |
| Three tools + one landing page = four things to maintain | Medium | Medium -- complexity sprawl | Accept the tradeoff |
| Landing page becomes stale because no one updates it | Medium-High | Low -- links still work; content just gets old | Auto-populate from SaaS APIs if available |

### 4.4 Do Nothing Failure Modes

| Failure Mode | Likelihood | Impact | Prevention |
|-------------|-----------|--------|------------|
| Records lost during council transition | Medium-High | High -- compliance breach, historical loss | Better physical filing system; shared Google Drive |
| Missed compliance deadlines | Medium | Medium -- CRT exposure, potential fines | Calendar reminders; secretary's personal diligence |
| Owner frustration with poor communication | Medium | Low-Medium -- governance friction | Better email practices; monthly newsletter |
| The motivated council member feels unheard and disengages | Medium | Medium -- loss of volunteer energy | Acknowledge the need; compromise on approach |

---

## 5. Hidden Costs

### 5.1 Hidden Costs in Custom Build

| Hidden Cost | Estimated | Notes |
|-------------|-----------|-------|
| **Owner training** (in-person, repeated) | $2,000-$5,000 | Underestimated by everyone; elderly users need hands-on help |
| **Content migration** (scanning paper records, data entry) | $3,000-$10,000 | The plan mentions this nowhere. Decades of paper records need to be digitized. |
| **Security audit** (consultant recommends this) | $3,000-$5,000 | Not in the plan's budget |
| **Legal review of PIPA compliance** | $1,000-$3,000 | Should verify the system meets privacy obligations |
| **Council time** (meetings to decide requirements, review progress) | 50-100+ hours | Unpaid volunteer time with opportunity cost |
| **Strata politics** (special levy vote, debate, unhappy owners) | Unquantifiable | Some owners will oppose spending $20,000+ on a website |
| **WeasyPrint dependency management** | Ongoing | Cairo, Pango, and libffi system libraries break during OS upgrades |
| **Data export/portability tool** | $2,000-$5,000 | Must be built; not in the plan |
| **Domain/DNS management knowledge transfer** | Minimal but nonzero | Someone needs to know what a domain registrar is |

### 5.2 Hidden Costs in SaaS

| Hidden Cost | Estimated | Notes |
|-------------|-----------|-------|
| **Owner training** (still needed) | $500-$2,000 | Less than custom but still nonzero |
| **Content migration** (uploading documents) | $500-$2,000 | Someone must upload all existing documents |
| **Process adaptation** (fitting your workflow to the tool) | Ongoing | Your processes must bend to what the tool supports |
| **Feature gaps requiring workarounds** | Ongoing | Spreadsheets for financials, manual assembly for packages |
| **Multiple subscription management** | Minimal | Someone must renew and pay for 2-3 subscriptions |
| **Vendor dependency risk** | Unquantifiable | You are at the mercy of someone else's product roadmap |
| **Reduced council engagement** | Possible | If the tool is "good enough," the council may stop improving processes |

### 5.3 Hidden Costs in Do Nothing

| Hidden Cost | Estimated | Notes |
|-------------|-----------|-------|
| **Council member time on manual processes** | 10-20 hrs/month | Assembling Form B packages, distributing minutes, tracking fees |
| **Risk of compliance failure** | Unquantifiable | One CRT complaint can cost $5,000-$20,000 in legal fees |
| **Volunteer burnout** | Real | Manual processes are tedious; motivated volunteers quit |
| **Information asymmetry** | Real | Owners who do not attend meetings are uninformed |

---

## 6. Simpler Alternatives

### 6.1 Google Drive + Google Calendar + WhatsApp Group

**Could this work?** Mostly, yes.

| Need | Google Solution | Quality |
|------|----------------|---------|
| Document storage | Google Drive shared folder | Good -- versioning, search, 15GB free |
| Meeting scheduling | Google Calendar with email invites | Good -- familiar to most users |
| Meeting minutes | Google Docs | Good -- collaborative editing, PDF export |
| Maintenance requests | Google Forms -> Google Sheets | Adequate -- no status tracking |
| Financial reports | Google Sheets | Good -- more flexible than any portal |
| Communication | WhatsApp group or email list | Adequate -- but chaotic |
| Form B/F | Manual assembly from Drive | Adequate -- takes 30 minutes |

**Total cost:** $0-$84/year (free Google accounts or Google Workspace at $7/month).

**Limitations:** No access control (everyone sees everything or nothing), no structured maintenance workflow, no compliance tracking, poor UX for elderly users who do not use Google products, and WhatsApp groups become noise generators.

**Verdict:** This is where most small stratas actually live, and it works until it does not. The failure mode is gradual: files get disorganized, the wrong version gets sent, someone cannot find the 2023 insurance certificate, and eventually a CRT dispute reveals sloppy record-keeping.

### 6.2 Simple WordPress or Notion Site

**Could this work?** For the read-only document archive portion, yes.

WordPress with a simple theme + password-protected pages provides:
- Document library with categories and search
- Meeting calendar
- News/announcements
- Print-friendly pages
- Familiar admin interface

**Total cost:** $50-$200/year (hosting + domain).

**Limitations:** No structured data (maintenance requests become just web forms emailed to the council), no financial tracking, no vote/quorum management, weak access control (page-level, not document-level), security vulnerabilities if plugins are not updated.

Notion is similar: good for document organization, poor for structured workflows, and requires Notion familiarity that elderly users may not have.

**Verdict:** WordPress is genuinely viable as a "strata website" (document archive + notice board). It fails as a "strata management system" (governance, financials, maintenance tracking). If the strata's need is really just "a place to put documents where owners can find them," WordPress is the right answer at 5% of the cost.

### 6.3 Better Email Communication

**Could this work?** For the communication problem, absolutely.

The plan's own research emphasizes email-first design. If email is where owners engage, then the "portal" need is really a "better email workflow" need. A council member using Mailchimp (free for <500 contacts) could:
- Send formatted meeting notices with attachments
- Track who opened the email (engagement data)
- Send automated reminders
- Maintain a mailing list that survives council transitions

Combined with a shared Google Drive for document storage, this covers communication + document access with zero custom development.

**Total cost:** $0 (Mailchimp free tier).

**Verdict:** This solves the communication problem elegantly. It does not solve the governance or maintenance tracking problems. But those may not be the actual problems (see Section 7).

### 6.4 A Part-Time Strata Manager

**Could this work?** This is the elephant in the room that nobody is discussing.

A part-time strata manager on Salt Spring Island (or remote) costs approximately:
- $200-$500/month for basic administrative support (10-20 hours/month)
- $2,400-$6,000/year

For that money, you get a human being who:
- Keeps records organized (however they prefer)
- Sends meeting notices on time
- Assembles Form B/F packages
- Tracks maintenance requests
- Follows up on action items
- Knows the Strata Property Act
- Does not require PostgreSQL

**Cost comparison over 10 years:**

| Approach | 10-Year Cost |
|----------|-------------|
| Custom portal (plan as written) | $183,000-$299,000 |
| Custom portal (rational MVP) | $30,000-$50,000 + $30,000 maintenance |
| SaaS (StrataPress + PowerStrata) | $6,000 |
| Part-time strata manager | $24,000-$60,000 |
| Google Drive + Mailchimp | $0-$840 |

A part-time strata manager at $300/month costs $36,000 over 10 years -- comparable to a rational MVP custom build, with zero technical risk, zero bus factor for the technology, and the added benefit of a human who handles the 20% of work that no software can automate (phone calls to contractors, handwritten notes to owners who do not use email, attending BC Hydro outage calls).

**What would need to be true for this to work:** The strata council is willing to allocate a modest monthly budget, and a suitable person is available on Salt Spring Island or remotely.

---

## 7. The Hard Questions

### 7.1 Is Anyone Actually Asking the 12 Owners What They Want?

**This is the most important question in this entire process, and the answer appears to be no.**

The project plan was developed through AI-assisted research. The consultant's assessment reviewed the plan. This devil's advocate challenges both. At no point has anyone sat down with the 12 actual owners and asked:

- "What problems do you have with how the strata is currently run?"
- "Do you have trouble accessing strata documents?"
- "Would you use a website to check maintenance request status?"
- "What would make your life easier as a strata owner?"
- "Would you prefer the strata spend $20,000+ on a website, or $3,000/year on a part-time manager?"

The plan implicitly assumes the answers. The consultant implicitly assumes different answers. Neither has evidence.

**What I suspect the actual answers would be:** "I just want to know when the AGM is and see the budget beforehand." "Can someone fix the pothole in parking lot B?" "I do not want to pay a special levy for a website." "David already sends us email updates; that is fine."

If even 3 out of 12 owners say "I do not want this and I do not want to pay for it," the project has a political problem that no technology can solve.

### 7.2 What Problem Are We Actually Solving?

**Be honest: is this a technology problem or a people/process problem?**

The plan identifies these problems:
1. Paper records get lost during council transitions
2. Owners cannot easily access strata documents
3. The council struggles to track compliance deadlines
4. Maintenance requests get lost in email
5. Assembling Form B packages is tedious

Problems 1 and 2 are solved by a shared Google Drive ($0). Problem 3 is solved by a shared Google Calendar with reminders ($0). Problem 4 is solved by a simple Google Form + Sheet ($0). Problem 5 occurs 1-2 times per year and takes 30 minutes each time.

**The uncomfortable possibility:** The real problem is not "we do not have the right tools." The real problem might be "we do not have organized processes and the council does not have enough time/energy." A portal does not fix disorganized people. It gives disorganized people a fancier place to be disorganized.

If David (the council president persona) is currently managing things through "a mix of email, phone calls, and a shared Google Drive," the question is: why is that insufficient? Is it the tools, or is it that David is doing 15 hours/month of volunteer work and is tired?

### 7.3 Is This Being Driven by a Tech-Savvy Outlier?

**Almost certainly, and this is the project's deepest risk.**

Every custom strata/HOA software project I have seen follows the same pattern:
1. A technically inclined council member sees inefficiency
2. They research solutions and become excited about the possibilities
3. They champion a development project
4. The project is built (sometimes)
5. The champion eventually rotates off council
6. Nobody else understands or cares about the system
7. The system is abandoned within 2-5 years of the champion's departure

**This is not a hypothetical.** This is the modal outcome for volunteer-organization software projects. The consultant warns about this. The plan acknowledges the bus factor. But neither confronts the implication: **the most likely 10-year outcome for this project is abandonment, regardless of which approach is chosen.**

This does not mean the project should not happen. It means the project should be designed for graceful abandonment: data exportable, SaaS transferable, no custom infrastructure that becomes a liability.

### 7.4 What Is the Cost of Doing Nothing?

**Lower than anyone promoting the project wants to admit.**

The strata has existed without a portal. Council transitions have happened. AGMs have been held. Documents have been filed. Maintenance has been performed. The strata has not collapsed.

The cost of doing nothing is:
- Continued manual processes (real but manageable)
- Occasional lost documents (annoying but survivable)
- Possible missed compliance deadlines (risky but improbable if the secretary is diligent)
- Owner frustration with poor communication (real but not crisis-level)

The catastrophic scenario -- a CRT complaint arising from lost records -- is real but rare. Most small stratas never face CRT proceedings. The expected cost of doing nothing, weighted by probability, is probably $500-$2,000/year in incremental volunteer time and minor inefficiency.

Compare that to the $20,000-$200,000 cost of doing something. The "something" must deliver $20,000-$200,000 worth of value to be justified. For 12 units, that is a high bar.

---

## 8. Security and Privacy Reality Check

### 8.1 What Are the Real Threats for 12 People on a Small Island?

Let us be honest about the threat model:

| Threat | Likelihood | Impact | Reality Check |
|--------|-----------|--------|---------------|
| Nation-state hacker targets the strata portal | Effectively zero | N/A | Nobody is hacking a 12-unit strata on Salt Spring Island |
| Automated bot finds an unpatched vulnerability | Low-Medium | Medium | Real risk if the server is not patched, but low-value target |
| Disgruntled owner tries to access another owner's financial data | Very Low | Low-Medium | They could just ask the council; SPA gives inspection rights |
| Former council member retains access they should not have | Low | Low | 12 people know each other; this is a conversation, not a security incident |
| Server is compromised and data is leaked | Very Low | Medium | The data is not particularly valuable (names, addresses, strata fees) |
| Email-based account takeover via magic link | Very Low | Low | What would the attacker do? Read the meeting minutes? |
| Backup data is exposed | Very Low | Low | Same data, same lack of value to attackers |

**The honest assessment:** The security risk of a 12-unit strata portal is minimal. The data is not sensitive in the way that health records, financial accounts, or government secrets are sensitive. The worst-case breach exposes owner names, addresses, phone numbers, and strata fee amounts -- information that is largely available through the Land Title Office anyway.

**This does not mean security does not matter.** It means the $5,000 penetration test the consultant recommends is disproportionate to the risk. Basic security hygiene (HTTPS, Django's built-in protections, magic link expiry, automated backups) is sufficient. The plan's security posture is actually overkill: row-level security, JSONB audit trails, and IP-address logging for 12 users who all know each other is security theater.

### 8.2 PIPA: Real Obligation or Overblown Concern?

**Real but manageable.**

BC PIPA applies. The strata collects personal information (names, addresses, phone numbers). Under PIPA, they must:
- Collect only what is needed (they already do)
- Protect it with reasonable security measures (HTTPS + basic auth = reasonable)
- Allow individuals to access their own information (already required by SPA)
- Report breaches to the OIPC (extremely unlikely to be needed)

The plan treats PIPA compliance as requiring privacy consent tracking tables, data access request workflows, and retention policy automation. This is GDPR-level compliance infrastructure for a Canadian provincial privacy law that primarily requires "be reasonable."

**What "reasonable" looks like for 12 units:** Lock the filing cabinet. Password-protect the shared Drive. Use HTTPS on the portal. Do not email owner financial details to non-owners. Done.

### 8.3 The Bigger Privacy Risk Nobody Mentions

The biggest privacy risk in this strata is not the portal. It is the WhatsApp group where council members discuss owner complaints by name, the email chain where the treasurer sends the arrears list to all council members as an unencrypted attachment, and the paper copy of the strata roll sitting in the council president's unlocked desk drawer.

A portal actually improves privacy by centralizing data access behind authentication. But nobody is going to sue the strata over the WhatsApp group. The threat model is social, not technical.

---

## 9. The Verdict

### What Everyone Gets Right

**The plan gets right:**
- The legal compliance research is excellent and accurate
- Django + HTMX is the correct technology stack for custom development
- The accessibility-first design philosophy is genuinely important
- Email-first communication strategy is wise
- The phased approach is prudent

**The consultant gets right:**
- The scope is disproportionate to the organization
- The bus factor is the single biggest risk
- SaaS should be trialed before committing to custom development
- A formal owner survey is essential
- D&O liability insurance should be in place
- A data export tool is non-negotiable

### What Everyone Gets Wrong

**The plan gets wrong:**
- Treating every legal requirement as a software automation requirement
- 42 database tables for 12 units
- Specifying 35 weeks of development without considering radical scope reduction
- Not addressing content migration (decades of paper records)
- Assuming magic links will "just work" with 75-year-olds
- Underestimating the political cost (special levy debate)

**The consultant gets wrong:**
- Pricing the custom build at the plan's inflated scope, not a rational scope
- Claiming SaaS covers 70-80% when it realistically covers 40-50%
- Not testing SaaS accessibility with the actual user demographic
- Dismissing the accessibility argument with "solvable with training"
- Ignoring the part-time strata manager option entirely
- Presenting a break-even analysis that compares a Rolls-Royce to a bus pass

### What I Would Actually Recommend

**Phase 0 (Month 1): Ask the owners. This is not optional.**

Conduct a brief, in-person survey of all 12 owners. Ask:
1. What are your biggest frustrations with how strata business is currently handled?
2. Do you use the internet regularly? For what?
3. Would you use a website to access strata documents? How often?
4. Would you be willing to pay a one-time special levy of $X for a digital system?
5. Would you prefer the strata hire a part-time manager instead?

If 8+ owners say yes to question 3 and yes to question 4, proceed. If not, stop here.

**Phase 1 (Month 2-3): Trial StrataPress for $90 (6 months).**

Upload documents. Send owners login credentials. Observe who logs in and how often. After 3 months, you will know:
- How many owners actually use a digital portal
- Whether the StrataPress UX is acceptable or genuinely unusable
- What features owners ask for that StrataPress does not provide

Cost: $90 + 10-15 hours of setup time. Risk: near zero.

**Phase 2 (Month 4): Decision point.**

Based on actual evidence (not projections), choose one:

| If... | Then... |
|-------|---------|
| Most owners use StrataPress and find it acceptable | Stay with SaaS. Supplement with Google Drive for financials and governance. Total cost: $600/year. You are done. |
| Most owners log in but struggle with the interface | Commission a simple custom landing page (2-3 weeks, $6,000-$10,000) that wraps StrataPress + other tools in a senior-friendly interface. Total cost: $10,000 + $600/year. |
| Most owners do not log in at all | The problem is not the tool; the problem is adoption. Consider a part-time strata manager ($300/month) instead. No technology will fix this. |
| Specific governance/compliance gaps are unacceptable | Commission a focused MVP custom portal (6-10 weeks, $24,000-$40,000) that addresses ONLY the gaps. Use StrataPress for document storage. No 42-table database. No CRF funding models. No reply-by-email parsing. |

**Phase 3 (Year 2+): Evaluate annually.**

Every year, ask: Is this still working? Does the council still have someone who can manage it? Should we change approaches? A $600/year SaaS subscription is trivially reversible. A $40,000 custom build is not. Choose the reversible option until you have overwhelming evidence that the irreversible one is necessary.

### The Core Principle

**Make the smallest possible investment that provides evidence for the next decision.** Do not spend $200,000 based on a plan. Do not spend $0 based on conservatism. Spend $90 on a trial. Then $10,000 on a landing page or $24,000 on an MVP. Each step should be justified by evidence from the previous step.

The plan is a technical document written to answer "how." The consultant is a risk assessment written to answer "whether." Nobody has written the document that answers "what problem are we actually solving and for whom?" That document should be written first, by the 12 owners, in their own words.

---

## Summary Table: Challenge Results

| Claim | Challenged By | Verdict |
|-------|-------------|---------|
| "35 weeks and 42 tables are needed" | Devil's advocate | **False.** 8-12 weeks and 10 tables suffice for a rational MVP. |
| "Custom build costs $198K-$242K" | Devil's advocate | **Inflated.** A rational MVP costs $24K-$40K. The consultant priced the wrong scope. |
| "SaaS covers 70-80% of requirements" | Devil's advocate | **Exaggerated.** Realistically 40-50% for governance-heavy needs. |
| "The bus factor is the biggest risk" | Plan + Consultant | **Agreed by all.** No mitigation fully addresses this for any approach. |
| "Magic links are ideal for elderly users" | Devil's advocate | **Unproven.** May trigger phishing anxiety. Must test with actual users. |
| "A custom portal is the wrong approach" | Devil's advocate | **Possibly premature.** A right-sized custom build ($24K-$40K) may be justified if SaaS trials fail. |
| "SaaS is the right approach" | Devil's advocate | **Possibly.** But untested with the actual demographic. |
| "The accessibility gap justifies custom development" | Devil's advocate | **Partially valid.** The gap is real but may not require a full custom system to address. |
| "The strata needs this portal" | Devil's advocate | **Unproven.** Nobody has asked the 12 owners. |
| "Doing nothing is fine" | Devil's advocate | **Risky over time.** Current processes will degrade as council members age and turn over. |

---

*This challenge is not intended to kill the project. It is intended to ensure that whatever is built (or bought, or done) is grounded in evidence, sized to reality, and resilient to the passage of time. The worst outcome is spending $200,000 on a system that 4 people use. The second worst outcome is spending $0 and losing decades of strata records during the next council transition. The right answer is somewhere in between, and it starts with asking the owners.*
