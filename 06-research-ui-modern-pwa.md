# Research Report: Modern PWA Approach for Strata Management Portal

## Context

This report evaluates a modern Progressive Web App (PWA) approach for building a strata management portal serving 12 owners (ages 60-80) and council administrators on Salt Spring Island, BC, Canada. The portal must be accessible, reliable, and simple enough for elderly users while providing robust administrative features for council members.

---

## 1. PWA Capabilities Relevant to a Strata Portal

### 1.1 What a PWA Provides

A Progressive Web App combines the reach of a web application with capabilities traditionally reserved for native apps. The core PWA capabilities relevant to a strata portal are:

| Capability | Relevance to Strata Portal | Implementation Complexity |
|---|---|---|
| **Installability** | Owners can "install" the portal to their home screen / desktop for easy access | Low |
| **Offline Access** | View cached documents, meeting minutes, bylaws when internet is spotty | Medium |
| **Push Notifications** | Alert owners about AGM dates, maintenance schedules, urgent notices | Medium |
| **Background Sync** | Queue form submissions (maintenance requests) when offline | Medium |
| **Splash Screen** | Professional branded launch experience | Low |
| **App-like Navigation** | Full-screen mode without browser chrome; feels like a dedicated app | Low |

### 1.2 Technical Requirements

- **HTTPS**: Required for all PWA features. Standard with modern hosting (Vercel, Netlify, Cloudflare Pages).
- **Web App Manifest** (`manifest.json`): Defines app name, icons, start URL, display mode, theme colors.
- **Service Worker**: Handles caching strategies, offline fallback, push notification receipt, and background sync.

### 1.3 Browser Support (2025-2026 Status)

- **Chrome/Edge**: Full PWA support including installation prompts. Service workers no longer strictly required for installability prompt (manifest suffices), but still essential for offline and push.
- **Safari/iOS**: Added Web Push for home screen PWAs in iOS 16.4 (2023). Passes Lighthouse PWA audit. Does NOT prompt for installation on desktop Safari -- users must manually "Add to Home Screen."
- **Firefox**: Full service worker support; install prompts vary by platform.

### 1.4 Assessment for This Project

PWA is a strong fit for this strata portal because:

1. **No app store friction**: Owners don't need to find, download, or update an app from the App Store or Google Play.
2. **Single codebase**: One web app works on all devices -- tablets, desktops, phones.
3. **Offline document access**: Salt Spring Island may have intermittent connectivity. Caching bylaws, meeting minutes, and contact lists offline is valuable.
4. **Push notifications**: For AGM reminders, maintenance updates, and urgent strata notices -- though email digest remains the primary notification channel (see Section 8).
5. **Low maintenance**: No native app builds to maintain per platform.

**Risks**: Safari's inconsistent PWA support means iOS users may have a degraded experience. Push notification adoption among 60-80 year olds is likely low. The portal should NOT depend on PWA features for core functionality -- they should be progressive enhancements.

---

## 2. Frontend Framework Comparison

### 2.1 Candidates Evaluated

| Framework | Language | Rendering | Bundle Size (baseline) | Ecosystem Size | Learning Curve |
|---|---|---|---|---|---|
| **Next.js 15** | React | SSR/SSG/ISR | ~70 KB (React runtime) | Massive | Moderate |
| **SvelteKit 2** | Svelte 5 | SSR/SSG | ~20-40 KB (no runtime) | Growing | Low-Moderate |
| **Remix** | React | SSR | ~70 KB (React runtime) | Moderate | Moderate |
| **Nuxt 4** | Vue 3 | SSR/SSG | ~50-60 KB | Large | Moderate |
| **Astro 5** | Multi-framework | SSG/SSR | ~0 KB (islands) | Growing | Low |

### 2.2 Evaluation Against Project Requirements

**Scale**: 12 owners + a few administrators = ~15-20 total users. This is a very small-scale application. Enterprise-grade framework features (edge functions, ISR at scale, complex routing) are unnecessary.

**Performance**: Elderly users on potentially older devices benefit from smaller JavaScript bundles and faster Time to Interactive (TTI).

**Developer Experience**: A solo developer or small team benefits from reduced boilerplate and simpler mental models.

**PWA Support**: Must integrate cleanly with service workers and manifest configuration.

### 2.3 Recommendation: SvelteKit 2 (with Svelte 5)

**Why SvelteKit is the best fit for this project:**

1. **Smallest bundle sizes**: Svelte compiles components to vanilla JavaScript, eliminating the framework runtime. SvelteKit generates 20-40 KB of JavaScript vs ~70 KB for React-based frameworks. This directly benefits elderly users on older devices or slower connections.

2. **Simplest mental model**: Svelte's reactive declarations (`$state`, `$derived` in Svelte 5) are more intuitive than React hooks or Vue's Composition API. This reduces development complexity for a small team.

3. **Built-in PWA support**: SvelteKit has first-class service worker support -- placing a `src/service-worker.js` file automatically bundles and registers it. The `@vite-pwa/sveltekit` plugin provides zero-config PWA setup with Workbox.

