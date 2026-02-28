# Meeting & Governance Features: Research Report

## Strata Portal for Salt Spring Island, BC (12-Building Strata Corporation)

**Target Users:** Owners aged 60-80
**Governing Legislation:** BC Strata Property Act (SBC 1998, c. 43) and Strata Property Regulation

---

## Table of Contents

1. [Types of Strata Meetings Under BC Law](#1-types-of-strata-meetings-under-bc-law)
2. [Meeting Scheduling, RSVP, and Notification Workflows](#2-meeting-scheduling-rsvp-and-notification-workflows)
3. [Agenda Creation and Distribution Features](#3-agenda-creation-and-distribution-features)
4. [Minute-Taking Templates and Best Practices](#4-minute-taking-templates-and-best-practices)
5. [Motion/Resolution Tracking](#5-motionresolution-tracking)
6. [Voting Mechanisms](#6-voting-mechanisms)
7. [Action Item Tracking](#7-action-item-tracking-from-meetings)
8. [Calendar Integration for Elderly Users](#8-calendar-integration-considerations-for-elderly-users)
9. [Historical Meeting Archive and Search](#9-historical-meeting-archive-and-search)
10. [Quorum Tracking and Compliance](#10-quorum-tracking-and-compliance)

---

## 1. Types of Strata Meetings Under BC Law

### 1.1 Annual General Meeting (AGM)

**Legal Basis:** SPA ss. 40-48

- **Frequency:** Must be held every year, no later than 2 months after the strata corporation's fiscal year end (SPA s. 40).
- **Waiver:** Can only be waived if ALL eligible voters waive in writing and pass required resolutions in writing (budget approval, etc.).
- **Purpose:** The AGM is the primary governance event where owners review financials, approve the budget, elect council, and vote on resolutions.
- **Required Business:**
  - Approval of minutes from the previous AGM/SGM
  - Financial statements and auditor's report (if applicable)
  - Approval of the annual budget
  - Election of strata council members
  - Any resolutions placed on the agenda

**Portal Feature Implications:**
- Automatic fiscal year-end tracking with countdown to AGM deadline
- AGM scheduling wizard that enforces the 2-month-post-fiscal-year-end rule
- Automated reminders to council when AGM deadline approaches
- Digital waiver workflow if AGM is to be waived (requires 100% owner consent)

### 1.2 Special General Meeting (SGM)

**Legal Basis:** SPA ss. 42-43

- **Who Can Call:**
  - The strata council, at any time
  - Owners holding at least 20% of the strata corporation's votes, by written demand (SPA s. 43)
- **Timing After Requisition:** The strata corporation must hold the SGM within 4 weeks of receiving the written demand (8 weeks if winding-up resolution).
- **If Council Fails:** If the SGM is not held within the required period, the requisitioning owners may call and hold the meeting themselves.
- **Purpose:** Address urgent or specific matters that cannot wait until the next AGM.

**Portal Feature Implications:**
- Owner requisition workflow: digital petition system tracking signatures toward the 20% threshold
- Real-time progress indicator showing how many votes have been collected vs. the 20% threshold
- Automatic 4-week countdown timer once requisition is delivered
- Escalation alerts if council does not schedule within the required timeframe

### 1.3 Council Meetings

**Legal Basis:** SPA s. 33; Standard Bylaws 14-18

- **Minimum Frequency:** At least 2 meetings per year (most strata councils meet monthly or bi-monthly).
- **Who Calls:** Any council member may call a meeting by giving other council members at least 1 week's notice, specifying the reason (Standard Bylaw 14).
- **Short Notice:** Permitted if all council members consent in advance, or for emergencies where council members are unavailable after reasonable contact attempts.
- **Open to Owners:** Owners may attend council meetings as observers unless the council is dealing with: bylaw violation hearings, legal proceedings, rental restriction, or matters requiring confidentiality (Standard Bylaw 16).
- **Minutes Distribution:** Must be provided to owners within 2 weeks of the meeting.

**Portal Feature Implications:**
- Council meeting scheduler with 1-week minimum notice enforcement
- Emergency meeting quick-scheduling with consent tracking
- Automated minute distribution to all owners within 2-week deadline
- Toggle for "open" vs. "in-camera" (closed) sessions
- Observer RSVP for owners who wish to attend

---

## 2. Meeting Scheduling, RSVP, and Notification Workflows

### 2.1 BC Notice Period Requirements

| Meeting Type | Minimum Notice | Special Circumstances |
|---|---|---|
| AGM | 2 weeks (14 days) written notice | 4 weeks if winding-up resolution |
| SGM | 2 weeks (14 days) written notice | 4 weeks if winding-up resolution |
| Council Meeting | 1 week to other council members | Less with unanimous council consent or emergency |

**Notice Must Be Sent To:**
- Every owner (at address on record or per bylaws)
- Every mortgagee who has filed a Mortgagee's Request for Notification (Form F)
- Every tenant who has been assigned a landlord's right to vote

**Notice Must Include:**
- Date, time, and place of meeting
- Description of matters to be voted on
- Exact wording of any resolution requiring 3/4, 80%, or unanimous vote
- Budget and financial statement (for AGMs)
- If electronic attendance is permitted: instructions for electronic participation

### 2.2 Recommended Portal Notification Workflow

```
Meeting Created by Council
        |
        v
System validates notice period (min 14 days / 28 days for winding-up)
        |
        v
Notice package generated (agenda, budget if AGM, resolution wording)
        |
        v
Multi-channel delivery:
  - Portal notification (dashboard banner + notification bell)
  - Email with full notice package attached as PDF
  - Optional: SMS reminder (configurable by user)
  - Optional: Physical mail for owners who opt in
        |
        v
RSVP tracking begins:
  - "Attending in person"
  - "Attending electronically"
  - "Sending proxy" (with proxy form upload)
  - "Not attending"
        |
        v
Automated reminders at:
  - 7 days before meeting
  - 3 days before meeting
  - 1 day before meeting (with quorum status)
        |
        v
Post-meeting:
  - Minutes distributed within 2 weeks (council meetings)
  - Minutes and resolution results posted to portal
```

### 2.3 RSVP Feature Design

**Critical for quorum planning.** The RSVP system should:

- Show real-time RSVP counts with quorum projection
- Allow owners to indicate attendance method (in-person, electronic, proxy)
- Provide proxy form upload and validation
- Send automated reminders to non-respondents
- Display a simple traffic-light indicator: Green (quorum likely), Yellow (borderline), Red (quorum at risk)
- For the 60-80 age demographic: large buttons, clear labels, one-click RSVP with phone confirmation option

---

## 3. Agenda Creation and Distribution Features

### 3.1 AGM Agenda: Required and Optional Items

**Legally Required Items:**
1. Call to order
2. Certification of notice and quorum
3. Approval of agenda
4. Approval of minutes from previous AGM/SGM
5. Financial report and statements
6. Approval of annual budget (majority vote)
7. Election of strata council
8. Any resolutions requiring vote (with exact wording for 3/4, 80%, or unanimous resolutions)
9. New business
10. Adjournment

**Common Optional Items:**
- President's report / Council report
- Treasurer's detailed financial review
- Committee reports (maintenance, landscaping, etc.)
- Strata manager's report
- Contingency reserve fund report
- Insurance report
- Special levy proposals

### 3.2 SGM Agenda

- Typically focused on one or a few specific matters
- Must include exact wording of any 3/4, 80%, or unanimous vote resolution
- Should specify who requisitioned the meeting (council or owners)

### 3.3 Council Meeting Agenda

- More flexible; set by the council member calling the meeting or by council president
- Typical items: approval of previous minutes, financial update, maintenance updates, bylaw enforcement, owner requests, correspondence, new business

### 3.4 Portal Agenda Features

**Agenda Builder Tool:**
- Template-based agenda creation (AGM template, SGM template, Council template)
- Drag-and-drop agenda item ordering
- Mandatory items flagged and locked (cannot be removed from AGM template)
- Resolution drafting with vote-type selector (majority, 3/4, 80%, unanimous)
- Time allocation per agenda item (optional, for meeting management)
- Attachment support (financial statements, reports, proposals)

**Agenda Distribution:**
- Automatic bundling of agenda with all required attachments
- PDF generation for printing and email
- Portal posting with individual item links
- Owner ability to propose agenda items (submitted to council for review)
- Tracking of the 20% vote threshold for owners requesting agenda additions
- Version tracking if agenda is amended before the meeting

**Owner Agenda Submission:**
- SPA allows owners holding 20% of votes to add a resolution to the agenda
- Portal should provide a petition mechanism for agenda item proposals
- Progress bar showing signatures collected toward 20% threshold

---

## 4. Minute-Taking Templates and Best Practices

### 4.1 Legal Requirements for Minutes

**AGM/SGM Minutes Must Include:**
- Date, time, and location of the meeting
- Confirmation of notice compliance
- Quorum confirmation (number of voters present in person, by electronic means, and by proxy)
- Names of council members present
- Approval of previous minutes
- Exact wording and result of each resolution voted on
- Method of vote (show of hands, secret ballot, etc.)
- Vote counts (for, against, abstentions) -- especially critical for 3/4 and 80% vote resolutions
- Election results (for AGMs)
- Record of any points of order or procedural challenges
- Time of adjournment

**Council Meeting Minutes Must Include:**
- Results of all votes (Standard Bylaw 18)
- Must be distributed to owners within 2 weeks

**Privacy (PIPA Compliance):**
- Identify owners by strata lot number, not by name, in sensitive matters
- Limit personal information to what is necessary for an accurate record
- Bylaw violation discussions and fines should reference lot numbers only

**Record Retention:**
- Minutes must be kept for a minimum of 6 years (SPA s. 35)

### 4.2 Recommended Minute Templates

**AGM/SGM Minute Template Structure:**

```
STRATA CORPORATION [LMS/BCS NUMBER]
ANNUAL GENERAL MEETING / SPECIAL GENERAL MEETING MINUTES

Date: [Date]
Time: [Start Time]
Location: [Physical location and/or electronic platform]

ATTENDEES
Council Members Present: [Names]
Council Members Absent: [Names]
Owners Present in Person: [Count, with lot numbers]
Owners Present Electronically: [Count, with lot numbers]
Owners Present by Proxy: [Count, with lot numbers]
Total Votes Represented: [Number] of [Total] ([Percentage]%)

QUORUM
Quorum required: [Number] (1/3 of [Total] votes)
Quorum confirmed: Yes / No
Time quorum confirmed: [Time]

1. CALL TO ORDER
   Meeting called to order at [Time] by [Chair Name].

2. PROOF OF NOTICE
   Notice of meeting was distributed on [Date] by [Method].
   [Confirm 14-day / 28-day notice period met.]

3. APPROVAL OF AGENDA
   MOTION: To approve the agenda as presented / as amended.
   Moved by: SL [#]    Seconded by: SL [#]
   Result: CARRIED / DEFEATED by [majority/3-4 vote]
   Vote Count: For [#] / Against [#] / Abstained [#]

4. APPROVAL OF PREVIOUS MINUTES
   [Date of previous meeting]
   MOTION: To approve the minutes of [Date] as presented / as amended.
   Moved by: SL [#]    Seconded by: SL [#]
   Result: CARRIED / DEFEATED
   Vote Count: For [#] / Against [#] / Abstained [#]

5. FINANCIAL REPORT
   [Summary of financial statements presented]
   [Budget highlights]

6. BUDGET APPROVAL
   MOTION: To approve the [Year] annual budget as presented.
   Moved by: SL [#]    Seconded by: SL [#]
   Vote Type: Majority Vote
   Result: CARRIED / DEFEATED
   Vote Count: For [#] / Against [#] / Abstained [#]

7. ELECTION OF COUNCIL
   [Nominees listed]
   [Method: acclamation / secret ballot / show of hands]
   [Results: Names elected, terms if applicable]

8. RESOLUTIONS
   Resolution [#]: [Title]
   Wording: "[Exact text of resolution]"
   Vote Type: [Majority / 3/4 / 80% / Unanimous]
   Moved by: SL [#]    Seconded by: SL [#]
   Result: CARRIED / DEFEATED
   Vote Count: For [#] / Against [#] / Abstained [#]
   [Percentage calculation for 3/4 or 80% votes]
   [Note: If 3/4 resolution passed with < 50% of total votes,
    implementation delayed 1 week per SPA s. 50]

9. NEW BUSINESS
   [Items discussed]

10. ADJOURNMENT
    Meeting adjourned at [Time].

Minutes prepared by: [Name]
Date distributed: [Date]
```

**Council Meeting Minute Template Structure:**

```
STRATA CORPORATION [LMS/BCS NUMBER]
COUNCIL MEETING MINUTES

Date: [Date]
Time: [Start Time] - [End Time]
Location: [Location]

ATTENDANCE
Council Members Present: [Names]
Council Members Absent with Regrets: [Names]
Owners Observing: [Count]
Others Present: [Strata Manager, etc.]

1. CALL TO ORDER - [Time]

2. APPROVAL OF PREVIOUS MINUTES ([Date])
   Motion to approve: [Name]  Seconded: [Name]
   Result: CARRIED

3. BUSINESS ARISING FROM PREVIOUS MINUTES
   [Item] - [Update/Status]
   [Action items from previous meeting - status review]

4. FINANCIAL UPDATE
   [Current account balances, notable expenses, CRF status]

5. MAINTENANCE & OPERATIONS
   [Items discussed, decisions made]

6. CORRESPONDENCE
   [Summary of significant correspondence]

7. BYLAW ENFORCEMENT
   [In-camera if necessary; reference lots by number only]

8. OWNER REQUESTS
   [Summary of requests received]

9. NEW BUSINESS
   [Items discussed]

10. NEXT MEETING
    Date: [Date]  Time: [Time]  Location: [Location]

11. ADJOURNMENT - [Time]

ACTION ITEMS:
| # | Action | Responsible | Due Date | Status |
|---|--------|-------------|----------|--------|
| 1 | [Task] | [Person]    | [Date]   | Open   |

Minutes prepared by: [Name]
Date distributed to owners: [Date - must be within 2 weeks]
```

### 4.3 Portal Minute-Taking Features

- Live minute-taking interface during meetings (web-based, works on tablet/laptop)
- Pre-populated template based on agenda items
- One-click motion recording: captures mover, seconder, vote type, result, counts
- Timer for quorum wait period (30-minute rule)
- Auto-calculation of vote thresholds (e.g., "3/4 of votes cast excluding abstentions")
- PDF generation and distribution after minutes are finalized
- Draft/review/approved workflow (secretary drafts, chair reviews, council approves)
- Automatic 2-week distribution deadline tracking for council minutes

---

## 5. Motion/Resolution Tracking

### 5.1 BC Vote Threshold Requirements

The portal must track and enforce the correct voting threshold for each resolution type:

| Decision Type | Vote Required | Calculation Basis |
|---|---|---|
| General business / Budget approval | Majority (>50%) | Votes cast by eligible voters present (in person, electronically, or by proxy) excluding abstentions |
| Bylaw amendments (create, change, delete) | 3/4 vote | Votes cast by eligible voters present excluding abstentions |
| Significant change to common property use/appearance | 3/4 vote | Same as above |
| Approve special levy | 3/4 vote | Same as above |
| Approve expenditure from CRF exceeding certain thresholds | 3/4 vote | Same as above |
| Cancel strata management contract | 3/4 vote | Same as above |
| Ratify contract involving a conflicted council member | 3/4 vote | Same as above |
| Approve council member remuneration | 3/4 vote | Same as above |
| Designate limited common property | 3/4 vote | Same as above |
| Strata termination (winding up) | 80% vote | All owners' votes (not just those present) |
| Change unit entitlement | Unanimous | All owners |

### 5.2 Critical Legal Rule: The One-Week Implementation Delay

**SPA s. 50:** If a 3/4 vote resolution passes at an AGM or SGM by persons holding less than 50% of the strata corporation's total votes, the strata corporation must NOT take any action to implement the resolution for one week following the vote -- unless there are reasonable grounds for immediate action to ensure safety or prevent significant loss or damage.

**Portal Implication:** The system must:
- Calculate whether a passed 3/4 resolution was supported by 50%+ of total votes
- If not, automatically flag the resolution with a 1-week implementation hold
- Show a countdown timer during the hold period
- Alert council that no implementation action may be taken until the hold expires

### 5.3 Resolution Lifecycle in the Portal

```
PROPOSED
  |  (Resolution drafted, vote type assigned)
  v
ON AGENDA
  |  (Added to meeting agenda, notice sent with exact wording)
  v
PRESENTED AT MEETING
  |  (Moved, seconded, discussed)
  v
VOTED
  |  (Vote recorded with counts)
  v
PASSED or FAILED
  |
  +--> If PASSED (3/4 vote with < 50% total votes):
  |      --> ONE-WEEK HOLD (auto-enforced)
  |             |
  |             v
  |         IMPLEMENTATION AUTHORIZED
  |
  +--> If PASSED (all other):
  |      --> IMPLEMENTATION AUTHORIZED
  |
  +--> If FAILED:
         --> ARCHIVED (with vote record)
```

**Post-Passage Tracking:**
```
IMPLEMENTATION AUTHORIZED
  |
  v
ACTION ITEMS CREATED
  |  (Broken into tasks, assigned to responsible parties)
  v
IN PROGRESS
  |  (Tasks being completed)
  v
IMPLEMENTED
  |  (All action items complete)
  v
ARCHIVED
```

### 5.4 Resolution Tracking Features

- Resolution database with full history and search
- Status dashboard showing all active resolutions and their implementation status
- Auto-classification of vote type based on resolution content (e.g., "amend bylaw" triggers 3/4 vote flag)
- Vote calculator that automatically determines pass/fail based on threshold
- Bylaw amendment tracking: after passage, tracking of filing with Land Title Office
- Cross-referencing of resolutions to meeting minutes
- Annual report of all resolutions: proposed, passed, failed, implemented

---

## 6. Voting Mechanisms

### 6.1 BC Strata Voting Methods

#### In-Person Voting

- **Show of Voting Cards:** Default method for most votes. Each lot raises a card.
- **Secret Ballot:** Must be used if requested by any eligible voter present in person. Requires confidential voting area, ballot papers, and ballot box.
- **Roll Call:** Names/lot numbers called, each voter states their vote.
- **Acclamation:** For uncontested council elections.

**Portal Support for In-Person:**
- Digital voter registration/sign-in (tablet at the door)
- Real-time attendance tracking linked to quorum calculator
- Proxy verification at sign-in
- Vote tally entry interface for the chair/secretary

#### Proxy Voting

**Legal Requirements (SPA s. 56):**
- Proxy appointment must be in writing and signed (by hand or digitally; typed/script fonts not acceptable)
- Must name a specific individual as proxy (not "chair" or "any council member")
- May be limited to a specific meeting, specific resolution, or general (time-limited)
- Proxy stands in place of the appointor and can do everything the appointor can do (vote, move motions, discuss) unless limited in the appointment document
- There is no limit in the SPA on how many proxies one person can hold (but bylaws may limit this)

**Portal Proxy Features:**
- Downloadable/fillable proxy form (PDF)
- Digital proxy form with electronic signature capability
- Proxy submission and verification workflow
- Pre-meeting proxy registry visible to council
- Proxy holder attendance tracking (must be present to exercise proxy)
- Validation: reject proxies that name "chair" or leave proxy holder blank

#### Electronic Voting / Electronic Attendance

**Legal Framework (SPA s. 49, as amended November 2022):**
- As of November 24, 2022, ALL strata corporations in BC may hold AGMs and SGMs with electronic attendance -- no bylaw required.
- The strata council chooses the meeting format (fully electronic, hybrid, or in-person only).
- Electronic participants are deemed "present in person."
- The electronic method must allow all participants to communicate with each other during the meeting.
- Meeting notice must include instructions for electronic participation.

**Important Limitation:** Participants attending electronically are NOT entitled to request a secret ballot. Only those present in person may request a secret ballot.

**Portal Electronic Voting Features:**
- Integrated video conferencing (or link to external platform like Zoom)
- Real-time electronic voting during meetings (yes/no/abstain buttons)
- Electronic vote tally that automatically calculates results against the applicable threshold
- Identity verification for electronic participants (login-based)
- Electronic hand-raising for motions and discussion
- Screen sharing for agenda items and documents
- Recording capability (with appropriate privacy notices)
- Accessibility: large fonts, high contrast, audio-only fallback option

### 6.2 Voting Between Meetings

The SPA does not generally provide for voting between meetings for general resolutions. However:
- Council members may vote on council business between meetings if bylaws permit
- Written resolutions can be passed outside of meetings only for AGM waiver purposes (requires unanimous consent)

### 6.3 Vote Counting Rules

**Critical calculation details the portal must implement:**

- **Majority vote:** More than 50% of votes cast by eligible voters present (in person, electronically, or by proxy) who have not abstained.
- **3/4 vote:** At least 75% of votes cast by eligible voters present who have not abstained. Abstentions do NOT count as "no" votes -- they are excluded from the calculation entirely.
- **80% vote:** At least 80% of ALL the strata corporation's votes (not just those present). This is calculated against the total voting power of the entire strata corporation.
- **Unanimous vote:** All owners must vote in favor (not just those present).

**Example for a 12-building strata with 60 lots:**
- Quorum (default): 20 votes (1/3 of 60)
- If 40 voters present and 5 abstain on a 3/4 vote resolution: need 27 of 35 voting (not 27 of 40)
- For 80% resolution: need 48 of 60 total votes regardless of attendance
- For unanimous: need all 60 votes in favor

---

## 7. Action Item Tracking from Meetings

### 7.1 Why Action Item Tracking Matters for Strata

Strata governance generates significant follow-up work: maintenance tasks, bylaw filings, vendor contracts, communications to owners, insurance renewals, and more. Without systematic tracking, items fall through the cracks.

### 7.2 Recommended Action Item Features

**Capture:**
- Action items created directly from meeting minutes
- Each item linked to the meeting, agenda item, and/or resolution that generated it
- Fields: description, assigned to (council member or manager), due date, priority, status
- Ability to create sub-tasks for complex items

**Tracking:**
- Dashboard view of all open action items across all meetings
- Filter by: assignee, meeting, status, priority, due date
- Overdue item alerts sent to assignee and council chair
- Status updates: Not Started, In Progress, Blocked, Complete
- Comment/note capability for progress updates

**Reporting:**
- Action item status report auto-generated for each council meeting agenda
- "Business arising from previous minutes" section pre-populated with outstanding items
- Completion rate metrics over time
- Annual summary of action items for AGM report

**Accountability:**
- Email/portal reminders for upcoming due dates (7 days, 3 days, 1 day)
- Escalation to council chair for items overdue by more than 2 weeks
- Historical record: who was assigned, original due date, actual completion date

### 7.3 Integration with Resolution Tracking

When a resolution passes, the portal should:
1. Prompt the chair/secretary to create implementation action items
2. Link those action items back to the resolution
3. Track resolution status based on completion of all linked action items
4. For bylaw amendments: create automatic action item for filing with Land Title Office

---

## 8. Calendar Integration Considerations for Elderly Users

### 8.1 Design Principles for Ages 60-80

**Simplicity First:**
- Meeting calendar should be the portal landing page or prominently featured
- Large, clear date/time display with day-of-week spelled out (e.g., "Wednesday, March 15, 2026 at 2:00 PM")
- Avoid jargon like "iCal," "CalDAV," or "sync" -- use plain language
- Month-view calendar with clear meeting indicators

**Accessibility:**
- Minimum 16px base font size, scalable to 24px+
- High contrast colors (WCAG AAA)
- Avoid reliance on color alone (use icons + text labels)
- Large click/tap targets (minimum 44x44px per WCAG 2.1)
- Keyboard navigable for users who cannot use a mouse

**Notification Preferences:**
- Let users choose their preferred reminder method: email, phone call, SMS, or portal only
- Default to multiple reminders (1 week, 3 days, 1 day before)
- Time-of-day preference for reminders (e.g., "send reminders at 10 AM")
- Option for a family member or caretaker to receive copies of notifications

### 8.2 Calendar Export and Integration

**Supported Formats:**
- .ics file download (works with Apple Calendar, Google Calendar, Outlook)
- "Add to Google Calendar" one-click button
- "Add to Apple Calendar" one-click button
- Direct email with calendar attachment

**Implementation Notes:**
- Do NOT require users to "subscribe" to a calendar feed (too complex for target demographic)
- Provide one-click "Add to my calendar" per meeting event
- Include all meeting details in the calendar event: location, electronic joining instructions, agenda link
- Send calendar updates if meeting details change

### 8.3 Physical Calendar Support

Given the age demographic and Salt Spring Island location:
- Printable monthly calendar view (print-friendly CSS)
- Option to receive printed meeting schedule by mail (quarterly or monthly)
- Large-print PDF calendar for refrigerator posting
- Consider integration with community bulletin boards

---

## 9. Historical Meeting Archive and Search

### 9.1 Legal Retention Requirements

- **Minutes:** Must be retained for a minimum of 6 years (SPA s. 35).
- **Financial records:** 6 years.
- **Best Practice:** Retain all meeting records indefinitely in digital archive (storage is cheap).

### 9.2 Archive Structure

**By Meeting Type:**
- AGM Archive: [Year] > [Date] > Agenda, Minutes, Financial Statements, Resolutions, Attachments
- SGM Archive: [Year] > [Date] > Agenda, Minutes, Resolutions, Attachments
- Council Meeting Archive: [Year] > [Date] > Agenda, Minutes, Action Items

**By Topic/Tag:**
- Tag meetings and resolutions by topic: Budget, Bylaws, Maintenance, Insurance, CRF, Elections, etc.
- Cross-reference: e.g., "Show me all meetings where roof maintenance was discussed"

### 9.3 Search Features

- **Full-text search** across all minutes, agendas, and resolutions
- **Date range filter:** "Show meetings from 2023-2025"
- **Meeting type filter:** AGM, SGM, Council
- **Resolution status filter:** Passed, Failed, Pending implementation
- **Vote type filter:** Majority, 3/4, 80%, Unanimous
- **Keyword/tag search:** "insurance," "special levy," "bylaw amendment"
- **Lot-specific search:** "Show all items related to SL 42" (useful for bylaw enforcement history)

### 9.4 Access Controls

- **All owners:** Can view AGM minutes, SGM minutes, council meeting minutes (non-confidential portions), financial statements, and resolution records.
- **Council members:** Additional access to in-camera minutes, correspondence, and enforcement records.
- **Strata manager:** Full access.
- **Prospective buyers / realtors:** Access to Form B Information Certificate package (most recent 2 years of minutes, current budget, CRF report, etc.) -- this could be a separate, controlled access path.

### 9.5 Digitization of Historical Records

For a strata corporation with existing paper records:
- Bulk scan and OCR of historical minutes
- Manual tagging of key topics/resolutions from scanned documents
- Phased approach: start with most recent 6 years (legal requirement), then work backwards
- Metadata entry: date, meeting type, key resolutions, attendees

---

## 10. Quorum Tracking and Compliance

### 10.1 BC Quorum Rules

**Default Quorum (unless bylaws specify otherwise):**
- 1/3 of the strata corporation's votes, present in person or by proxy.
- For strata corporations with fewer than 4 lots or fewer than 4 owners: 2/3 of votes.

**For a 60-lot strata corporation (12 buildings):**
- Default quorum = 20 votes (1/3 of 60)
- This assumes one-lot-one-vote; if a Schedule of Voting Rights (Form W) exists, the calculation may differ.

**Electronic Attendance Counts:**
- Persons attending by electronic means are deemed present in person.
- They count toward quorum.

### 10.2 Adjourned Meeting Rules (SPA s. 48)

This is critical for the portal to implement correctly:

1. **First attempt:** If quorum is not present within 30 minutes of the scheduled start time, the meeting is automatically adjourned to the same day, next week, same time, same place.
2. **Second attempt (adjourned meeting):** If quorum is still not present within 30 minutes, the eligible voters who ARE present (in person, electronically, or by proxy) ARE deemed to constitute quorum.

**Portal Implementation:**
- Pre-meeting quorum check based on RSVPs + proxy submissions
- Live quorum tracker at meeting check-in (shows count in real-time)
- 30-minute countdown timer if quorum not met
- If quorum fails: automatic scheduling of adjourned meeting (same day next week)
- Auto-generated notice for the adjourned meeting
- At adjourned meeting: system notes that quorum is deemed met by those present
- All of this recorded in the minutes automatically

### 10.3 Quorum Dashboard Features

**Pre-Meeting View:**
```
UPCOMING AGM - March 15, 2026

Total Eligible Votes: 60
Quorum Required: 20 (1/3)

RSVPs Received:
  Attending in person:     12
  Attending electronically: 8
  Sending proxy:            5
  Not attending:            3
  No response:             32

Projected Quorum: 25 / 20 required  [GREEN - QUORUM LIKELY]
```

**Live Meeting View:**
```
MEETING IN PROGRESS - Quorum Status

Checked In (In Person):    14
Checked In (Electronic):    9
Valid Proxies Verified:      4
                           --
Total Present:              27 / 20 required

[QUORUM CONFIRMED at 2:05 PM]
```

### 10.4 Quorum Compliance Alerts

- **7 days before meeting:** If RSVP count is below quorum threshold, send reminder to all non-respondents
- **3 days before meeting:** If still below, alert council chair to take action (personal outreach)
- **Day of meeting:** Real-time counter with clear visual indicators
- **At 30-minute mark:** System triggers adjournment workflow if quorum not met
- **Historical tracking:** Record quorum achievement/failure rate over time to identify patterns

---

## Summary of Key Portal Features by Priority

### Must-Have (Legal Compliance)

1. Meeting scheduling with enforced BC notice periods (14 days / 28 days)
2. Notice distribution to all required parties (owners, mortgagees, assigned tenants)
3. Agenda builder with required AGM items and resolution wording
4. Vote threshold calculator (majority, 3/4, 80%, unanimous)
5. Quorum tracker with adjourned meeting workflow
6. Minute recording with vote results
7. Proxy form management and verification
8. Electronic meeting attendance support (no bylaw required since Nov 2022)
9. 6-year document retention
10. 2-week council minute distribution deadline tracking
11. One-week implementation hold for 3/4 resolutions passed with < 50% total votes
12. Privacy-compliant minutes (PIPA - lot numbers, not names)

### Should-Have (Good Governance)

1. Resolution lifecycle tracking (proposed through implemented)
2. Action item tracking with assignments and due dates
3. RSVP system with quorum projection
4. Full-text search across meeting archives
5. Owner requisition workflow (20% petition for SGM or agenda items)
6. Printable calendars and large-print documents
7. Multiple notification channels (email, SMS, portal)
8. Draft/review/approve workflow for minutes

### Nice-to-Have (Enhanced Experience)

1. Integrated video conferencing
2. Live electronic voting during meetings
3. Calendar integration (iCal export, Google/Apple one-click add)
4. Family member / caretaker notification forwarding
5. Historical document digitization tools (OCR scanning)
6. AI-assisted minute transcription from meeting recordings
7. Annual governance compliance report generation
8. Mobile-optimized meeting attendance on tablets

---

## Sources and References

- [BC Government: Conducting an AGM or SGM](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/meetings-and-voting/conducting-a-general-meeting-agm-or-sgm)
- [BC Government: Preparing for a General Meeting](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/meetings-and-voting/preparing-for-a-general-meeting)
- [BC Government: Strata Council Meetings](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/meetings-and-voting/council-meetings)
- [BC Government: Types of Strata Voting](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/meetings-and-voting/types-of-voting)
- [BC Government: The Strata Voting Process](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/meetings-and-voting/voting-process)
- [BC Government: Information and Record Keeping](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/information-and-record-keeping)
- [VISOA: Council Meetings and Minutes](https://visoa.bc.ca/resources/council-meetings-and-minutes/)
- [VISOA: Getting Ready for an AGM or SGM](https://visoa.bc.ca/resources/getting-ready-for-an-agm-or-sgm/)
- [VISOA: Voting and Proxies at General Meetings](https://visoa.bc.ca/resources/voting-and-proxies-at-general-meetings/)
- [CHOA: Guidelines for Strata Council Meetings](https://choa.bc.ca/wp-content/uploads/400-500-Guidelines-for-strata-council-meetings-and-communications-September-2022.pdf)
- [CHOA: 3/4 Vote Quick Reference Sheet](https://choa.bc.ca/wp-content/uploads/pdf/400/400-002%20Three%20Quarter%20Quick%20Reference%20March%202015.pdf)
- [CHOA: Voting Rights and Voting Thresholds](https://www.choa.bc.ca/wp-content/uploads/600-010-Voting-Rights-and-Voting-Thresholds-2019.pdf)
- [CWilson: Electronic Meetings - No Bylaw Required](https://www.cwilson.com/no-bylaw-required-the-covid-19-pandemic-strata-corporations-and-electronic-meetings/)
- [BC Strata Property Act (SBC 1998, c. 43)](https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/98043_00)
- [Land Title Practice Manual: Notice Requirements](https://ltpm.ltsa.ca/45-notice-requirements-annual-or-special-general-meeting)
