# Research Report: Simple Traditional Web Approach for Strata Portal

## Target Audience Profile

- **Users**: 12 strata unit owners on Salt Spring Island, BC, Canada
- **Age Range**: 60-80 years old
- **Technical Proficiency**: Variable; assume low-to-moderate comfort with technology
- **Primary Devices**: Likely desktop/laptop computers; some tablet and smartphone use
- **Key Need**: Access strata documents, meeting minutes, financial reports, maintenance requests

---

## 1. The Case for Server-Rendered HTML with Minimal JavaScript

### Why Server-Side Rendering Wins for This Project

Server-rendered HTML is the original architecture of the web, and it remains the most reliable, accessible, and maintainable approach for small community applications. Every page is a complete HTML document generated on the server. The browser does what it was designed to do: display HTML.

**Core Advantages:**

- **Universal compatibility**: Works on every browser, every device, every screen reader, without polyfills or transpilation
- **No JavaScript dependency**: Pages load and function even if JavaScript fails or is disabled
- **Predictable behavior**: Click a link, get a page. Submit a form, get a response. No loading spinners, no client-side routing bugs, no state management
- **SEO and shareability**: Every page has a URL that can be bookmarked, printed, or emailed
- **Faster perceived performance for 12 users**: A server-rendered page for 12 users will respond in under 100ms; there is no performance reason to add client-side complexity

### HTMX for Progressive Enhancement

HTMX (14KB, no build step required) can be added selectively to provide small quality-of-life improvements without a JavaScript framework:

- **Inline form submission**: Submit a maintenance request form without a full page reload
- **Partial page updates**: Update a single table row when a vote is cast
- **Lazy loading**: Load a long financial report section only when the user scrolls to it

**Critical constraint**: HTMX should be used as progressive enhancement only. Every interaction must work without it. If HTMX fails to load, the form still submits via standard HTML POST. This is achieved by using standard `<form>` elements with `action` attributes, then layering HTMX attributes on top.

```html
<!-- Works without JavaScript, enhanced with HTMX -->
<form action="/maintenance/request/" method="POST"
      hx-post="/maintenance/request/"
      hx-target="#request-list"
      hx-swap="afterbegin">
  <label for="description">Describe the issue:</label>
  <textarea id="description" name="description" rows="4"></textarea>
  <button type="submit">Submit Request</button>
</form>
```

### What to Avoid

- **No React, Vue, Angular, or Svelte**: These frameworks are designed for complex, interactive applications with hundreds of components. A 12-user strata portal has perhaps 15-20 pages total.
- **No API-first architecture**: There is no mobile app, no third-party integration, no reason to build a JSON API. The server renders HTML directly.
- **No client-side routing**: The browser's built-in navigation (back button, bookmarks, link sharing) works perfectly and is understood by all users.
- **No build step**: No Webpack, Vite, or bundler. HTML templates, a CSS file, and optionally a `<script>` tag for HTMX. That is the entire frontend.

---

## 2. Simple, Familiar UI Patterns

### Design Philosophy: "It Should Look Like a Website"

The portal should look like a simple, well-organized website -- not a "web application." Users in the 60-80 age range are familiar with websites. They read news sites, check weather, look up recipes. They are not familiar with dashboards, sidebars, drag-and-drop interfaces, or notification bells.

### Concrete UI Patterns

**Navigation: Horizontal top menu with 5-7 items maximum**
```
[Home]  [Documents]  [Meetings]  [Finances]  [Maintenance]  [My Unit]
```
- No hamburger menus (these are invisible to many elderly users)
- No dropdown menus (motor-skill challenges make hover-based dropdowns difficult)
- Always visible, always in the same position
- Current page is clearly highlighted (bold + underline + different background color)

**Page Layout: Single column, top to bottom**
- No sidebars, no multi-column layouts, no card grids
- Content flows top to bottom like a document
- Clear headings (`<h1>`, `<h2>`, `<h3>`) create a visual hierarchy
- Each section is separated by a horizontal rule or generous whitespace

**Content Presentation: Tables and lists**
- Financial data in simple HTML `<table>` elements with proper headers
- Meeting agendas and minutes as ordered lists
- Document libraries as simple linked lists with dates
- Maintenance requests as a plain table with status column

**Forms: One thing at a time**
- One form per page, clearly labeled
- Large input fields (minimum height 44px)
- Labels above fields, not beside them (easier to read, works on all screen sizes)
- Submit buttons are large, clearly labeled ("Submit Request", not "Submit"), and have a distinct color
- Success/error messages appear at the top of the page, in a clearly colored box

### Visual Design Specifications