4. **SSR by default**: Pages are server-rendered for fast initial load and SEO, then hydrated for interactivity.

5. **File-based routing**: Simple, predictable routing structure.

6. **Form actions**: Built-in form handling with progressive enhancement -- forms work even without JavaScript enabled.

7. **Right-sized for the project**: SvelteKit excels at small-to-medium applications (dashboards, booking systems, SaaS tools) without the architectural overhead of React Server Components.

**Tradeoffs acknowledged:**
- Smaller ecosystem than React/Next.js (fewer third-party components, tutorials, Stack Overflow answers).
- Fewer developers are familiar with Svelte (hiring consideration, though this is a small project).
- Some enterprise integrations may have React-first SDKs.

### 2.4 Alternative Recommendation: Next.js 15

If the team has existing React expertise, Next.js 15 with the App Router is the safest choice. Its massive ecosystem, extensive documentation, and Vercel integration reduce risk. However, it introduces more complexity than needed for 15-20 users.

---

## 3. Component Library Options

### 3.1 Svelte-Compatible Libraries

Since the recommendation is SvelteKit, we need Svelte-compatible component libraries:

| Library | Description | Accessibility | Styling | Maturity |
|---|---|---|---|---|
| **shadcn-svelte** | Port of shadcn/ui for Svelte; uses Bits UI (Melt UI) + Tailwind | WCAG-compliant via Radix-inspired primitives | Tailwind CSS, fully customizable | Active, Svelte 5 support |
| **Skeleton UI** | Full design system with Figma kit; Tailwind-powered | Good ARIA support | Tailwind with theme system | Mature, React + Svelte |
| **Flowbite Svelte** | Tailwind-based components for Svelte | Moderate | Tailwind CSS | Moderate |

### 3.2 Recommendation: shadcn-svelte

**Why shadcn-svelte is the best fit:**

1. **Ownership model**: Components are copied into the project, not installed as dependencies. This means full control to customize every component for elderly users (larger touch targets, bigger fonts, higher contrast).

2. **Accessibility built-in**: Built on Bits UI (which uses Melt UI primitives), providing ARIA attributes, keyboard navigation, and focus management out of the box.

3. **Tailwind CSS integration**: Utility-first CSS enables rapid customization. Easy to enforce design tokens for large text, high contrast, and generous spacing.

4. **SSR compatible**: Full support for SvelteKit's server-side rendering.

5. **Component catalog**: Includes dialogs, dropdowns, forms, tables, cards, navigation, calendars, and charts (via LayerChart) -- all needed for a strata portal.

6. **Svelte 5 and Tailwind v4 support**: Up-to-date with latest releases.

### 3.3 If Using Next.js Instead

For a React/Next.js path, **shadcn/ui** (the original) would be the equivalent recommendation. It uses Radix UI primitives and Tailwind CSS, providing the same accessibility and customization benefits.

---

## 4. Responsive Design Approach

### 4.1 Desktop-First for This Audience

**Recommendation: Desktop-first responsive design, with tablet as the primary target.**

Rationale for this audience (ages 60-80):

1. **Primary devices**: Residents of Salt Spring Island in this age group are most likely using desktop computers, laptops, and tablets (primarily iPads). Smartphones are secondary.

2. **Screen real estate matters**: Elderly users benefit from larger UI elements, more whitespace, and less cramped layouts. Starting with a spacious desktop layout and adapting down is more natural than trying to expand a mobile layout up.

3. **Tablet as the sweet spot**: A 768px-1024px width target serves both iPad users and smaller laptops well. This becomes the primary breakpoint.

4. **Mobile as progressive enhancement**: The portal should work on phones, but it doesn't need to be the optimized experience. Forms and document reading are difficult on small screens for this demographic.

### 4.2 Breakpoint Strategy

```
Desktop (primary):  1024px and above  -- Full sidebar navigation, spacious content area
Tablet:             768px - 1023px    -- Collapsible sidebar, single-column content
Mobile:             below 768px       -- Hamburger menu, stacked layout, larger touch targets
```

### 4.3 Accessibility-Driven Design Tokens

| Token | Value | Rationale |
|---|---|---|
| Base font size | 18px (1.125rem) | Minimum for elderly readability |
| Body line height | 1.6-1.8 | Generous spacing aids reading |
| Minimum touch target | 48x48px | WCAG 2.2 Target Size (Level AA) |
| Minimum contrast ratio | 7:1 (AAA) | Exceeds 4.5:1 minimum; compensates for age-related vision changes |
| Maximum content width | 720px | Optimal reading line length |
| Button padding | 16px 32px minimum | Large, easy-to-tap buttons |
| Input field height | 48px minimum | Comfortable for imprecise taps |
| Spacing scale | 8px base unit | Consistent, generous whitespace |

### 4.4 Typography

