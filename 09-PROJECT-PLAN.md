# Salt Spring Island Strata Management Portal -- Project Plan

**Date:** February 27, 2026
**Prepared for:** 12-Building Strata Corporation, Salt Spring Island, BC, Canada
**Status:** Final Draft

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [User Personas](#2-user-personas)
3. [Feature Priority Matrix](#3-feature-priority-matrix)
4. [Recommended Tech Stack](#4-recommended-tech-stack)
5. [System Architecture](#5-system-architecture)
6. [Database Design](#6-database-design)
7. [UI/UX Strategy](#7-uiux-strategy)
8. [Compliance Checklist](#8-compliance-checklist)
9. [Development Phases](#9-development-phases)
10. [Security Considerations](#10-security-considerations)
11. [Hosting and Deployment](#11-hosting-and-deployment)
12. [Maintenance and Support](#12-maintenance-and-support)
13. [Risk Register](#13-risk-register)
14. [Estimated Effort](#14-estimated-effort)

---

## 1. Executive Summary

### What We Are Building

A web portal for a self-managed, 12-building bare land strata corporation on Salt Spring Island, BC. The portal replaces paper records, email chains, and filing cabinets with a single, accessible, legally compliant system that:

- Gives owners a clear window into strata documents, finances, meetings, and maintenance
- Gives council members tools to manage governance, track tasks, coordinate contractors, and meet their legal obligations under the BC Strata Property Act
- Meets all record-keeping, privacy, and governance requirements of the BC Strata Property Act, BC PIPA, and Salt Spring Island's Islands Trust framework

### Why We Are Building It

1. **Legal compliance**: The Strata Property Act (s. 35) requires extensive record-keeping, document access within 1-2 weeks of request, and retention periods of 2-6 years to permanent. A digital system makes compliance automatic rather than aspirational.
2. **Council transition risk**: When council members change at each AGM, institutional knowledge walks out the door. A portal preserves continuity.
3. **Remote owner access**: Salt Spring Island strata lots may have seasonal or non-resident owners. A portal gives all owners equal access regardless of physical location.
4. **Elderly user needs**: Owners aged 60-80 need large text, simple navigation, and the ability to print everything. No existing commercial strata platform is designed for this demographic.
5. **Cost savings**: Commercial strata platforms cost $10-15/unit/year with features designed for professional property managers. A custom portal costs under $100/year total to host and is designed for the actual users.

### Core Design Principle

**Simplicity above all else.** Every decision in this plan is filtered through the question: "Can a 75-year-old owner on Salt Spring Island use this without calling their grandchild for help?" If the answer is not a confident yes, the feature is simplified or deferred.

---

## 2. User Personas

### Persona 1: Owner (Primary User)

- **Name:** Margaret, age 74
- **Technical comfort:** Uses email daily, browses weather and news websites, owns an iPad and a desktop computer
- **Needs:** Read meeting minutes, view financial statements, check maintenance request status, download bylaws, RSVP to meetings, print documents for her files
- **Frustrations:** Small text, passwords she forgets, confusing navigation, unexpected pop-ups, interfaces that look "like an app instead of a website"
- **How she will use the portal:** Receives an email notification about a new document, clicks the link, reads or prints it. Logs in once or twice a month. Wants everything to feel like reading a letter, not using software.

### Persona 2: Council Member

- **Name:** David, age 68, strata council president
- **Technical comfort:** Comfortable with email, spreadsheets, and basic web tools. Used to managing strata business through a mix of email, phone calls, and a shared Google Drive.
- **Needs:** Upload meeting minutes and documents, track maintenance requests, manage contractor contacts, prepare AGM packages, monitor compliance deadlines, track action items from council meetings
- **Frustrations:** Losing track of what was decided at meetings, not knowing which contractor to call for plumbing, assembling Form B packages manually, worrying about whether the strata is meeting its legal deadlines
- **How he will use the portal:** Logs in weekly. Uploads documents after council meetings. Reviews maintenance requests and assigns them. Checks the compliance dashboard before each council meeting.

### Persona 3: Secretary/Treasurer

- **Name:** Susan, age 66, serves as both secretary and treasurer
- **Technical comfort:** Experienced with spreadsheets and basic accounting. The most technically capable council member.
- **Needs:** Record meeting minutes directly in the portal, track strata fee payments and arrears, manage the operating fund and CRF, prepare annual budgets and financial statements, generate Form B and Form F certificates, maintain the strata roll
- **Frustrations:** Manually calculating vote thresholds, assembling financial reports from multiple spreadsheets, tracking who has and has not paid their strata fees, remembering all the regulatory deadlines
- **How she will use the portal:** Logs in several times a week. Uses the admin/council backend to manage finances, record minutes, and handle certificate requests. The portal's most active user.

---

## 3. Feature Priority Matrix

### Must-Have (MVP -- Legal Compliance and Core Function)

| # | Feature | Justification |
|---|---------|---------------|
| 1 | **Document management** with categories, upload, versioning, search | SPA s.35 record-keeping obligation; foundational to everything else |
| 2 | **Role-based access control** (Owner, Council, Secretary/Treasurer, Admin) | PIPA privacy requirements; different users see different data |
| 3 | **Owner directory / Strata roll** | SPA s.35(1)(b) -- must maintain current owner list |
| 4 | **Meeting scheduling with notice period enforcement** | SPA requires 14-day (AGM/SGM) and 1-week (council) notice minimums |
| 5 | **Meeting minutes recording and storage** | SPA s.35 -- minutes must be recorded and kept 6 years |
| 6 | **Email notifications** (new documents, meetings, maintenance updates) | Primary communication channel for elderly users |
| 7 | **Maintenance request submission and tracking** | Core owner-facing feature; simple form with status tracking |
| 8 | **Financial summary display** (operating fund, CRF balances, budget vs. actual) | SPA requires financial transparency; owners need this at AGM |
| 9 | **Magic link authentication** (passwordless login) | Critical for 60-80 age demographic; eliminates password problems |
| 10 | **Print-friendly views** on every page | Elderly users print documents; BC law requires copy access |
| 11 | **Compliance deadline dashboard** (AGM, depreciation report, EPR, insurance renewal) | Prevents missed legal deadlines |
| 12 | **PDF generation** for Form B, Form F, meeting notice packages | SPA requires these certificates within 7 days of request |

### Should-Have (Phase 2 -- Good Governance)

| # | Feature | Justification |
|---|---------|---------------|
| 13 | **Vote threshold calculator** (majority, 3/4, 80%, unanimous) | Correct vote calculations are legally critical |
| 14 | **Resolution lifecycle tracking** (proposed, voted, passed/failed, implemented) | Tracks whether decisions are actually acted on |
| 15 | **Action item tracking** from meetings with assignments and due dates | Prevents items from falling through the cracks |
| 16 | **Contractor database** with insurance tracking and expiry alerts | WorkSafeBC and liability insurance verification is a council duty |
| 17 | **Quorum tracker** with RSVP system and adjourned meeting workflow | SPA s.48 has specific quorum rules the portal should enforce |
| 18 | **Preventive maintenance scheduler** with seasonal templates | Salt Spring Island climate requires proactive maintenance |
| 19 | **CRF/depreciation report integration** (funding gap analysis) | Connects long-term financial planning to actual spending |
| 20 | **Full-text search** across documents and minutes (PDF content indexing) | Owners need to find information across years of records |
| 21 | **Proxy form management** (upload, validation) | SPA allows proxy voting; must be tracked properly |
| 22 | **Building-specific filtering** for documents and maintenance | 12 buildings need per-building views |

### Nice-to-Have (Phase 3 -- Enhanced Experience)

| # | Feature | Justification |
|---|---------|---------------|
| 23 | **Asset register** linked to depreciation report line items | Supports long-term capital planning |
| 24 | **Budget vs. actual reporting** with variance analysis by category and building | Financial transparency beyond basic summaries |
| 25 | **Electronic voting during meetings** (real-time yes/no/abstain) | Simplifies vote tallying for hybrid meetings |
| 26 | **Reply-by-email for simple actions** (RSVP, simple votes) | Reduces portal visits for routine interactions |
| 27 | **Calendar export** (.ics files, "Add to Google/Apple Calendar" buttons) | Convenience for owners who use digital calendars |
| 28 | **Bylaw enforcement workflow** (complaint, notice, hearing, decision, fine) | Due process tracking for bylaw contraventions |
| 29 | **Emergency contact card** (printable, prominent display) | Safety for elderly residents |
| 30 | **CRT dispute tracking** | Tracks Civil Resolution Tribunal proceedings |
| 31 | **Online strata fee payment** integration | Convenience; not legally required |
| 32 | **Automated retention period alerts** for document lifecycle | Proactive compliance for document retention |

---

## 4. Recommended Tech Stack

### The Decision: Server-Rendered Django with HTMX

After evaluating three UI approaches (Modern PWA with Next.js/React, Simple Traditional with Django, and a hybrid approach), the recommendation is unequivocal: **Django with server-rendered HTML and HTMX progressive enhancement**.

### Why Not a Modern SPA or PWA?

The PWA research identified genuine benefits -- offline access, push notifications, installability. However, for this project:

1. **12 users do not need offline-first architecture.** Salt Spring Island has reliable (if sometimes slow) internet. Caching bylaws for offline reading is a nice-to-have that adds significant complexity.
2. **Push notifications are less reliable than email** for users aged 60-80. Browser push notifications are confusing, get blocked, and are not universally supported on iOS Safari for older devices.
3. **React/Next.js creates a maintenance burden** this project cannot sustain. The PWA research itself acknowledged that React adds 200+ npm dependencies, a build pipeline, and requires frontend + backend expertise to maintain. The strata council will not have a React developer on call.
4. **PWA "app-like" navigation removes familiar browser controls** (back button, bookmarks, visible URL bar) that elderly users depend on.

The PWA approach would be the right choice for a commercial product with hundreds of users and a dedicated engineering team. For 12 elderly users on Salt Spring Island with volunteer maintenance, it is over-engineering.

### Why Django Specifically?

| Factor | Django | Alternatives |
|--------|--------|-------------|
| **Admin panel** | Built-in; council members can manage content without custom development | Rails: scaffolding is similar; Flask: must build everything; Express: must build everything |
| **Authentication** | Built-in with extensible auth backends (magic links via django-sesame) | All alternatives require assembling auth from scratch |
| **Template system** | Simple HTML with variables; readable by anyone who knows HTML | React JSX is not HTML; requires JavaScript knowledge |
| **Ecosystem** | 20 years of stability; massive community; easy to find developers | Flask is too minimal; Express has dependency churn |
| **LTS releases** | 3+ year security support per LTS release; currently Django 5.x | No equivalent in Express/Flask/Rails ecosystem |
| **Total dependencies** | 6 Python packages | React stack: 20+ Python + 200+ npm packages |
| **Build step** | None | React/Next.js: Webpack/Vite config, transpilation, bundling |
| **Maintenance skill required** | Python + HTML + CSS | React: JavaScript, React, CSS-in-JS, REST API, Python, SQL |

### Final Technology Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| **Language** | Python 3.12+ | Most widely known programming language |
| **Framework** | Django 5.x (LTS) | Batteries included; admin, auth, ORM, forms, email |
| **Templates** | Django Templates | Built-in; no additional dependency |
| **Frontend Enhancement** | HTMX 2.x (14KB) | Progressive enhancement only; everything works without it |
| **CSS** | Custom CSS (~500 lines) | One file; no framework needed for 5-6 page templates |
| **Database** | PostgreSQL 16+ | See Section 6 for justification |
| **Static Files** | WhiteNoise | Serves static files from Django; no nginx needed |
| **PDF Generation** | WeasyPrint | HTML-to-PDF for Form B, Form F, meeting packages |
| **Email** | Django email + Postmark | Transactional email for notifications and magic links |
| **Authentication** | django-sesame | Magic link authentication; password fallback built into Django |
| **Full-Text Search** | PostgreSQL tsvector/tsquery | Built-in; no Elasticsearch needed |
| **Hosting** | DigitalOcean or Hetzner VPS | See Section 11 |
| **Backups** | pg_dump + rclone to Backblaze B2 | Automated daily; off-site replication |
| **Domain** | .ca domain | ~$15/year |

### Python Dependencies (Complete)

```
django>=5.1,<6.0
django-sesame>=3.0          # Magic link auth
django-htmx>=1.17           # HTMX integration helpers
whitenoise>=6.5              # Static file serving
weasyprint>=62.0             # PDF generation
gunicorn>=22.0               # WSGI production server
psycopg[binary]>=3.1         # PostgreSQL adapter
```

**Seven packages.** That is the entire application dependency tree.

### Why PostgreSQL Over SQLite?

The simple traditional UI research recommended SQLite, while the database architecture research recommended PostgreSQL. The recommendation here is **PostgreSQL**, for three reasons:

1. **Concurrent writes during AGM voting**: Even 12 users submitting votes simultaneously creates write contention that SQLite handles poorly due to file-level locking. PostgreSQL's MVCC (multi-version concurrency control) handles this trivially.
2. **Built-in full-text search**: PostgreSQL's tsvector indexing eliminates the need for a separate search engine. For searching meeting minutes and bylaws, this is a significant simplification.
3. **Row-level security**: PostgreSQL can enforce access control at the database level, providing defence-in-depth for PIPA compliance.

The operational overhead of PostgreSQL is minimal: one Docker container or managed instance. For a system that stores legally required financial records and governance votes, the stronger data integrity guarantees justify the small additional complexity over SQLite.

---

## 5. System Architecture

### High-Level Architecture

```
                    OWNER / COUNCIL MEMBER
                    (Browser on Desktop, iPad, or Phone)
                              |
                              | HTTPS
                              |
                    +---------v----------+
                    |    Caddy / nginx    |  (Reverse proxy + auto-SSL)
                    +--------------------+
                              |
                    +---------v----------+
                    |   Gunicorn (WSGI)   |  (2-4 workers for 12 users)
                    +--------------------+
                              |
                    +---------v----------+
                    |   Django Application |
                    |                      |
                    |  +----------------+  |
                    |  |   Templates    |  |  HTML pages rendered server-side
                    |  |   (+ HTMX)    |  |  HTMX for progressive enhancement
                    |  +----------------+  |
                    |  +----------------+  |
                    |  |     Views      |  |  Request handlers (Python)
                    |  +----------------+  |
                    |  +----------------+  |
                    |  |  Django Admin  |  |  Council content management
                    |  +----------------+  |
                    |  +----------------+  |
                    |  |   Models/ORM   |  |  Data access layer
                    |  +----------------+  |
                    |  +----------------+  |
                    |  | WhiteNoise     |  |  Static file serving (CSS, images)
                    |  +----------------+  |
                    +----------+-----------+
                               |
              +----------------+----------------+
              |                                 |
    +---------v----------+            +---------v----------+
    |    PostgreSQL 16    |            |   Local Filesystem  |
    |    (Single Instance)|            |   /data/documents/  |
    |                     |            |   (PDFs, uploads)   |
    +---------------------+            +---------------------+
              |                                 |
              +----------------+----------------+
                               |
                    +----------v-----------+
                    |   Backblaze B2        |
                    |   (Off-site Backups)  |
                    |   pg_dump + rclone    |
                    +----------------------+
                               |
                    +----------v-----------+
                    |   Postmark / Mailgun  |
                    |   (Transactional      |
                    |    Email - SMTP)      |
                    +----------------------+
```

### Django Application Structure

```
strata_portal/
    manage.py
    strata_portal/              # Project settings
        settings.py
        urls.py
        wsgi.py
    accounts/                   # Owner profiles, magic link auth, roles
        models.py               # User, Person, Owner, Role, UserRole
        views.py                # Login, profile, strata roll
        admin.py                # Django admin for user management
    documents/                  # Document upload, categorization, versioning
        models.py               # Document, DocumentCategory, DocumentAccessLog
        views.py                # List, detail, upload, download, search
    meetings/                   # Scheduling, agendas, minutes, RSVP, voting
        models.py               # Meeting, AgendaItem, Minutes, Motion, Vote, Resolution
        views.py                # Calendar, detail, RSVP, minute-taking
    finances/                   # Financial summaries, budget tracking, fees
        models.py               # Account, Budget, Transaction, StrataFee, SpecialLevy
        views.py                # Dashboard, reports, Form B/F generation
    maintenance/                # Maintenance requests, work orders, contractors
        models.py               # MaintenanceRequest, WorkOrder, Contractor
        views.py                # Submit request, track status, contractor directory
    compliance/                 # Deadlines, insurance, depreciation reports
        models.py               # ComplianceItem, InsurancePolicy, DepreciationReport
        views.py                # Dashboard, alerts
    notifications/              # Email dispatch, digest scheduling
        models.py               # NotificationPreference
        tasks.py                # Email sending functions
    templates/                  # All HTML templates (shared)
        base.html               # Base layout (nav, footer, print styles)
        home.html               # Owner dashboard / landing page
        documents/              # Document templates
        meetings/               # Meeting templates
        finances/               # Financial templates
        maintenance/            # Maintenance templates
        admin/                  # Council backend templates
    static/                     # CSS, images (no JavaScript build)
        css/
            main.css            # Single stylesheet (~500 lines)
            print.css           # Print stylesheet
        images/
```

### Key Architectural Decisions

1. **Monolithic application**: One codebase, one deployment, one server. No microservices, no API layer, no separate frontend build. The entire system can be understood by a single developer.

2. **Server-rendered HTML**: Every page is a complete HTML document. The browser does what it was designed to do: display HTML. No client-side routing, no state management, no loading spinners.

3. **HTMX as progressive enhancement**: HTMX is used for small quality-of-life improvements (inline form submission, partial page updates) but every interaction works without JavaScript. If HTMX fails to load, forms still submit via standard HTML POST.

4. **Django Admin for council**: The built-in Django Admin panel is used for content management (uploading documents, managing users, editing records). This saves weeks of custom admin development.

5. **Email as the primary outbound channel**: The portal pushes information to owners via email. The portal itself is a reference archive. An owner who only reads email still gets 90% of the value.

---

## 6. Database Design

### Database Choice: PostgreSQL 16+ (Single Instance)

See Section 4 for justification. PostgreSQL provides concurrent access, built-in full-text search, row-level security, and robust data integrity -- all necessary for a system storing legally required financial and governance records.

### Entity-Relationship Overview

```
 STRATA_CORPORATION
       |
       |--- 1:N --- STRATA_LOTS
       |                |
       |                |--- N:M --- OWNERS --- N:1 --- PERSONS --- 1:1 --- USER_ACCOUNTS
       |                |                                   |
       |                |--- 1:N --- STRATA_FEES            |--- N:M --- USER_ROLES --- N:1 --- ROLES
       |                |--- 1:N --- FEE_PAYMENTS           |
       |                                                    |--- 1:N --- PRIVACY_CONSENTS
       |
       |--- 1:N --- COMMON_PROPERTY
       |                |
       |                |--- 1:N --- INSPECTIONS
       |
       |--- 1:N --- MEETINGS
       |                |
       |                |--- 1:N --- MEETING_ATTENDEES
       |                |--- 1:N --- AGENDA_ITEMS
       |                |--- 1:1 --- MINUTES
       |                |--- 1:N --- MOTIONS --- 1:N --- VOTES
       |                                     --- 1:1 --- RESOLUTIONS
       |
       |--- 1:N --- BYLAWS
       |
       |--- 1:N --- MAINTENANCE_REQUESTS --- 1:N --- WORK_ORDERS --- N:1 --- CONTRACTORS
       |
       |--- 1:N --- FINANCIAL_ACCOUNTS --- 1:N --- TRANSACTIONS
       |                               --- 1:N --- BUDGETS
       |
       |--- 1:N --- SPECIAL_LEVIES --- 1:N --- LEVY_PAYMENTS
       |
       |--- 1:N --- DOCUMENTS --- N:1 --- DOCUMENT_CATEGORIES
       |                      --- 1:N --- DOCUMENT_ACCESS_LOG
       |
       |--- 1:N --- INSURANCE_POLICIES
       |--- 1:N --- COMPLIANCE_ITEMS
       |--- 1:N --- DEPRECIATION_REPORTS
       |--- 1:N --- FORM_B_CERTIFICATES
```

### Table Summary (42 tables total)

| Group | Tables | Count |
|-------|--------|-------|
| **People & Access** | user_accounts, persons, owners, roles, permissions, role_permissions, user_roles | 7 |
| **Property** | strata_corporation, strata_lots, common_property, limited_common_property | 4 |
| **Governance** | meetings, meeting_attendees, agenda_items, minutes, motions, votes, resolutions, bylaws | 8 |
| **Maintenance** | maintenance_requests, work_orders, contractors, inspections | 4 |
| **Financial** | financial_accounts, budgets, transactions, strata_fees, fee_payments, special_levies, levy_payments, depreciation_reports | 8 |
| **Documents** | documents, document_categories, document_access_log | 3 |
| **Compliance** | insurance_policies, compliance_items, privacy_consents, privacy_settings, data_access_requests, data_retention_policies, form_b_certificates | 7 |
| **System** | audit_log | 1 |

### Key Design Decisions

1. **Persons vs. User Accounts separation**: Not every person in the system needs a login (former owners, contractors). Separating identity from authentication simplifies PIPA data retention and prevents orphaned auth records.

2. **Temporal ownership tracking**: The `owners` table uses `ownership_start` / `ownership_end` dates. Historical records ("who owned lot 5 when the 2022 levy was approved?") remain queryable without mutation.

3. **Unit entitlement as a first-class value**: BC strata votes are weighted by unit entitlement. Stored on the lot record and referenced in vote calculations.

4. **Soft deletes**: A `deleted_at` timestamp column on most tables allows recovery and audit continuity. Financial and governance records are never hard-deleted per statutory retention requirements.

5. **Audit trail via triggers**: A single `audit_log` table with PostgreSQL triggers captures all changes to critical tables (financial, governance, access control). Stores old/new values as JSONB, changed fields, performing user, timestamp, and IP address.

6. **`strata_corporation_id` on all major tables**: Even though this serves one strata corporation, including this foreign key costs nothing and makes future multi-tenancy possible without schema restructuring.

### Full-Text Search

PostgreSQL's native full-text search with `tsvector` columns and GIN indexes, supplemented by `pg_trgm` for fuzzy matching. No external search engine required.

- Weighted search: document titles weighted higher than descriptions, which are weighted higher than content
- Trigram similarity for handling typos ("deprecation report" finds "depreciation report")
- PDF text extraction at upload time using `pdftotext` for search indexing

### Document/File Storage

- **Metadata** in PostgreSQL `documents` table (title, category, dates, uploader, checksum)
- **Files** on local filesystem at `/data/strata-documents/{year}/{category}/`
- **Stored filename**: UUID-based on disk to prevent path traversal; original filename preserved in database
- **SHA-256 checksum** computed on upload for integrity verification
- **Off-site backup** to Backblaze B2 via rclone (see Section 11)

---

## 7. UI/UX Strategy

### Design Philosophy: "It Should Look Like a Website, Not an App"

The portal should feel like reading a well-organized binder of strata documents. Every design decision is tested against the question: "Would this feel natural on a printed page?"

The accessibility research identified that an 80-year-old has approximately 80% less contrast sensitivity than a 20-year-old. Motor control challenges make small targets and hover-dependent interactions unusable. Cognitive load increases with unfamiliar interface patterns. The UI must account for all of these realities.

### Visual Design Specifications

| Property | Value | Rationale |
|----------|-------|-----------|
| Base font size | 18px minimum (body text) | Readability for aging eyes; WCAG AAA compliant |
| Font family | System fonts: Georgia (body), Arial (headings) | Familiar, fast-loading, no web font dependency |
| Line height | 1.6-1.8 | Reduces visual crowding |
| Link color | Blue, underlined (#0000EE) | Universally recognized convention since 1993 |
| Visited link color | Purple (#551A8B) | Standard browser convention elderly users expect |
| Button size | Minimum 48x48px touch target | Motor skill accommodation (WCAG 2.1 AA) |
| Contrast ratio | Minimum 7:1 (WCAG AAA) | 80% contrast sensitivity loss at age 80 |
| Max content width | 800px, centered | Comfortable reading line length (WCAG 1.4.8) |
| Color palette | Navy blue / white / light gray | Calming, professional, high contrast |

### Navigation Pattern

**Horizontal top menu with 5-7 items, always visible:**

```
[Home]  [Documents]  [Meetings]  [Finances]  [Maintenance]  [My Unit]  [Council]
```

Design rules:
- No hamburger menus (invisible to many elderly users)
- No dropdown menus (hover-based dropdowns require motor control many elderly users lack)
- Always visible, always in the same position on every page
- Current page is clearly highlighted (bold + underline + different background color)
- "Council" link visible only to council members (role-based)

### Page Layout: Single Column, Top to Bottom

- No sidebars, no multi-column layouts, no card grids
- Content flows top to bottom like a printed document
- Clear headings (`<h1>`, `<h2>`, `<h3>`) create visual hierarchy
- Sections separated by generous whitespace
- Breadcrumb trail on every page (e.g., Home > Documents > Meeting Minutes > AGM 2025)

### The Home Page: Like a Newsletter

```
+------------------------------------------------------------------+
|  [Home]  [Documents]  [Meetings]  [Finances]  [Maintenance]       |
+------------------------------------------------------------------+
|                                                                    |
|  Salt Spring Island Strata Corporation                             |
|                                                                    |
|  Welcome, Margaret (Unit 4)                    [Log Out] [Print]   |
|                                                                    |
|  ----------------------------------------------------------------  |
|                                                                    |
|  Upcoming                                                          |
|                                                                    |
|  * Council Meeting -- March 15, 2026, 7:00 PM                     |
|    Common Room, Building A                                         |
|    [View Agenda]  [RSVP]                                           |
|                                                                    |
|  ----------------------------------------------------------------  |
|                                                                    |
|  Recent Updates                                                    |
|                                                                    |
|  * Feb 22 -- Maintenance Update: Kitchen faucet repair             |
|    scheduled for Unit 4 (Feb 25)                                   |
|                                                                    |
|  * Feb 20 -- New Document: 2025 Q4 Financial Statement             |
|    [View Document]                                                 |
|                                                                    |
|  * Feb 18 -- Meeting Minutes: January 2026 council meeting         |
|    [View Minutes]                                                  |
|                                                                    |
|  ----------------------------------------------------------------  |
|                                                                    |
|  Your Unit (Unit 4)                                                |
|                                                                    |
|  Monthly strata fee: $500.00                                       |
|  Next payment due: March 1, 2026                                   |
|  Open maintenance requests: 1                                      |
|                                                                    |
|  [Print This Page]                                                 |
|                                                                    |
+------------------------------------------------------------------+
|  Salt Spring Island Strata | Contact Council | Privacy Policy      |
+------------------------------------------------------------------+
```

### Forms: One Thing at a Time

- One form per page, clearly labeled
- Large input fields (minimum height 44px)
- Labels above fields, not beside them
- Submit buttons are large, clearly labeled ("Submit Request", not "Submit"), and use a distinct color
- Success/error messages appear at the top of the page in a clearly colored box
- No multi-step wizards; if a process has multiple steps, each step is a separate page with clear progress indication

### Accessibility Features (WCAG 2.1 AA Minimum, AAA Target)

- **Text resize**: A/A+/A++ button in the header; portal works at 200% browser zoom
- **High contrast mode**: Toggle available in header
- **Keyboard navigation**: All interactive elements reachable via Tab key; focus indicators visible
- **Screen reader compatibility**: Semantic HTML, ARIA labels, proper heading hierarchy
- **Skip navigation link**: Hidden link at top of page to jump to main content
- **No auto-play**: No carousels, animations, or content that moves unexpectedly
- **Error identification**: Form errors clearly described in text, not just color

### Print-First Design

Every page includes:
- "Print This Page" button (visible on screen, hidden in print output)
- CSS print stylesheet that produces clean, paper-friendly output
- PDF download option for key documents (meeting minutes, financial statements, bylaws)
- Generated PDFs formatted for letter-size (8.5" x 11") with proper headers and page numbers

### Email-First Communication

The portal pushes information to owners via email. The portal itself is a reference archive.

- Meeting notifications include the full agenda in the email body (not just a link)
- Financial summaries include key figures in the email
- Maintenance updates include the status change and description
- Emergency notices include full details and emergency contacts in the email

For the simplest interactions, owners can reply to an email rather than visiting the portal:
- RSVP to a meeting: Reply with "ATTENDING" or "NOT ATTENDING"
- This dramatically reduces portal visits for routine interactions

### Login Page

```
+--------------------------------------------------+
|                                                    |
|        Salt Spring Island Strata Portal            |
|                                                    |
|  +----------------------------------------------+ |
|  |                                                | |
|  |   Log In                                       | |
|  |                                                | |
|  |   Enter your email address and we will         | |
|  |   send you a link to log in. No password       | |
|  |   needed.                                      | |
|  |                                                | |
|  |   Email: [_______________________________]     | |
|  |                                                | |
|  |   [ Send Me a Login Link ]                     | |
|  |                                                | |
|  |   -----------------------------------------    | |
|  |   Prefer a password? Log in with password      | |
|  |                                                | |
|  +----------------------------------------------+ |
|                                                    |
|  Need help? Call David at (250) 555-0123           |
|                                                    |
+--------------------------------------------------+
```

---

## 8. Compliance Checklist

### BC Strata Property Act (SPA) Requirements

#### Document Management (SPA s.35)
- [ ] Store and categorize documents per Section 35 categories (10 top-level categories)
- [ ] Enforce retention periods: permanent, 6-year, 6-years-post-contract, 2-year
- [ ] Provide bylaws/rules within 1 week of request
- [ ] Provide all other records within 2 weeks of request
- [ ] Maximum copy charge: $0.25 per page
- [ ] No redaction of documents provided to owners (SPA requirement)
- [ ] Audit trail for all document access

#### Financial Management (SPA s.92-108)
- [ ] Track operating fund and CRF as separate accounts
- [ ] Validate minimum 10% CRF contribution in annual budgets
- [ ] Manage special levy creation, approval (3/4 vote), instalment scheduling, and collection
- [ ] Generate financial statements with required content (opening/current balances, expenditure details, comparative figures)
- [ ] Calculate strata fees by unit entitlement
- [ ] Track arrears and lien status per lot

#### Meeting Management (SPA s.40-48)
- [ ] Schedule AGMs within 2 months of fiscal year-end
- [ ] Enforce 14-day notice period for AGM/SGM (18 days accounting for deemed delivery)
- [ ] Enforce 28-day notice for winding-up resolutions
- [ ] Include all required content in meeting notices (date, time, location, agenda, resolutions with exact wording, financial statements for AGM, electronic participation instructions)
- [ ] Send notices to all required recipients (owners, mortgagees with Form F filings, tenants with assigned voting rights)
- [ ] Support electronic/hybrid meeting participation (no bylaw required since November 2022)
- [ ] Track quorum (1/3 of votes for 4+ lot stratas)
- [ ] Implement adjourned meeting workflow (SPA s.48: quorum not met -> same day next week -> those present constitute quorum)
- [ ] Record minutes with vote results; retain for 6 years
- [ ] Distribute council meeting minutes to owners within 2 weeks

#### Voting (SPA s.50-56)
- [ ] Support all four vote types: majority (>50% cast), 3/4 (>=75% cast), 80% (>=80% of ALL votes), unanimous (100% of ALL votes)
- [ ] Exclude abstentions from majority and 3/4 vote calculations
- [ ] Track in-person, electronic, and proxy votes
- [ ] Enforce one-week implementation hold for 3/4 resolutions passed with <50% of total votes (SPA s.50)
- [ ] Proxy form (Form G) generation and validation

#### Registers and Certificates (SPA s.35, s.59, s.115)
- [ ] Maintain strata roll: owner names, lot addresses, mailing addresses, contact info
- [ ] Generate Form B (Information Certificate) with all required fields including insurance summary
- [ ] Generate Form F (Certificate of Payment) with payment verification
- [ ] Track Form B/F request deadlines (7 days)
- [ ] Maximum fees: $35 for Form B (+$0.25/page copies), $15 for Form F

#### Insurance (SPA s.149-154)
- [ ] Track insurance policies: type, insurer, policy number, coverage limits, deductibles, expiry dates
- [ ] Property insurance at full replacement value (note: bare land stratas exempt from property insurance but not liability)
- [ ] Minimum $2M liability insurance
- [ ] Auto-populate insurance summary on Form B (required since April 1, 2023)
- [ ] Renewal deadline alerts

#### Depreciation and Electrical Planning Reports
- [ ] Store and display depreciation reports
- [ ] Track 5-year renewal cycle
- [ ] Compliance deadline: **July 1, 2027** for Salt Spring Island
- [ ] Store electrical planning reports
- [ ] EPR compliance deadline: **December 31, 2028** for Salt Spring Island

### BC PIPA Privacy Requirements
- [ ] Role-based access control with granular permissions
- [ ] Data stored in Canada (Canadian hosting provider)
- [ ] Encryption at rest (encrypted filesystem) and in transit (HTTPS/TLS)
- [ ] Audit logging for all access to personal information
- [ ] Consent management for electronic communications
- [ ] Privacy policy display and acknowledgment workflow
- [ ] Right of access: owners can view their own personal information
- [ ] Data minimisation: collect only what is necessary
- [ ] Anonymisation capability for former owners after retention period
- [ ] Breach notification workflow (notify affected individuals + OIPC if real risk of significant harm)
- [ ] Privacy officer designation

### Salt Spring Island / Islands Trust Specifics
- [ ] Support for remote/absent owner participation (electronic meetings critical)
- [ ] Salt Spring Island-specific compliance deadlines tracked
- [ ] Islands Trust governance context documented in portal (informational)
- [ ] CRD building inspection references available

---

## 9. Development Phases

### Phase 1: MVP (Core Portal) -- Estimated 8-10 weeks

**Goal:** A working portal that owners can log into, view documents, see meeting schedules, submit maintenance requests, and receive email notifications. Council can upload documents and manage basic content.

**Features:**
1. Django project setup with PostgreSQL, authentication (magic links + password fallback)
2. Document management: upload, categorize (10 categories), list, detail, download, basic search
3. Owner dashboard (home page) with recent updates and upcoming meetings
4. Meeting calendar: list view, detail pages, RSVP (attending/not attending)
5. Maintenance request submission (simple form: category, location, description, urgency, photo upload) and status tracking
6. Financial summary page (operating fund balance, CRF balance, budget summary -- manually entered by treasurer)
7. Strata roll management (owner directory for council; unit details for individual owners)
8. Email notifications: new document uploaded, meeting scheduled, maintenance status change
9. Role-based access control: Owner, Council Member, Admin
10. Print-friendly CSS on all pages
11. PDF generation for basic documents (meeting minutes, financial summary)
12. Django Admin customization for council content management
13. Compliance deadline dashboard (manual entry of key dates)

**Deliverables:**
- Deployed, accessible portal at a .ca domain
- Owner accounts created for all 12 owners
- Council admin accounts with elevated permissions
- Initial document upload of existing strata records (bylaws, recent minutes, financial statements, insurance certificates)
- User guide (one printed page, large text)

### Phase 2: Governance and Compliance -- Estimated 6-8 weeks

**Goal:** Full meeting management with legally compliant vote tracking, Form B/F generation, and compliance automation.

**Features:**
14. Meeting notice generation with automatic notice period calculation (14/28 days + deemed delivery)
15. Agenda builder with templates (AGM, SGM, Council) and required item enforcement
16. Minute-taking interface with motion recording (mover, seconder, vote type, result, counts)
17. Vote threshold calculator with correct calculations for all four vote types
18. Resolution lifecycle tracking (proposed -> on agenda -> voted -> passed/failed -> implementation hold if applicable -> implemented)
19. One-week implementation hold enforcement for 3/4 resolutions passed with <50% total votes
20. Quorum tracker with RSVP-based projection and adjourned meeting workflow
21. Action item tracking from meetings (description, assigned to, due date, status)
22. Form B generation (auto-assembled from stored data: bylaws, budget, insurance summary, depreciation report, fees, arrears)
23. Form F generation (payment verification from financial data)
24. Proxy form (Form G) upload and validation
25. Contractor database with insurance tracking and expiry alerts
26. Full-text search across documents and minutes (PostgreSQL tsvector + PDF content indexing)
27. Automated compliance deadline tracking with email alerts
28. Building-specific document and maintenance filtering

### Phase 3: Financial and Maintenance Depth -- Estimated 6-8 weeks

**Goal:** Deeper financial tracking, preventive maintenance scheduling, and CRF/depreciation report integration.

**Features:**
29. Detailed financial tracking: budget vs. actual by category, operating fund and CRF transactions
30. Strata fee tracking per lot with payment status and arrears
31. Special levy management: creation, per-lot calculation by unit entitlement, payment tracking
32. CRF balance dashboard with funding model tracking (actual vs. depreciation report recommended)
33. Preventive maintenance scheduler with seasonal templates (Salt Spring Island climate)
34. Work order system linking maintenance requests to contractors with cost tracking
35. Asset register (basic): major common property assets with condition ratings and maintenance history
36. Inspection scheduling and tracking with deficiency-to-work-order workflow
37. Depreciation report integration: line items linked to asset register, funding gap analysis
38. Budget vs. actual reporting with variance analysis by category and building
39. Bylaw enforcement workflow (complaint, notice, hearing, decision, fine tracking)
40. Emergency contact page (prominent, large text, printable card)
41. Reply-by-email for RSVP (parse simple keyword replies)
42. Calendar export (.ics files)

### Phase 4: Polish and Enhancements (Ongoing)

**Features as time and need allow:**
- Electronic voting during meetings (real-time)
- CRT dispute tracking
- Online strata fee payment integration
- Automated document retention period alerts
- AI-assisted minute transcription from meeting recordings
- Owner requisition workflow (20% petition for SGM or agenda items)
- Family member/caretaker notification forwarding
- Historical document digitization tools (OCR for scanned paper records)

---

## 10. Security Considerations

### Authentication

| Measure | Implementation |
|---------|----------------|
| **Primary login** | Magic links via django-sesame: user enters email, receives a time-limited (15 min), single-use login link |
| **Fallback login** | Traditional email/password (Django built-in auth) for users who prefer it |
| **Session duration** | 30 days with secure, httponly cookies; automatic logout after 30 days of inactivity |
| **Rate limiting** | Maximum 3 magic link requests per email per hour |
| **Password hashing** | Django default: PBKDF2 with SHA-256 (Argon2 available as upgrade) |
| **Optional 2FA** | TOTP-based two-factor auth recommended for treasurer and president roles |

### Authorization

- Django's built-in permission system extended with custom roles
- Application-layer permission checks on every view: `has_permission(user, resource, action)`
- PostgreSQL Row-Level Security as defence-in-depth for sensitive tables (financial transactions, privacy consents)
- Council members cannot access other owners' personal financial details except in aggregate
- Owners see only their own unit details, plus all common strata records

### Data Protection

| Measure | Implementation |
|---------|----------------|
| **Encryption in transit** | HTTPS/TLS enforced on all traffic; HSTS header |
| **Encryption at rest** | Encrypted filesystem (LUKS) on the VPS; PostgreSQL on encrypted volume |
| **Data residency** | All data stored in Canada (Canadian hosting provider; Backblaze B2 supports Canadian region) |
| **Backup encryption** | Off-site backups encrypted before transmission |
| **Input validation** | Django's built-in form validation; parameterised queries via ORM (no SQL injection) |
| **XSS prevention** | Django templates auto-escape all variables by default |
| **CSRF protection** | Django's built-in CSRF middleware on all forms |
| **File upload security** | MIME type validation; UUID-based filenames on disk; no direct URL access to uploads |
| **Secure headers** | Content-Security-Policy, X-Content-Type-Options, X-Frame-Options via Django middleware |

### Audit Trail

- All changes to financial records, governance records, and access control logged to `audit_log` table
- Captures: table name, record ID, action (INSERT/UPDATE/DELETE), old values, new values, changed fields, performing user, timestamp, IP address
- Audit logs retained for minimum 6 years (per SPA record-keeping requirements)
- Document access logged: who viewed/downloaded which document, when

### Security Maintenance

- Subscribe to Django security announcement mailing list
- Apply Django security patches within 48 hours of release
- Quarterly: review and rotate any API keys (email service)
- Annually: review user accounts, remove access for former owners/council members

---

## 11. Hosting and Deployment

### Recommended Hosting: DigitalOcean Droplet (or Hetzner VPS)

For a 12-user system on Salt Spring Island, the hosting requirements are minimal:

| Requirement | Specification |
|-------------|---------------|
| CPU | 1 vCPU (shared is fine) |
| RAM | 2 GB (Django + PostgreSQL + OS) |
| Storage | 25 GB SSD (database + documents + OS) |
| Bandwidth | < 1 GB/month |
| Location | Toronto, Canada (Canadian data residency for PIPA) |

### Cost Estimate

| Component | Monthly | Annual |
|-----------|---------|--------|
| VPS (DigitalOcean Droplet, 2 GB) | $12 USD | $144 USD |
| Domain name (.ca) | -- | $15 CAD |
| Transactional email (Postmark) | $0 (< 100 emails/month on free tier) | $0 |
| SSL certificate (Let's Encrypt) | Free | $0 |
| Off-site backup (Backblaze B2, 10 GB) | $0.05 | $0.60 |
| **Total** | **~$12 USD/month** | **~$160 USD/year (~$215 CAD)** |

This is approximately **$18 CAD per unit owner per year**.

### Why DigitalOcean / Hetzner Over Fly.io or Railway

The traditional UI research recommended Fly.io ($3-5/month). While cheaper, a standard VPS is recommended because:

1. **Full control**: The strata owns the server. No vendor lock-in to a PaaS platform.
2. **PostgreSQL included**: Run PostgreSQL on the same server (no separate managed database cost).
3. **Simpler deployment model**: SSH + git pull + restart. No Dockerfile required (though Docker is fine too).
4. **Familiar to IT volunteers**: A VPS with SSH access is understandable to any technical person. PaaS platforms have learning curves.
5. **Persistent filesystem**: Documents stored directly on the server's filesystem without needing volume mounts or object storage.

### Deployment Process

```bash
# Initial setup (one-time)
ssh root@portal.saltspringstrata.ca
apt update && apt install python3 python3-venv postgresql nginx certbot
# ... (standard Django deployment with gunicorn + nginx/Caddy)

# Subsequent deployments
ssh deploy@portal.saltspringstrata.ca
cd /opt/strata-portal
git pull origin main
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py collectstatic --noinput
sudo systemctl restart strata-portal
```

### Backup Strategy

| Component | Method | Frequency | Retention |
|-----------|--------|-----------|-----------|
| PostgreSQL database | `pg_dump` compressed | Daily at 02:00 | 30 daily, 12 monthly, 7 yearly |
| Document files | `rsync` to backup directory | Daily at 02:30 | Mirror (all files preserved) |
| Off-site replication | `rclone` sync to Backblaze B2 | Daily at 03:00 | Same as local |
| Full system snapshot | DigitalOcean snapshot | Weekly | 4 snapshots |

Automated via cron. Email alert to admin on failure.

**Recovery time estimate**: 1-2 hours for a complete rebuild from off-site backups on a new VPS.

**Backup verification**: Monthly restore to test instance; quarterly full disaster recovery drill.

---

## 12. Maintenance and Support

### Ongoing Maintenance Tasks

| Task | Frequency | Estimated Time | Responsible |
|------|-----------|----------------|-------------|
| Check for Django security updates | Monthly | 15 minutes | Admin / Developer |
| Apply security patches | As released | 30 minutes | Admin / Developer |
| Review backup logs | Weekly | 5 minutes | Admin |
| Backup verification (restore test) | Monthly | 30 minutes | Admin |
| Full disaster recovery drill | Quarterly | 2 hours | Admin |
| Review user accounts (add/remove owners) | As needed | 15 minutes | Council Admin |
| Renew domain name and review SSL | Annually | 15 minutes | Admin |
| Review and update compliance deadlines | Quarterly | 30 minutes | Secretary |
| Upload new documents (minutes, financials) | After each meeting | 30 minutes | Secretary |
| Database vacuum and optimization | Monthly (automated) | 0 (cron job) | Automated |

### The "$0 Maintenance Month" Goal

For most months, this portal requires zero active maintenance:
- No npm audit warnings to chase
- No build pipeline failures
- No frontend framework deprecation warnings
- Django LTS receives security patches for 3+ years without code changes
- Static content does not break
- Email delivery is handled by Postmark
- Hosting platform handles OS-level updates and SSL certificate renewal (with Let's Encrypt auto-renewal)

### Support Model

1. **Self-service**: One-page user guide (printed, mailed to all owners) covering login, navigation, and common tasks
2. **Council help desk**: Designated council member available by phone for owners who need help accessing the portal
3. **Technical support**: Identified local developer or IT contact for system issues (estimated 2-4 hours/year)
4. **Emergency contact**: Phone number displayed prominently on every page and in the user guide

### Knowledge Transfer

Critical for long-term sustainability:
- All deployment procedures documented in a `DEPLOYMENT.md` file in the repository
- Database schema and architecture documented in `ARCHITECTURE.md`
- Admin guide for common council tasks (uploading documents, managing users, generating forms)
- All code in a Git repository with clear commit messages
- No single point of failure: at least 2 people should have admin access and deployment knowledge

---

## 13. Risk Register

| # | Risk | Likelihood | Impact | Mitigation |
|---|------|-----------|--------|------------|
| 1 | **Council members cannot use the admin interface** | Medium | High | Simplify Django Admin with custom views; provide printed admin guide; schedule training session; designate one tech-savvy council member as primary admin |
| 2 | **Owners do not adopt the portal** | Medium | Medium | Email-first design means owners get value even if they never log in; start with email notifications + document archive; do not require portal use for anything that can be done by email or phone |
| 3 | **Original developer becomes unavailable** | Medium | High | Django is mainstream (easy to find developers); code is well-documented; simple architecture (no exotic dependencies); deployment documented; Git repository accessible to multiple people |
| 4 | **Data loss (server failure, corruption)** | Low | Critical | Daily automated backups to off-site storage (Backblaze B2); monthly backup verification; quarterly disaster recovery drill; VPS provider snapshots as additional layer |
| 5 | **Security breach / unauthorized access** | Low | Critical | Magic link auth (no passwords to steal); HTTPS enforced; role-based access control; audit logging; data encrypted at rest and in transit; Canadian data residency; minimal attack surface (no public API, no JavaScript framework) |
| 6 | **PIPA privacy complaint** | Low | High | Consent management built in; access logging for all personal information; privacy officer designated; redaction capability for shared documents; data retention policies automated; breach notification workflow in place |
| 7 | **Portal becomes unmaintained ("digital rot")** | Medium | High | Django LTS with 3+ year support; only 7 Python dependencies; no build step; no frontend framework to become obsolete; hosting cost is trivial ($18/owner/year); documentation for handoff |
| 8 | **Salt Spring Island internet outage** | Low | Low | Portal is a convenience layer, not a critical system; all legally required actions (meetings, voting, notices) can still be performed in person/by mail; email notifications serve as offline record; owners can print documents proactively |
| 9 | **Scope creep during development** | High | Medium | This plan clearly defines MVP (Phase 1) as the minimum viable product; features are strictly prioritized; resist adding features before MVP is complete and adopted |
| 10 | **Legal compliance gap** | Low | High | Compliance checklist (Section 8) verified against the Strata Property Act and Regulation; consult a BC strata lawyer before launch for legal sign-off on portal capabilities; CHOA and VISOA resources referenced throughout |
| 11 | **Contractor availability for ongoing maintenance** | Medium | Medium | Simple tech stack (Python/Django) has a large developer pool; document everything; architecture is simple enough for a competent generalist developer to maintain |
| 12 | **Depreciation report deadline (July 1, 2027)** | N/A | High | Portal tracks this deadline; alert council 12 months, 6 months, and 3 months in advance; not a portal risk per se, but the portal must surface this compliance requirement clearly |

---

## 14. Estimated Effort

### Phase 1: MVP (Core Portal)

| Component | Estimated Effort |
|-----------|-----------------|
| Project setup (Django, PostgreSQL, hosting, domain, email service) | 1 week |
| Authentication (magic links, sessions, roles) | 1 week |
| Document management (upload, categorize, version, list, detail, download) | 2 weeks |
| Owner dashboard and navigation | 1 week |
| Meeting calendar (list, detail, RSVP) | 1 week |
| Maintenance requests (submit, track, status updates) | 1 week |
| Financial summary page | 0.5 weeks |
| Email notifications | 1 week |
| Print stylesheets and PDF generation | 0.5 weeks |
| Django Admin customization for council | 1 week |
| Compliance dashboard (manual) | 0.5 weeks |
| Testing, bug fixing, accessibility audit | 1.5 weeks |
| Data migration (existing documents, owner records) | 1 week |
| **Phase 1 Total** | **~12 weeks** |

### Phase 2: Governance and Compliance

| Component | Estimated Effort |
|-----------|-----------------|
| Meeting notice generation with legal period calculations | 1 week |
| Agenda builder with templates | 1 week |
| Minute-taking interface with motion/vote recording | 1.5 weeks |
| Vote threshold calculator (all four types) | 1 week |
| Resolution lifecycle tracking + one-week hold | 0.5 weeks |
| Quorum tracker and adjourned meeting workflow | 0.5 weeks |
| Action item tracking | 0.5 weeks |
| Form B and Form F generation | 1.5 weeks |
| Proxy management | 0.5 weeks |
| Contractor database with insurance tracking | 1 week |
| Full-text search (PostgreSQL FTS + PDF indexing) | 1 week |
| Automated compliance alerts | 0.5 weeks |
| Testing and refinement | 1 week |
| **Phase 2 Total** | **~11 weeks** |

### Phase 3: Financial and Maintenance Depth

| Component | Estimated Effort |
|-----------|-----------------|
| Detailed financial tracking (budget vs. actual, transactions) | 2 weeks |
| Strata fee tracking and special levy management | 1.5 weeks |
| CRF dashboard with funding model tracking | 1 week |
| Preventive maintenance scheduler | 1 week |
| Work order system with contractor linkage | 1 week |
| Basic asset register | 1 week |
| Inspection scheduling | 0.5 weeks |
| Depreciation report integration | 0.5 weeks |
| Bylaw enforcement workflow | 1 week |
| Emergency contact page and reply-by-email | 0.5 weeks |
| Calendar export | 0.5 weeks |
| Testing and refinement | 1 week |
| **Phase 3 Total** | **~12 weeks** |

### Total Estimated Effort

| Phase | Duration | Cumulative |
|-------|----------|------------|
| Phase 1 (MVP) | 12 weeks | 12 weeks |
| Phase 2 (Governance) | 11 weeks | 23 weeks |
| Phase 3 (Financial/Maintenance) | 12 weeks | 35 weeks |

**Total: approximately 35 weeks (8-9 months) for a single developer working full-time**, or proportionally longer for part-time work.

**Recommendation:** Launch Phase 1 as quickly as possible (target 10-12 weeks). Let owners and council use it for 1-2 months before starting Phase 2. Real user feedback will reprioritize Phase 2 and 3 features better than any plan can.

---

## Appendix A: Glossary

| Term | Definition |
|------|-----------|
| AGM | Annual General Meeting -- must be held yearly, within 2 months of fiscal year-end |
| CRD | Capital Regional District -- regional government that includes Salt Spring Island |
| CRF | Contingency Reserve Fund -- strata's savings fund for major repairs/replacements (minimum 10% of operating budget annually) |
| CRT | Civil Resolution Tribunal -- mandatory dispute resolution body for most strata disputes in BC |
| EPR | Electrical Planning Report -- new mandatory report for stratas with 5+ lots (Salt Spring Island deadline: December 31, 2028) |
| Form B | Information Certificate -- disclosure document required within 7 days of request (max fee: $35 + $0.25/page) |
| Form F | Certificate of Payment -- confirms owner has paid all amounts owing (required for property transfers; max fee: $15) |
| Form G | Proxy Form -- prescribed form for proxy voting appointments |
| HTMX | A 14KB JavaScript library for progressive enhancement; adds dynamic behavior to HTML without a framework |
| LTO | Land Title Office -- where strata plans and bylaw amendments are filed |
| OIPC | Office of the Information and Privacy Commissioner -- BC's privacy oversight body |
| PIPA | Personal Information Protection Act -- BC's private-sector privacy law that applies to strata corporations |
| SPA | Strata Property Act (SBC 1998, c. 43) -- the primary legislation governing strata corporations in BC |
| WCAG | Web Content Accessibility Guidelines -- W3C standard for web accessibility (target: AA minimum, AAA preferred) |

---

## Appendix B: Key Compliance Deadlines for Salt Spring Island

| Deadline | Obligation | Status |
|----------|-----------|--------|
| **Annually** | Hold AGM within 2 months of fiscal year-end | Recurring |
| **Annually** | Approve budget with minimum 10% CRF contribution | Recurring |
| **Annually** | Review and renew insurance (minimum $2M liability) | Recurring |
| **Within 7 days** | Provide Form B on request | On-demand |
| **Within 1 week** | Provide bylaws/rules on request | On-demand |
| **Within 1 week** | Provide Form F when amounts clear | On-demand |
| **Within 2 weeks** | Provide all other records on request | On-demand |
| **Within 2 weeks** | Distribute council meeting minutes to owners | Per meeting |
| **14+ days before** | Send AGM/SGM notice (18 days accounting for deemed delivery) | Per meeting |
| **28 days of demand** | Call SGM after valid owner demand (20% of votes) | On-demand |
| **July 1, 2027** | Obtain depreciation report | One-time, then every 5 years |
| **December 31, 2028** | Obtain electrical planning report | One-time |

---

*This project plan was synthesized from 8 specialist research reports covering BC strata law compliance, document management, maintenance and facilities, meetings and governance, UI/UX accessibility, modern PWA approaches, simple traditional web approaches, and database architecture. All recommendations have been filtered through the primary design constraint: simplicity and usability for owners aged 60-80 on Salt Spring Island, BC.*