| Property | Value | Rationale |
|---|---|---|
| Base font size | 18px minimum | Readability for aging eyes |
| Font family | System fonts (Georgia, Arial) | Familiar, fast loading |
| Line height | 1.6-1.8 | Reduces visual crowding |
| Link color | Blue, underlined | Universally recognized convention |
| Visited link color | Purple | Standard browser convention |
| Button size | Minimum 48x48px touch target | Motor skill accommodation |
| Contrast ratio | Minimum 7:1 (WCAG AAA) | Many users have reduced contrast sensitivity |
| Max content width | 800px, centered | Comfortable reading line length |
| Color palette | Blue/white/light gray | Calming, professional, high contrast |

### Page Templates (5-7 core templates cover the entire application)

1. **Home/Dashboard**: Welcome message, 3-5 recent items, quick links
2. **List Page**: Table or list of items (documents, meetings, requests)
3. **Detail Page**: Single item view (one document, one meeting's minutes)
4. **Form Page**: Single form for data entry
5. **Profile Page**: User's own information and unit details
6. **Print Layout**: Optimized for paper output

---

## 3. Email as the Primary Notification and Interaction Channel

### The Email-First Philosophy

For a 12-person strata with owners aged 60-80, email is the most reliable communication channel. Every owner already checks email. Not every owner will remember to check a portal. The portal should push information to owners via email, and the portal itself should be a reference archive.

### Email-Driven Workflows

**Meeting Notifications:**
```
Subject: Strata Meeting -- March 15, 2026 at 7:00 PM

Dear Unit 4 Owner,

A strata council meeting has been scheduled:

  Date: Saturday, March 15, 2026
  Time: 7:00 PM Pacific
  Location: Common Room, Building A

AGENDA:
1. Call to order
2. Approval of previous minutes
3. Landscaping contract renewal
4. Roof inspection report
5. New business
6. Adjournment

The full agenda and supporting documents are available at:
https://saltspringstrata.example.com/meetings/2026-03-15/

If you have items for the agenda, reply to this email
or contact the strata council by March 10.

-- Salt Spring Strata Portal
```

**Key principle**: The email contains all the essential information. The link to the portal is supplementary, not required. An owner who only reads email still gets 90% of the value.

### Email Interaction Patterns

| Event | Email Content | Portal Role |
|---|---|---|
| New meeting scheduled | Full agenda + date/time/location | Archive of all meetings |
| Meeting minutes posted | Summary + link to full minutes | Full minutes + attachments |
| Financial report ready | Key figures + link to full report | Full report + historical data |
| Maintenance update | Status change + description | Full request history |
| Document uploaded | Document name + description + link | Document library |
| Vote required | Question + voting link | Vote tallying |
| Emergency notice | Full details + contact info | Archive only |

### Reply-by-Email for Simple Actions

For the simplest interactions, owners should be able to reply to an email rather than visiting the portal:

- **Vote on a resolution**: Reply with "YES" or "NO" (parsed by the system)
- **RSVP to a meeting**: Reply with "ATTENDING" or "NOT ATTENDING"
- **Add agenda item**: Reply with the item text

This dramatically reduces the need for elderly users to navigate the portal for routine interactions. The system can parse these simple keyword replies using straightforward string matching.

### Email Delivery Implementation

- **Django's built-in email framework** with SMTP backend
- **Transactional email service**: Postmark, Mailgun, or Amazon SES (all under $1/month for 12 users)
- **Plain text + HTML multipart emails**: HTML for readability, plain text as fallback
- **Weekly digest option**: For owners who prefer fewer emails, a single weekly summary

---

## 4. Static Page Generation Where Possible

### What Can Be Static

Many strata portal pages change infrequently and can be pre-generated as static HTML files:

- **Strata bylaws and rules**: Changes once every few years
- **Contact information**: Changes rarely
- **Building information**: Floor plans, amenity descriptions, parking maps
- **Historical meeting minutes**: Once posted, these never change
- **Annual financial statements**: Once finalized, these never change
- **FAQ / How-to guides**: "How to submit a maintenance request"

### Implementation with Django

Django can generate static pages using several approaches:

1. **WhiteNoise for static files**: Serves pre-collected static assets (CSS, images, compiled PDFs) directly from the Django application without needing nginx or a CDN. For 12 users, this is more than sufficient.

2. **Template caching**: Django's template fragment caching can cache rendered HTML for pages that change infrequently:
```python
{% load cache %}
{% cache 86400 bylaws_content %}
  <!-- Bylaws HTML rendered once per day -->
{% endcache %}
```

3. **Management command for static generation**: A custom Django management command can render certain templates to flat HTML files that are served directly:
```python
# management/commands/generate_static.py
class Command(BaseCommand):
    def handle(self, *args, **options):
        bylaws = Bylaw.objects.all()
        html = render_to_string('static_pages/bylaws.html', {'bylaws': bylaws})
        Path('static_generated/bylaws.html').write_text(html)
```

### What Must Be Dynamic

- **Maintenance request submission and status**
- **Meeting RSVP / voting**
- **Financial reports** (current year, owner-specific assessments)
- **User login and profile**
- **Admin/council content management**

The ratio is roughly 60% static content, 40% dynamic -- meaning the majority of the portal is essentially a document archive that rarely changes.

---

## 5. Simple Authentication: Magic Links for Elderly Users

### Why Magic Links Are Ideal for This User Base

Magic link authentication eliminates the single biggest barrier for elderly users: passwords. Users in the 60-80 age range frequently:

- Forget passwords
- Write passwords on sticky notes (security risk)
- Get locked out and cannot navigate password reset flows
- Confuse passwords between different sites
- Struggle with password complexity requirements

**Magic link flow:**
1. User visits the portal and enters their email address
2. System sends an email with a unique, time-limited login link
3. User clicks the link in their email and is logged in
4. Session lasts for 30 days (configurable), so they rarely need to re-authenticate

### Implementation Details

```python
# Simplified magic link flow
def request_login(request):
    email = request.POST['email']
    owner = Owner.objects.get(email=email)
    token = create_login_token(owner, expires_in=timedelta(minutes=15))
    send_mail(
        subject="Your Login Link -- Salt Spring Strata Portal",
        message=f"Click here to log in:\n\nhttps://portal.example.com/login/{token}/\n\nThis link expires in 15 minutes.",
        from_email="portal@example.com",
        recipient_list=[email],
    )
    return render(request, 'auth/check_email.html')

def verify_login(request, token):
    owner = validate_token(token)  # Returns None if expired/invalid
    if owner:
        login(request, owner.user)
        return redirect('home')
    return render(request, 'auth/link_expired.html')
```

### Security Considerations

- **Token expiry**: 15 minutes (short enough to prevent forwarding risk)
- **Single-use tokens**: Invalidated after first click
- **Rate limiting**: Maximum 3 login requests per email per hour
- **Session duration**: 30 days with secure, httponly cookies
- **HTTPS only**: All traffic encrypted (enforced at hosting level)

### Fallback: Password Option

While magic links should be the default and prominently featured login method, a traditional email/password option should exist as a fallback for:
- Owners who are uncomfortable with magic links
- Situations where email delivery is delayed
- The strata council admin who may log in more frequently

### The Login Page

```
+--------------------------------------------------+
|                                                    |
|        Salt Spring Strata Portal                   |
|        [Strata logo/building image]                |
|                                                    |
|  ┌──────────────────────────────────────────┐     |
|  │                                           │     |
|  │   Log In                                  │     |
|  │                                           │     |
|  │   Enter your email address and we will    │     |
|  │   send you a link to log in. No password  │     |
|  │   needed.                                 │     |
|  │                                           │     |
|  │   Email: [_________________________]      │     |
|  │                                           │     |
|  │   [ Send Me a Login Link ]                │     |
|  │                                           │     |
|  │   ─────────────────────────────────────   │     |
|  │   Prefer a password? Log in with password │     |
|  │                                           │     |
|  └──────────────────────────────────────────┘     |
|                                                    |
+--------------------------------------------------+
```

---

## 6. Why Simpler Tech Stacks Have Lower Maintenance Burden

### The Maintenance Reality for a Small Community

This strata portal will likely be maintained by:
- A volunteer council member with some technical interest, OR
- A local developer/IT person hired part-time, OR
- Occasional contracted maintenance

None of these scenarios support a complex tech stack. The maintenance burden of the technology must be near zero.

### Complexity Comparison

| Aspect | Modern SPA (React + API) | Traditional Server (Django + HTMX) |
|---|---|---|
| **Dependencies to update** | 200+ npm packages, Python packages, build tools | 10-15 Python packages |
| **Build pipeline** | Webpack/Vite config, transpilation, bundling | None (no build step) |
| **Deployment** | Build frontend, deploy backend, configure CDN | Deploy one application |
| **Database migrations** | Backend ORM | Backend ORM (same) |
| **Security patches** | Frontend + backend + build tools | Backend only |
| **Breaking changes** | React major versions, build tool changes, API versioning | Django LTS (supported 3+ years) |
| **Required knowledge** | JavaScript, React, CSS-in-JS, REST/GraphQL, Python, SQL | Python, HTML, CSS, SQL |
| **Error debugging** | Browser console + network tab + server logs | Server logs only |
| **Monitoring** | Frontend error tracking + API monitoring + server monitoring | Server monitoring only |
| **Bus factor** | Need frontend + backend skills | One generalist developer |

### Django LTS: The Maintenance Advantage

Django offers Long-Term Support (LTS) releases with 3+ years of security updates. A Django LTS version deployed today will receive security patches until at least 2029 without requiring code changes. This means:

- Deploy once, maintain minimally for years
- Security patches are `pip install --upgrade django` -- no code changes
- The Django admin provides a built-in content management interface for council members
- Django's ORM handles database migrations automatically

### The "$0 Maintenance Month" Goal

For most months, this portal requires zero maintenance:
- No npm audit warnings to chase
- No build pipeline failures
- No frontend framework deprecation warnings
- No API version mismatches
- Static content does not break
- Email delivery is handled by a third-party service
- Hosting platform handles OS updates and SSL certificates

The only regular maintenance tasks are:
1. Quarterly: Check for Django security updates (15 minutes)
2. Annually: Review and renew domain name and SSL certificate
3. As needed: Database backups (automated)

---

## 7. Table/List-Based Layouts That Feel Familiar

### Why Tables and Lists Work for This Audience

Owners aged 60-80 have spent decades reading:
- Spreadsheets and financial statements
- Printed meeting agendas and minutes
- Physical filing cabinets organized by category and date
- Newspaper-style layouts with clear headings and columns

Tables and lists map directly to these mental models.

### Concrete Layout Examples

**Document Library (Table Layout)**
```
Documents
═══════════════════════════════════════════════════════════

Category        Document Name                  Date        Download
─────────────────────────────────────────────────────────────────────
Bylaws          Strata Bylaws (Amended)        2024-06-15  [PDF]
Bylaws          Parking Rules                  2023-01-10  [PDF]
Financial       2025 Annual Budget             2025-01-20  [PDF]
Financial       2025 Q3 Financial Statement    2025-10-05  [PDF]
Insurance       Current Insurance Certificate  2025-04-01  [PDF]
Insurance       Claims History 2020-2025       2025-03-15  [PDF]
Minutes         Council Meeting Jan 2026       2026-01-18  [PDF]
Minutes         AGM November 2025              2025-11-22  [PDF]
```

**Maintenance Requests (Table Layout)**
```
Maintenance Requests
═══════════════════════════════════════════════════════════

#    Date        Unit   Issue                    Status      Updated
─────────────────────────────────────────────────────────────────────
12   2026-02-20  4      Leaking faucet, kitchen  In Progress Feb 22
11   2026-02-15  7      Hallway light out        Completed   Feb 16
10   2026-02-01  2      Parking lot pothole      Scheduled   Feb 10
 9   2026-01-28  4      Smoke detector beeping   Completed   Jan 29
```

**Meeting Agenda (List Layout)**
```
Council Meeting -- March 15, 2026
═══════════════════════════════════════════════════════════

Location: Common Room, Building A
Time: 7:00 PM Pacific

AGENDA

1. Call to Order
2. Approval of Minutes -- January 18, 2026 Meeting
   [View Previous Minutes]
3. Financial Report -- Q4 2025
   [View Financial Report]
4. Landscaping Contract Renewal
   - Current contract expires April 30
   - Three bids received (see attached)
   [View Bid Comparison]
5. Roof Inspection Report
   - Inspector: Island Roofing Co.
   - Inspection date: February 28, 2026
   [View Inspection Report]
6. New Business
7. Adjournment

RSVP: [ I Will Attend ] [ I Cannot Attend ]
```

**Financial Summary (Table Layout)**
```
2025 Annual Financial Summary
═══════════════════════════════════════════════════════════

INCOME
                                    Budget      Actual      Variance
─────────────────────────────────────────────────────────────────────
Strata fees (12 units)             $72,000     $72,000     $0
Special levy -- roof fund           $12,000     $12,000     $0
Interest income                     $200        $245        +$45
─────────────────────────────────────────────────────────────────────
Total Income                       $84,200     $84,245     +$45

EXPENSES
                                    Budget      Actual      Variance
─────────────────────────────────────────────────────────────────────
Insurance                          $18,000     $18,500     -$500
Landscaping                        $8,400      $8,400      $0
Common area maintenance            $6,000      $5,230      +$770
Utilities (common areas)           $4,800      $5,100      -$300
Property management fee            $7,200      $7,200      $0
Contingency reserve contribution   $24,000     $24,000     $0
─────────────────────────────────────────────────────────────────────
Total Expenses                     $68,400     $68,430     -$30

NET SURPLUS                        $15,800     $15,815     +$15
```

### HTML Implementation

Tables use proper semantic HTML with `<thead>`, `<tbody>`, `<th scope="col">`, and `<caption>` elements for accessibility:

```html
<table>
  <caption>2025 Annual Financial Summary -- Income</caption>
  <thead>
    <tr>
      <th scope="col">Category</th>
      <th scope="col">Budget</th>
      <th scope="col">Actual</th>
      <th scope="col">Variance</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Strata fees (12 units)</td>
      <td>$72,000</td>
      <td>$72,000</td>
      <td>$0</td>
    </tr>
    <!-- ... -->
  </tbody>
</table>
```

---

## 8. Template-Based Approach: Django as the Foundation

### Why Django

Django is the recommended framework for this project for the following reasons:

1. **Batteries included**: Authentication, admin panel, ORM, email, forms, and security are all built-in. No need to select, configure, and maintain separate packages for each concern.

2. **Django Admin**: A fully functional content management interface is generated automatically from your data models. Council members can add documents, post minutes, and manage users through a clean admin interface without any additional development.

3. **Mature ecosystem**: Django has been in active development since 2005. It is stable, well-documented, and has a massive community. Finding a Django developer (even on Salt Spring Island or remotely in BC) is straightforward.

4. **Python**: The most widely-known programming language. If a new volunteer or contractor takes over maintenance, they are more likely to know Python than Ruby, PHP, or Go.

5. **LTS releases**: Predictable, long-term support means less churn.

### Django Template System

Django templates are simple HTML with template tags:

```html
{% extends "base.html" %}
{% block title %}Documents{% endblock %}

{% block content %}
<h1>Strata Documents</h1>

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Document</th>
      <th>Date</th>
      <th>Download</th>
    </tr>
  </thead>
  <tbody>
    {% for doc in documents %}
    <tr>
      <td>{{ doc.category }}</td>
      <td>{{ doc.title }}</td>
      <td>{{ doc.date|date:"M d, Y" }}</td>
      <td><a href="{{ doc.file.url }}">PDF</a></td>
    </tr>
    {% empty %}
    <tr>
      <td colspan="4">No documents have been uploaded yet.</td>
    </tr>
    {% endfor %}
  </tbody>
</table>
{% endblock %}
```

This is readable by anyone who knows HTML. There is no JSX, no component lifecycle, no virtual DOM diffing. It is HTML with variables.

### Comparison with Alternatives

| Framework | Language | Pros | Cons for This Project |
|---|---|---|---|
| **Django** | Python | Admin panel, batteries included, LTS, huge community | Slightly verbose for tiny apps |
| **Rails** | Ruby | Convention over configuration, rapid scaffolding | Smaller developer pool in BC, Ruby less common |
| **Laravel** | PHP | Excellent templating (Blade), wide hosting options | PHP has more security footguns, less elegant |
| **Flask** | Python | Minimal, flexible | Too minimal -- would need to assemble what Django includes |
| **Express** | JavaScript | Flexible, npm ecosystem | npm dependency hell, requires assembling everything |

**Recommendation: Django** -- the admin panel alone saves weeks of development for content management, and the built-in auth system (which we extend with magic links) eliminates an entire category of security concerns.

---

## 9. Minimal Hosting Costs for a 12-User System

### Hosting Requirements

This application serves 12 users who visit the portal occasionally (perhaps a few times per month). The traffic profile is:

- **Peak concurrent users**: 12 (during an AGM vote)
- **Average daily visits**: 2-5
- **Storage**: A few hundred MB (PDFs, images)
- **Database**: SQLite is sufficient (12 users, < 10,000 rows total)
- **Compute**: The smallest available instance

### Recommended Hosting: Fly.io or Railway

**Option A: Fly.io (Recommended)**
- Free tier includes 3 shared VMs and 160GB bandwidth
- A shared 256MB instance costs approximately $2/month
- Includes free SSL certificates
- SQLite works directly on Fly.io with persistent volumes ($0.15/GB/month)
- **Estimated monthly cost: $3-5/month**

**Option B: Railway**
- Hobby plan at $5/month with $5 of included usage
- Easy Django deployment with built-in PostgreSQL
- **Estimated monthly cost: $5-7/month**

**Option C: DigitalOcean App Platform**
- Basic plan at $5/month
- Managed PostgreSQL available for $7/month additional if needed
- **Estimated monthly cost: $5-12/month**

**Option D: Hetzner VPS (Most Cost-Effective for Long-Term)**
- ARM-based cloud server from EUR 3.79/month (~$5 CAD)
- Full control, ample resources for this scale
- Requires more initial setup but lower ongoing cost
- **Estimated monthly cost: $5/month**

### Total Annual Cost Estimate

| Component | Monthly | Annual |
|---|---|---|
| Hosting (Fly.io or similar) | $5 | $60 |
| Domain name (.ca) | -- | $15 |
| Transactional email (Postmark/Mailgun) | $0-1 | $0-12 |
| SSL certificate | Free (Let's Encrypt) | $0 |
| **Total** | **$5-6** | **$75-87** |

This is approximately **$7/year per unit owner** -- less than a single cup of coffee per month.

### Why SQLite Is Sufficient

For 12 users with low-frequency access:
- No concurrent write contention issues
- No separate database server to maintain, patch, or pay for
- Database is a single file that can be backed up with a simple file copy
- Django fully supports SQLite
- If the strata ever grows beyond what SQLite can handle (unlikely at 12 units), migration to PostgreSQL is straightforward with Django's ORM

---

## 10. Printable Views as a First-Class Feature

### Why Printing Matters

For owners aged 60-80:
- Many prefer to read financial documents on paper
- Meeting agendas are often brought to meetings as printouts
- Paper copies may be legally required for certain strata documents in BC
- Some owners may want to keep physical files of strata records
- Printed copies serve as offline backup

### Implementation: CSS Print Stylesheets

Every page includes a print stylesheet that transforms the web layout into a clean, paper-friendly format:

```css
@media print {
  /* Hide navigation, footer, buttons, and interactive elements */
  nav, footer, .no-print, button:not(.print-button),
  .login-status, .breadcrumbs { display: none; }

  /* Reset to black on white */
  body {
    font-family: "Times New Roman", Georgia, serif;
    font-size: 12pt;
    line-height: 1.5;
    color: #000;
    background: #fff;
    max-width: none;
    margin: 0;
    padding: 0;
  }

  /* Ensure links show their URL */
  a[href^="http"]::after {
    content: " (" attr(href) ")";
    font-size: 10pt;
    color: #666;
  }

  /* Internal links don't need URLs */
  a[href^="/"]::after { content: none; }

  /* Page break controls */
  h1, h2, h3 { page-break-after: avoid; }
  table { page-break-inside: avoid; }
  tr { page-break-inside: avoid; }

  /* Financial tables: full width, clear borders */
  table {
    width: 100%;
    border-collapse: collapse;
  }
  th, td {
    border: 1px solid #000;
    padding: 4pt 8pt;
  }

  /* Add strata header to every printed page */
  @page {
    margin: 2cm;
    @top-center {
      content: "Salt Spring Island Strata -- Confidential";
    }
    @bottom-center {
      content: "Page " counter(page) " of " counter(pages);
    }
  }
}
```

### "Print This Page" Button

Every content page includes a visible print button:

```html
<button onclick="window.print()" class="print-button no-print">
  Print This Page
</button>
```

The button itself is hidden in print output (via the `no-print` class).

### Pre-Generated PDF Option

For critical documents (annual financial statements, meeting minutes, bylaws), the system can also generate PDF versions using a library like WeasyPrint (a Python library that converts HTML/CSS to PDF):

```python
from weasyprint import HTML

def generate_pdf(request, meeting_id):
    meeting = Meeting.objects.get(id=meeting_id)
    html = render_to_string('meetings/minutes_print.html', {'meeting': meeting})
    pdf = HTML(string=html).write_pdf()
    return HttpResponse(pdf, content_type='application/pdf')
```

This allows owners to download a properly formatted PDF that they can save, email, or print offline.

---

## 11. Making It Feel Like Reading a Document, Not Using an App

### Design Principles

The portal should feel like reading a well-organized binder of strata documents, not like using software. Every design decision should be tested against the question: "Would this feel natural on a printed page?"

**Document-Like Characteristics:**
- **Serif fonts for body text**: Georgia or Times New Roman feel like printed documents
- **Sans-serif for headings**: Arial or Helvetica for clear heading hierarchy
- **Generous margins**: Content centered with wide margins, like a printed page
- **Page-like background**: White content area, subtle light gray background
- **Minimal chrome**: No toolbars, no sidebars, no floating buttons
- **Linear reading flow**: Top to bottom, one column, like reading a letter

**Anti-Patterns to Avoid:**
- No dashboard with widgets/cards (feels like software)
- No sidebar navigation (feels like an app)
- No icons without text labels (ambiguous for elderly users)
- No modals or popups (disorienting)
- No infinite scroll (confusing -- use pagination with page numbers)
- No skeleton loading screens (unfamiliar)
- No toast notifications (easy to miss, confusing)
- No dark mode toggle (unnecessary complexity)
- No animations or transitions (distracting)

### The Home Page: Like an HOA Newsletter

```
+------------------------------------------------------------------+
|  [Home]  [Documents]  [Meetings]  [Finances]  [Maintenance]      |
+------------------------------------------------------------------+
|                                                                    |
|  Salt Spring Island Strata                                         |
|  ══════════════════════════                                        |
|                                                                    |
|  Welcome, Margaret (Unit 4)                                        |
|                                                                    |
|  ──────────────────────────────────────────────────                |
|                                                                    |
|  Upcoming                                                          |
|  ────────                                                          |
|                                                                    |
|  * Council Meeting -- March 15, 2026, 7:00 PM                     |
|    Common Room, Building A                                         |
|    [View Agenda]  [RSVP]                                           |
|                                                                    |
|  ──────────────────────────────────────────────────                |
|                                                                    |
|  Recent Updates                                                    |
|  ──────────────                                                    |
|                                                                    |
|  * Feb 22 -- Maintenance Update: Kitchen faucet repair             |
|    scheduled for Unit 4 (Feb 25)                                   |
|                                                                    |
|  * Feb 20 -- New Document: 2025 Q4 Financial Statement             |
|    posted [View Document]                                          |
|                                                                    |
|  * Feb 18 -- Meeting Minutes: January 2026 council meeting         |
|    posted [View Minutes]                                           |
|                                                                    |
|  ──────────────────────────────────────────────────                |
|                                                                    |
|  Your Unit (Unit 4)                                                |
|  ──────────────────                                                |
|                                                                    |
|  Monthly strata fee: $500.00                                       |
|  Next payment due: March 1, 2026                                   |
|  Open maintenance requests: 1                                      |
|                                                                    |
|  ──────────────────────────────────────────────────                |
|                                                                    |
|  [Print This Page]                                                 |
|                                                                    |
+------------------------------------------------------------------+
|  Salt Spring Island Strata | Contact Council | Privacy Policy      |
+------------------------------------------------------------------+
```

This looks like a newsletter or a notice board -- familiar formats for this age group. No cards, no widgets, no complex layout. Just text, links, and clear headings.

---

## Proposed Concrete Minimal Tech Stack

### Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                    User's Browser                     │
│              (HTML + CSS + HTMX 14KB)                │
└──────────────────────┬──────────────────────────────┘
                       │ HTTPS
┌──────────────────────┴──────────────────────────────┐
│                   Fly.io / Railway                    │
│  ┌────────────────────────────────────────────────┐  │
│  │              Django Application                 │  │
│  │  ┌──────────┐ ┌──────────┐ ┌───────────────┐  │  │
│  │  │ Templates │ │  Views   │ │ Django Admin  │  │  │
│  │  │  (HTML)   │ │ (Python) │ │ (Council CMS) │  │  │
│  │  └──────────┘ └──────────┘ └───────────────┘  │  │
│  │  ┌──────────┐ ┌──────────┐ ┌───────────────┐  │  │
│  │  │  Models   │ │  Forms   │ │  Email Sender │  │  │
│  │  │  (ORM)    │ │(Validate)│ │  (SMTP)       │  │  │
│  │  └──────────┘ └──────────┘ └───────────────┘  │  │
│  └────────────────────┬───────────────────────────┘  │
│                       │                               │
│  ┌────────────────────┴───────────────────────────┐  │
│  │              SQLite Database                     │  │
│  │              (single file)                       │  │
│  └─────────────────────────────────────────────────┘  │
│  ┌─────────────────────────────────────────────────┐  │
│  │        WhiteNoise (Static File Serving)          │  │
│  └─────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────┘
                       │
              ┌────────┴────────┐
              │  Postmark /     │
              │  Mailgun        │
              │  (Email SMTP)   │
              └─────────────────┘
```

### Complete Technology List

| Layer | Technology | Version/Notes |
|---|---|---|
| **Language** | Python 3.12+ | Widely known, easy to maintain |
| **Framework** | Django 5.x LTS | Batteries included, admin panel, auth, ORM |
| **Templates** | Django Templates | Built-in, no additional dependency |
| **Frontend Enhancement** | HTMX 2.x | 14KB, CDN-loaded, progressive enhancement only |
| **CSS** | Simple custom CSS | One file, ~500 lines, no framework needed |
| **Database** | SQLite | Single file, zero configuration, sufficient for 12 users |
| **Static Files** | WhiteNoise | Serves static files from Django, no nginx needed |
| **PDF Generation** | WeasyPrint | HTML-to-PDF for printable documents |
| **Email** | Django email + Postmark | Transactional email for notifications and magic links |
| **Authentication** | django-sesame | Magic link authentication package for Django |
| **Hosting** | Fly.io | $3-5/month, managed deployment, free SSL |
| **Backups** | Litestream | Continuous SQLite replication to S3-compatible storage |
| **Domain** | .ca domain | ~$15/year via any registrar |

### Total Dependencies (Python)

```
django>=5.1,<6.0
django-sesame>=3.0        # Magic link auth
django-htmx>=1.17         # HTMX integration helpers
whitenoise>=6.5            # Static file serving
weasyprint>=62.0           # PDF generation
gunicorn>=22.0             # WSGI server
litestream                 # SQLite backup (system package)
```

**Six Python packages** (plus their sub-dependencies). Compare this to a React + Django REST Framework stack which would require 20+ Python packages and 200+ npm packages.

### Key Django Apps (Internal)

```
strata_portal/
    accounts/       # Owner profiles, magic link auth, unit assignments
    documents/      # Document upload, categorization, versioning
    meetings/       # Meeting scheduling, agendas, minutes, RSVP
    finances/       # Financial reports, assessments, payment tracking
    maintenance/    # Maintenance requests, status tracking
    notifications/  # Email dispatch, digest scheduling
    templates/      # All HTML templates (shared across apps)
    static/         # CSS, images (no JavaScript build)
```

### Development and Deployment

**Local Development:**
```bash
python manage.py runserver
# That is the entire development setup
```

**Deployment to Fly.io:**
```bash
fly deploy
# Single command deployment
```

**Database Backup:**
```bash
# Litestream continuously replicates SQLite to object storage
# Restore: litestream restore -o database.db s3://bucket/database
```

---

## Summary: Why This Approach Is Right for Salt Spring Island

| Concern | Our Answer |
|---|---|
| Users are 60-80 years old | Large text, simple navigation, document-like layout, print support |
| Only 12 users | SQLite, minimal hosting, no scaling concerns |
| Limited technical maintenance | Django LTS, 6 dependencies, no build step, no frontend framework |
| Users may not visit the portal | Email-first: all important information sent via email |
| Users forget passwords | Magic link authentication (click a link in email to log in) |
| Budget is limited | $75-87/year total hosting cost |
| Content rarely changes | Static generation for bylaws, historical documents |
| Legal/governance requirements | Printable views, PDF generation, proper document archiving |
| Accessibility | WCAG AAA contrast, large text, keyboard navigation, semantic HTML |
| Long-term sustainability | Boring technology that will work for 10+ years without major rewrites |

The guiding principle is: **choose the simplest technology that solves the problem, then resist the urge to add complexity.** For 12 elderly users on a small island who need to share documents, track maintenance, and coordinate meetings, a server-rendered Django application with email notifications is not just adequate -- it is the correct architectural choice.

---

## Sources and References

- [HTMX Official Site](https://htmx.org/)
- [The HTMX Renaissance -- Rethinking Web Architecture for 2026](https://www.softwareseni.com/the-htmx-renaissance-rethinking-web-architecture-for-2026/)
- [HTMX: The No-Build Approach to Modern Web Apps](https://www.refactor.website/web-development/htmx-no-build-modern-web-apps-2026)
- [HTMX vs React: Why 14KB Beats 200KB+ JavaScript Bundles](https://strapi.io/blog/htmx-lightweight-alternative-javascript-frameworks)
- [Django + HTMX: Build Dynamic Web Apps Without JavaScript](https://blog.sparrow.so/the-ultimate-django-htmx-guide-building-modern-dynamic-web-applications-in-2025/)
- [Django with HTMX -- Economical Modern App Development](https://medium.com/@eddyojb/django-with-htmx-economical-modern-app-development-at-last-066b53825e1e)
- [Magic Link Authentication -- Ping Identity](https://www.pingidentity.com/en/resources/blog/post/what-is-magic-link-login.html)
- [How to Use Magic Links for Better UX -- LogRocket](https://blog.logrocket.com/ux-design/how-to-use-magic-links/)
- [Ultimate Guide to Magic Link Authentication -- Clerk](https://clerk.com/blog/magic-links)
- [OTP vs Magic Link -- Scalekit](https://www.scalekit.com/blog/otp-vs-magic-links-passwordless-authentication)
- [Older Users and Web Accessibility -- W3C WAI](https://www.w3.org/WAI/older-users/)
- [Best Practices in Design Accessibility for Older Adults -- Confetti](https://confetti.design/blog/best-practices-in-design-accessibility-for-older-adults)
- [A Guide to Interface Design for Older Adults -- Adchitects](https://adchitects.co/blog/guide-to-interface-design-for-older-adults)
- [UX Design for Seniors -- Eleken](https://www.eleken.co/blog-posts/examples-of-ux-design-for-seniors)
- [Fly.io Pricing](https://fly.io/pricing/)
- [Railway Pricing](https://railway.com/pricing)
- [Low-Cost Hosting Options for Django](https://awesomepixx.com/blog/low-cost-hosting-options-for-your-django-projects/)
- [How to Create Printer-Friendly Pages with CSS -- SitePoint](https://www.sitepoint.com/css-printer-friendly-pages/)
- [CSS: The Perfect Print Stylesheet -- Jotform](https://www.jotform.com/blog/css-perfect-print-stylesheet-98272/)
- [WhiteNoise Documentation](https://whitenoise.readthedocs.io/en/stable/django.html)