- **Font family**: System font stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`) for familiarity and performance. Alternatively, **Inter** for its excellent legibility at all sizes.
- **Font sizes**: 18px body, 16px captions, 24px H3, 30px H2, 36px H1.
- **Weight**: Regular (400) for body, Semi-bold (600) for headings. Avoid light weights.
- **Content reading level**: 6th-8th grade, short sentences, plain language.

---

## 5. Dashboard Design Patterns

### 5.1 Owner Dashboard

The owner dashboard is the primary view for the 12 strata unit owners. It should answer the question: "What do I need to know or do right now?"

**Layout: Card-based, single-column primary content with optional sidebar**

```
+------------------------------------------------------------------+
|  [Logo] Oceanview Strata Portal    [Help ?]  [Profile] [Logout]  |
+------------------------------------------------------------------+
|                                                                    |
|  Good morning, Margaret.                                           |
|                                                                    |
|  +--------------------------+  +--------------------------+        |
|  | UPCOMING                 |  | ACTION NEEDED            |        |
|  | Next AGM: March 15, 2026 |  | Vote on Bylaw #4 by     |        |
|  | Council Meeting: Apr 2   |  | March 10                 |        |
|  +--------------------------+  | [Vote Now ->]            |        |
|                                +--------------------------+        |
|                                                                    |
|  +-------------------------------------------------------------+  |
|  | RECENT ANNOUNCEMENTS                                         |  |
|  |                                                               |  |
|  | Feb 25 - Parking lot repaving starts March 1                 |  |
|  | Feb 20 - Water shutoff scheduled Feb 28, 9am-12pm            |  |
|  | Feb 15 - New recycling guidelines effective March 1           |  |
|  | [See All Announcements ->]                                    |  |
|  +-------------------------------------------------------------+  |
|                                                                    |
|  +----------------------------+  +---------------------------+     |
|  | MY UNIT (#4)               |  | FINANCIAL SUMMARY         |     |
|  | Strata fees: $450/mo       |  | Contingency: $45,000      |     |
|  | Next payment: March 1      |  | Operating: $12,500        |     |
|  | Status: Current            |  | [View Budget ->]          |     |
|  +----------------------------+  +---------------------------+     |
|                                                                    |
|  +-------------------------------------------------------------+  |
|  | DOCUMENTS                                                     |  |
|  | [Bylaws]  [Meeting Minutes]  [Financial Reports]  [Forms]    |  |
|  +-------------------------------------------------------------+  |
|                                                                    |
+------------------------------------------------------------------+
```

**Key principles:**
- **Personalized greeting** with the owner's first name (warmth, recognition).
- **Action items prominently displayed** so owners know if something requires their attention.
- **Upcoming events** with dates displayed in plain language.
- **No charts or complex visualizations** -- plain text with clear labels.
- **Large, clearly labeled navigation cards** for document access.
- **Status indicators** using words, not just colors (accessible to colorblind users).

### 5.2 Council Admin Dashboard

The admin dashboard adds management capabilities on top of the owner view.

```
+------------------------------------------------------------------+
|  [Logo] Oceanview Strata Portal    [Admin Panel]  [Profile]      |
+------------------------------------------------------------------+
| Sidebar:           |  Main Content:                               |
|                    |                                               |
| Dashboard          |  ADMIN OVERVIEW                               |
| Owners             |                                               |
| Documents          |  +------------------+ +------------------+    |
|   Upload           |  | OPEN REQUESTS    | | UPCOMING          |   |
|   Categories       |  | 3 maintenance     | | AGM: Mar 15       |   |
| Meetings           |  | 1 bylaw change   | | Insurance: Apr 1  |   |
|   Schedule         |  | [Review ->]      | | [Calendar ->]     |   |
|   Minutes          |  +------------------+ +------------------+    |
| Maintenance        |                                               |
|   Requests         |  +---------------------------------------+    |
|   Contractors      |  | RECENT ACTIVITY LOG                   |    |
| Finances           |  | Feb 27 - J. Smith submitted maint req |    |
|   Budget           |  | Feb 26 - Minutes uploaded (Feb mtg)   |    |
|   Assessments      |  | Feb 25 - 8/12 owners viewed parking   |    |
| Votes/Polls        |  |          notice                       |    |
| Notifications      |  +---------------------------------------+    |
|   Email Digests    |                                               |
|   Announcements    |  +---------------------------------------+    |
| Settings           |  | COMPLIANCE CHECKLIST                  |    |
|                    |  | [x] AGM notice sent (30 days prior)   |    |
|                    |  | [ ] Form B filed for fiscal year      |    |
|                    |  | [x] Insurance renewed                 |    |
|                    |  +---------------------------------------+    |
+------------------------------------------------------------------+
```

**Key principles:**
- **Sidebar navigation** for admin functions (hidden on owner view).
- **Activity log** showing recent portal activity across all owners.
- **Compliance checklist** surfacing regulatory deadlines.
- **Quick action buttons** for common admin tasks (upload document, send announcement, schedule meeting).

---

## 6. Information Architecture: Dual-Role Portal

### 6.1 Role-Based Access Model

The portal serves two distinct roles, but many users hold both roles simultaneously (a council member is also an owner).

```
ROLES:
  Owner (all 12 unit holders)
    - View announcements, documents, meeting minutes
    - Submit maintenance requests
    - Vote on motions/bylaws
    - View financial summaries for their unit
    - Update their contact information
    - View strata bylaws and rules

  Council Admin (3-5 council members who are also owners)
    - Everything an Owner can do, PLUS:
    - Upload and manage documents
    - Create and send announcements
    - Schedule meetings and upload minutes
    - Manage maintenance requests and contractors
    - Create votes/polls
    - View all owner information
    - Manage financial reports and budgets
    - Configure email digest settings
    - View activity logs
    - Manage compliance checklist
```

### 6.2 Navigation Structure

**Owner Navigation (top bar with large icons/labels):**

```
Home | Documents | Meetings | My Unit | Maintenance | Help
```

**Admin Navigation (adds sidebar when in admin context):**

```
[Top bar same as owner]
[Sidebar appears with admin-specific sections when "Admin Panel" is toggled]
```

### 6.3 Role Switching

Rather than separate portals, use a simple **toggle/tab** mechanism:

- Council admins see an "Admin Panel" button in the top navigation.
- Clicking it reveals the admin sidebar with management tools.
- Clicking "Back to Owner View" returns to the standard owner experience.
- This keeps the interface simple for owners and doesn't overwhelm council admins with a completely different UI.

### 6.4 URL Structure

```
/                          -- Dashboard (personalized by role)
/documents                 -- Document library (browse, search, download)
/documents/[category]      -- Filtered document list
/documents/[id]            -- Single document view
/meetings                  -- Meeting list (past and upcoming)
/meetings/[id]             -- Meeting details + minutes
/my-unit                   -- Owner's unit information and fees
/maintenance               -- Maintenance request list
/maintenance/new           -- Submit new request
/maintenance/[id]          -- Request details and status
/votes                     -- Active and past votes
/votes/[id]                -- Vote details and ballot
/help                      -- Help center

/admin                     -- Admin dashboard
/admin/documents/upload    -- Upload documents
/admin/announcements       -- Create/manage announcements
/admin/meetings/schedule   -- Schedule meetings
/admin/meetings/[id]/minutes -- Upload/edit minutes
/admin/maintenance         -- Manage all maintenance requests
/admin/owners              -- Owner directory and management
/admin/finances            -- Financial reports and budget
/admin/votes/create        -- Create new vote/poll
/admin/notifications       -- Email digest and notification settings
/admin/settings            -- Portal settings
```

---

## 7. Real-Time Features

### 7.1 Assessment: Limited Real-Time Needs

For a strata portal with 12 owners, the real-time requirements are minimal:

| Feature | Real-Time Value | Priority |
|---|---|---|
| New announcement notifications | Low-Medium (email digest suffices) | P3 |
| Maintenance request status updates | Low (check portal periodically) | P3 |
| Vote result tallying | Medium (during active vote periods) | P2 |
| Document upload notifications | Low (email digest suffices) | P3 |
| Admin activity feed | Low (refresh on page load is fine) | P4 |

### 7.2 Recommendation: Server-Sent Events (SSE) for Lightweight Updates

If real-time features are implemented, **SSE (Server-Sent Events)** is the right choice over WebSockets:

1. **Unidirectional**: The strata portal only needs server-to-client updates (new announcement posted, vote results updated). There is no need for bidirectional communication.
2. **Simpler implementation**: SSE uses standard HTTP, automatically reconnects on connection loss, and requires no special server infrastructure.
3. **Lower overhead**: No persistent WebSocket connections to manage for 15-20 users.
4. **Built into browsers**: `EventSource` API is supported in all modern browsers.

### 7.3 Practical Implementation

```
Phase 1 (Launch): No real-time features. Pages refresh on navigation.
                   Rely on email digests for notifications.

Phase 2 (Post-launch): Add SSE for:
  - Live vote tally updates during active voting periods
  - "New announcement" banner on dashboard when new content is posted
  - Admin activity feed updates

Phase 3 (If needed): Push notifications via Web Push API
  - Only for owners who opt in
  - Limited to urgent notices (water shutoff, emergency maintenance)
```

### 7.4 Implementation with SvelteKit

SvelteKit supports SSE via server endpoints:

```javascript
// src/routes/api/events/+server.js
export function GET() {
  const stream = new ReadableStream({
    start(controller) {
      // Send updates when new announcements are created
      const encoder = new TextEncoder();
      // ... event logic
    }
  });
  return new Response(stream, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      'Connection': 'keep-alive'
    }
  });
}
```

---

## 8. Email Digest as Primary Notification Channel

### 8.1 Why Email Digest Is Critical

For users aged 60-80, email is the most reliable communication channel:

- **Familiarity**: This demographic is comfortable with email (even if not with apps).
- **No learning curve**: No need to install anything, enable notifications, or learn new interfaces.
- **Passive engagement**: Information comes to them rather than requiring them to remember to check the portal.
- **Print-friendly**: Email can be printed for reference.
- **High open rates**: Personal community email (from their strata council) will have much higher open rates than generic notifications.

### 8.2 Digest Design

**Frequency options (per owner preference):**
- **Immediate**: Send an email for every significant event (new announcement, vote opened, meeting scheduled). Default for urgent items.
- **Daily digest**: Consolidated summary of all portal activity, sent at a configurable time (default: 9:00 AM PT).
- **Weekly digest**: Summary of the week's activity, sent Monday morning. Good for less active owners.

**Digest content structure:**
```
Subject: Oceanview Strata - Weekly Update (Feb 21-27, 2026)

Hi Margaret,

Here's what happened this week at Oceanview Strata:

ACTION NEEDED:
- Vote on Bylaw Amendment #4 (due March 10)
  [Vote Now - link to portal]

ANNOUNCEMENTS:
- Parking lot repaving starts March 1 (posted Feb 25)
- Water shutoff Feb 28, 9am-12pm (posted Feb 20)

UPCOMING:
- AGM: March 15, 2026 at 2:00 PM
- Council Meeting: April 2, 2026

NEW DOCUMENTS:
- February Council Meeting Minutes (uploaded Feb 26)

---
To change your notification preferences, visit your profile:
[Manage Preferences - link to portal]

Oceanview Strata Corporation - Salt Spring Island, BC
```

**Design principles for the digest email:**
- **Plain text with minimal HTML**: Renders well on all email clients. No complex layouts.
- **Action items at the top**: Most important content first.
- **Direct links**: Each item links directly to the relevant portal page.
- **Unsubscribe/preferences link**: Always present, respects user autonomy.
- **Branded but simple**: Strata name and address in footer.

### 8.3 Email Implementation

- **Transactional email service**: Resend, Postmark, or AWS SES. All handle deliverability, bounce management, and compliance.
- **Template system**: Server-side rendered email templates (SvelteKit can render these).
- **Scheduling**: Cron job (via hosting platform or external scheduler) triggers digest generation.
- **Preferences stored per owner**: Frequency, time of day, which categories to include.

---

## 9. Multi-Device Synchronization

### 9.1 Requirements

Owners may access the portal from multiple devices (desktop at home, tablet on the couch, phone occasionally). The portal must provide a consistent experience.

### 9.2 Server-Side State Approach

Because the portal is primarily a read-heavy application with minimal user-generated state, multi-device sync is naturally handled by server-side data:

- **Read state**: Documents, announcements, meeting minutes are server-rendered. Any device sees the same data.
- **User preferences**: Stored server-side in the database. Changes on one device are immediately reflected on others.
- **Draft forms**: Maintenance request drafts could be saved server-side (auto-save) so a user can start on one device and finish on another.
- **Session management**: Authentication sessions should support concurrent logins (don't force logout on other devices).

### 9.3 PWA Offline Sync

For offline scenarios:
- **Service worker cache**: Static assets (app shell, icons, fonts) and recently viewed documents are cached.
- **Stale-while-revalidate**: Dashboard data is served from cache immediately, then refreshed from the server in the background.
- **Offline form queue**: Maintenance requests submitted offline are queued and synced when connectivity returns (using Background Sync API).

### 9.4 Implementation

No special real-time sync framework (like Firebase Realtime Database or CRDTs) is needed. Standard server-rendered pages with service worker caching are sufficient for this scale.

---

## 10. Onboarding Flow for First-Time Elderly Users

### 10.1 Design Philosophy

The onboarding must be:
- **Non-intimidating**: No information overload. Progressive disclosure.
- **Respectful**: Not condescending or patronizing. Treat users as capable adults.
- **Skippable**: Experienced users can skip; new users can proceed at their pace.
- **Repeatable**: Users can re-access the tutorial at any time from the Help section.

### 10.2 Onboarding Flow (Wizard Pattern)

**Step 1: Welcome**
```
+-------------------------------------------------------+
|                                                         |
|  Welcome to the Oceanview Strata Portal                |
|                                                         |
|  This is your online hub for strata news,              |
|  documents, meetings, and more.                         |
|                                                         |
|  We'll walk you through the basics in                  |
|  about 2 minutes.                                       |
|                                                         |
|  [Get Started]              [Skip, I'll explore]       |
|                                                         |
|  Step 1 of 5  [o o o o o]                              |
+-------------------------------------------------------+
```

**Step 2: Your Dashboard**
```
+-------------------------------------------------------+
|                                                         |
|  Your Dashboard                                         |
|                                                         |
|  [Screenshot of dashboard with highlighted areas]      |
|                                                         |
|  This is your home page. Here you'll see:              |
|                                                         |
|  * Upcoming meetings and events                         |
|  * Announcements from the council                       |
|  * Items that need your attention                       |
|                                                         |
|  [Back]                     [Next]                     |
|                                                         |
|  Step 2 of 5  [* o o o o]                              |
+-------------------------------------------------------+
```

**Step 3: Finding Documents**
```
+-------------------------------------------------------+
|                                                         |
|  Finding Documents                                      |
|                                                         |
|  All strata documents are in one place:                |
|  bylaws, meeting minutes, financial reports.            |
|                                                         |
|  Click "Documents" in the top menu at any time.        |
|                                                         |
|  [Highlight the Documents menu item]                   |
|                                                         |
|  [Back]                     [Next]                     |
|                                                         |
|  Step 3 of 5  [* * o o o]                              |
+-------------------------------------------------------+
```

**Step 4: Getting Help**
```
+-------------------------------------------------------+
|                                                         |
|  Need Help?                                             |
|                                                         |
|  Click the [?] button on any page for guidance.        |
|                                                         |
|  You can also:                                          |
|  * Visit the Help page for tutorials                   |
|  * Email the council at council@oceanview.ca           |
|  * Call Margaret (council chair) at 250-555-0123       |
|                                                         |
|  [Back]                     [Next]                     |
|                                                         |
|  Step 4 of 5  [* * * o o]                              |
+-------------------------------------------------------+
```

**Step 5: Email Notifications**
```
+-------------------------------------------------------+
|                                                         |
|  Stay Updated by Email                                  |
|                                                         |
|  We'll send you a summary of strata news               |
|  so you don't need to check the portal daily.          |
|                                                         |
|  How often would you like email updates?               |
|                                                         |
|  ( ) Every day at 9:00 AM                              |
|  (*) Once a week on Monday                             |
|  ( ) Only urgent items                                 |
|                                                         |
|  [Back]                     [Done!]                    |
|                                                         |
|  Step 5 of 5  [* * * * o]                              |
+-------------------------------------------------------+
```

### 10.3 Key UX Details

- **Large step indicators** (not tiny dots) showing progress.
- **Big, clear buttons** with descriptive labels ("Get Started" not just "Next").
- **Plain language** at 6th grade reading level.
- **No auto-advancing**: User controls the pace.
- **Back button always available**: Never trapped in a flow.
- **Screenshots/illustrations** preferred over video for this audience (can be studied at their own pace, no audio/speed issues).

---

## 11. Help System / Contextual Guidance

### 11.1 Multi-Layer Help Architecture

```
Layer 1: Contextual tooltips     -- Inline help on every page
Layer 2: Page-level help panel   -- "?" button opens help sidebar for current page
Layer 3: Help center             -- Dedicated /help page with all guides
Layer 4: Human contact           -- Email/phone to council administrator
```

### 11.2 Layer 1: Contextual Tooltips

- **Trigger**: Small "?" icon next to unfamiliar terms or complex form fields.
- **Behavior**: Click (not hover -- hover is unreliable on tablets and for users with motor difficulties) to show a brief explanation.
- **Content**: 1-2 sentences maximum. Plain language.
- **Example**: Next to "Contingency Reserve Fund": "This is money set aside for major repairs and emergencies. BC law requires a minimum amount."

### 11.3 Layer 2: Page-Level Help Panel

- **Trigger**: Persistent "Help" or "?" button in the top navigation bar.
- **Behavior**: Opens a right-side panel (not a modal -- modals can confuse elderly users) with:
  - "What can I do on this page?" section
  - Step-by-step instructions for common tasks
  - Link to related help articles
- **Implementation**: Each route in SvelteKit can define its own help content via page metadata.

### 11.4 Layer 3: Help Center

- Dedicated `/help` page with:
  - **FAQ section**: Most common questions with expandable answers.
  - **How-to guides**: Step-by-step instructions with screenshots.
  - **Video tutorials**: Optional, with captions and transcripts.
  - **Glossary**: Strata-specific terms explained in plain language.
  - **Search**: Simple keyword search across help content.

### 11.5 Layer 4: Human Contact

- **Always visible**: Council contact information (email, phone) on every page in the footer.
- **"Contact Us" button**: Prominent on the Help page.
- **Purpose**: For users who can't resolve their issue through self-service. This is essential for elderly users who may prefer human assistance.

### 11.6 First-Visit Contextual Tips

On first visit to any major section, show a brief, non-blocking tip:
```
+-----------------------------------------------+
|  TIP: This is the Documents page. You can      |
|  browse bylaws, meeting minutes, and reports.   |
|  [Got it]    [Show me how]    [Don't show tips] |
+-----------------------------------------------+
```

- **"Got it"**: Dismisses the tip.
- **"Show me how"**: Opens the page-level help panel.
- **"Don't show tips"**: Disables all first-visit tips (stored in user preferences).

---

## 12. Proposed Tech Stack

### 12.1 Complete Stack

| Layer | Technology | Rationale |
|---|---|---|
| **Framework** | SvelteKit 2 (Svelte 5) | Smallest bundles, simplest DX, built-in PWA support |
| **Component Library** | shadcn-svelte | Accessible, customizable, Tailwind-based |
| **Styling** | Tailwind CSS v4 | Utility-first, design token enforcement, responsive |
| **PWA** | @vite-pwa/sveltekit + Workbox | Zero-config service worker, offline caching |
| **Authentication** | Lucia Auth or Auth.js (SvelteKit adapter) | Simple, session-based auth with magic link support |
| **Database** | PostgreSQL (via Supabase or Neon) | Relational data, strong typing, mature |
| **ORM** | Drizzle ORM | Type-safe, lightweight, great SvelteKit integration |
| **File Storage** | Supabase Storage or Cloudflare R2 | Document uploads (PDFs, images) |
| **Email** | Resend or Postmark | Transactional emails, digest delivery |
| **Hosting** | Vercel or Cloudflare Pages | SvelteKit adapters available, automatic HTTPS |
| **Real-time** | SSE (Phase 2) | Lightweight server-to-client updates |
| **Forms** | SvelteKit form actions + Superforms | Progressive enhancement, validation |
| **Icons** | Lucide Icons (via lucide-svelte) | Clean, consistent icon set |
| **Date Handling** | date-fns | Lightweight date formatting |

### 12.2 Authentication Strategy

For elderly users, **magic link (passwordless) authentication** is strongly recommended:

1. **No passwords to remember**: Users enter their email, receive a link, click it, and they're logged in.
2. **Familiar pattern**: Similar to "forgot password" flows they may have used before.
3. **Secure**: No weak passwords, no password reuse risk.
4. **Fallback**: Optionally support a simple password for users who prefer it.

Flow:
```
1. User visits portal
2. Enters their email address
3. Receives email: "Click here to log in to Oceanview Strata Portal"
4. Clicks link -> logged in with a session cookie
5. Session lasts 30 days (configurable)
```

### 12.3 Project Structure

```
src/
  lib/
    components/       -- shadcn-svelte components + custom components
      ui/             -- Base UI components (Button, Card, Dialog, etc.)
      dashboard/      -- Dashboard-specific components
      documents/      -- Document viewer, upload components
      maintenance/    -- Maintenance request components
      help/           -- Help panel, tooltips, onboarding
    server/
      db/             -- Database schema, queries (Drizzle)
      email/          -- Email templates, digest logic
      auth/           -- Authentication logic
    stores/           -- Svelte stores for shared state
    utils/            -- Helper functions
  routes/
    +layout.svelte    -- Root layout (nav, footer, help button)
    +page.svelte      -- Owner dashboard
    documents/
    meetings/
    my-unit/
    maintenance/
    votes/
    help/
    admin/
      +layout.svelte  -- Admin layout (adds sidebar)
      documents/
      announcements/
      meetings/
      maintenance/
      owners/
      finances/
      votes/
      notifications/
      settings/
    api/
      auth/           -- Auth endpoints
      events/         -- SSE endpoint (Phase 2)
  service-worker.js   -- PWA service worker
static/
  manifest.json       -- PWA manifest
  icons/              -- App icons (multiple sizes)
  favicon.ico
```

---

## 13. UI Architecture Summary

### 13.1 Design Principles (Priority Order)

1. **Clarity over beauty**: Every element must be immediately understandable.
2. **Accessibility first**: WCAG 2.2 AA minimum, targeting AAA for text contrast.
3. **Progressive disclosure**: Show only what's needed, reveal more on demand.
4. **Forgiveness**: Every action is reversible or confirmable. No surprise destructive actions.
5. **Consistency**: Same patterns used everywhere. Same button styles, same navigation.
6. **Performance**: Fast load times, minimal JavaScript, responsive to interactions.

### 13.2 Color Palette (High Contrast)

```
Primary:        #1a5276 (deep blue -- trust, professionalism)
Primary hover:  #154360
Secondary:      #27ae60 (green -- action, success)
Danger:         #c0392b (red -- alerts, required actions)
Background:     #ffffff (white)
Surface:        #f8f9fa (light gray for cards)
Text primary:   #1a1a1a (near-black -- maximum contrast)
Text secondary: #4a4a4a (dark gray)
Border:         #d1d5db (light gray)
Focus ring:     #3b82f6 (bright blue -- visible focus indicator)
```

All text/background combinations exceed 7:1 contrast ratio (WCAG AAA).

### 13.3 Component Customization for Elderly Users

shadcn-svelte components will be customized with these overrides:

- **Buttons**: Minimum height 48px, minimum width 120px, 16px font size, rounded corners (8px), clear hover/active states with visible transitions.
- **Form inputs**: Height 48px, 16px font size (prevents iOS zoom), clear labels above inputs (not placeholder-only), visible borders.
- **Cards**: 16px padding minimum, clear visual hierarchy with headers, subtle shadows for depth.
- **Navigation**: Persistent top bar (not hidden on scroll), clear active state indication, breadcrumbs on inner pages.
- **Tables**: Zebra striping for readability, generous row height (48px minimum), sticky headers.
- **Dialogs**: Centered, large (min 480px wide on desktop), clear close button, descriptive titles.
- **Links**: Underlined (not just color-differentiated), sufficient size for touch.

---

## 14. Risk Assessment

### 14.1 PWA-Specific Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Safari PWA limitations on iOS | Medium -- some users may not be able to install to home screen | Provide clear instructions; portal works fine in browser |
| Push notification opt-in rates low for elderly | Low -- email digest is the primary channel | Don't depend on push; use it as optional enhancement |
| Offline mode data staleness | Low -- strata data doesn't change rapidly | Show "last updated" timestamps; auto-refresh on reconnect |
| Service worker update issues | Medium -- cached old version served | Implement "Update Available" banner with one-click refresh |

### 14.2 Framework-Specific Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Svelte/SvelteKit smaller ecosystem | Medium -- fewer plugins, tutorials | shadcn-svelte covers core UI needs; SvelteKit docs are excellent |
| Svelte 5 is relatively new | Low -- stable release, backwards compatible | Pin versions; follow SvelteKit team guidance |
| Hiring difficulty for Svelte developers | Low -- small project, likely maintained by 1-2 people | Well-structured SvelteKit code is easy for React devs to learn |

### 14.3 User Adoption Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Elderly users resist new technology | High -- defeats purpose | Email digest as primary channel; portal is optional enhancement |
| Forgotten login credentials | High -- lockout frustration | Magic link auth eliminates passwords entirely |
| Overwhelmed by features | Medium -- abandon portal | Progressive disclosure; start with minimal features |
| Accessibility failures | High -- unable to use portal | WCAG AAA targeting; user testing with actual residents |

---

## 15. Conclusion and Recommendation

### The Modern PWA Approach Is Viable But Must Be Carefully Scoped

A SvelteKit-based PWA with shadcn-svelte components offers the best balance of performance, accessibility, and developer experience for this project. The key insight is that **PWA features should be progressive enhancements, not core requirements**.

**The portal's primary value** comes from:
1. A well-organized document repository
2. Email digests that keep owners informed
3. A simple maintenance request system
4. Meeting schedule and minutes access

**PWA capabilities** (offline access, installability, push notifications) add polish but should not be barriers to adoption. The email digest is more important than any PWA feature for this demographic.

**The recommended approach:**
1. Build a server-rendered SvelteKit application that works perfectly as a standard website.
2. Layer on PWA features (manifest, service worker, offline caching) for enhanced experience.
3. Invest heavily in onboarding, help systems, and email digest infrastructure.
4. Design every pixel for accessibility and clarity, using shadcn-svelte's customizable components.
5. Launch with a minimal feature set and expand based on actual user feedback.

---

## Sources

- [Progressive Web Apps Guide 2025 - isitdev](https://isitdev.com/progressive-web-apps-pwa-guide-2025/)
- [PWA Performance Guide 2026 - Digital Applied](https://www.digitalapplied.com/blog/progressive-web-apps-2026-pwa-performance-guide)
- [Next.js vs Remix vs SvelteKit 2025 - nxcode](https://www.nxcode.io/resources/news/nextjs-vs-remix-vs-sveltekit-2025-comparison)
- [2025 Frontend Framework Showdown - Leapcell](https://leapcell.io/blog/the-2025-frontend-framework-showdown-next-js-nuxt-js-sveltekit-and-astro)
- [React UI Libraries 2025 - Makers' Den](https://makersden.io/blog/react-ui-libs-2025-comparing-shadcn-radix-mantine-mui-chakra)
- [shadcn-svelte Documentation](https://shadcn-svelte.com/)
- [SvelteKit Service Workers Documentation](https://svelte.dev/docs/kit/service-workers)
- [vite-pwa/sveltekit - GitHub](https://github.com/vite-pwa/sveltekit)
- [W3C: Older Users and Web Accessibility](https://www.w3.org/WAI/older-users/)
- [Senior-Friendly Digital Design - GovWebworks](https://www.govwebworks.com/2025/09/03/senior-friendly-digital-design/)
- [UX Design for Seniors - Eleken](https://www.eleken.co/blog-posts/examples-of-ux-design-for-seniors)
- [Interface Design for Older Adults - Toptal](https://www.toptal.com/designers/ui/ui-design-for-older-adults)
- [WebSockets vs SSE - Ably](https://ably.com/blog/websockets-vs-sse)
- [SSE vs WebSockets 2026 - Nimbleway](https://www.nimbleway.com/blog/server-sent-events-vs-websockets-what-is-the-difference-2026-guide)
- [Progressive Disclosure - Nielsen Norman Group](https://www.nngroup.com/articles/progressive-disclosure/)
- [Contextual Help UX Patterns - Chameleon](https://www.chameleon.io/blog/contextual-help-ux)
- [Stratafy Property Management Dashboard](https://stratafyconnect.com/property-management-dashboard/)
- [SvelteKit PWA Guide - Rodney Lab](https://rodneylab.com/sveltekit-pwa/)
