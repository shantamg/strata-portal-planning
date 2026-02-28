# Document Management for a BC Strata Management Portal

## Research Report -- Salt Spring Island Strata Corporation (12 Buildings)

---

## 1. Document Types Required for a BC Strata Corporation

The BC Strata Property Act (SPA), specifically Section 35 and Regulation 4.1, mandates that strata corporations prepare and retain specific categories of records. For the Salt Spring Island strata portal, the following document types must be stored and managed:

### 1.1 Governing Documents
- **Registered strata plan** and any amendments filed at the Land Title Office
- **Bylaws** (both registered and pending amendments not yet filed)
- **Rules** adopted by the strata council
- **Copy of the Strata Property Act** and current regulations
- **Disclosure statements** from the owner developer (original)

### 1.2 Financial Documents
- **Annual budgets** (current and previous years)
- **Financial statements** (annual; must be included in AGM notice packages)
  - Opening and current balance in the operating fund
  - Opening and current balance in the contingency reserve fund (CRF)
  - Income details from all sources (except special levies)
  - Expenditure details from both operating fund and CRF
- **Books of account** showing money received and spent with reasons
- **Bank statements**, cancelled cheques, and certificates of deposit
- **Income tax returns**
- **Special levy notices and records**

### 1.3 Insurance Documents
- **Property insurance certificates** covering common property, common assets, buildings, and original fixtures
- **Liability insurance certificates**
- **Directors and officers (D&O) insurance policies**
- **Insurance claim records and correspondence**
- Insurance summaries (required attachment to Form B Information Certificates)

### 1.4 Meeting and Governance Documents
- **Annual General Meeting (AGM) minutes** with voting results
- **Special General Meeting (SGM) minutes** with voting results
- **Strata council meeting minutes**
- **AGM notice packages** (budget, financial statements, depreciation report)
- **Proxies and voting cards**
- **Meeting waivers and written consents**
- **Election records** (council member nominations, results)

### 1.5 Depreciation Reports
- **Depreciation reports** (required every 5 years for stratas with 5+ lots)
  - Physical component inventory based on on-site visual inspection
  - 30-year maintenance cost summary
  - Financial forecast with at least 3 cash-flow funding models for the CRF over 30 years
  - Qualifications of the preparer and any E&O insurance held
- Note: As of July 1, 2024, strengthened requirements apply. Stratas outside Metro Vancouver, Capital Regional District, and Fraser Valley must obtain new reports by July 1, 2027.

### 1.6 Form B and Form F Certificates
- **Form B (Information Certificate)**: Discloses strata lot and corporation information for buyers. Must be provided within 7 days of request. Maximum fee: $35 plus $0.25/page for copies. Must attach: current rules, budget, most recent depreciation report, insurance summary, any indemnity agreements, and unregistered bylaw amendments.
- **Form F (Certificate of Payment)**: Confirms the owner has paid all amounts owing. Required for property transfers at the Land Title Office. Must be provided within 7 days. Maximum fee: $15.
- **Form K**: Generated when tenants are added to records.

### 1.7 Maintenance and Building Records
- **Repair and maintenance reports** for common property
- **Contractor agreements and service contracts** (elevator, waste removal, landscaping, etc.)
- **Work orders and completion records**
- **Building permit plans** (from original construction)
- **Electrical planning reports**
- **Engineer and risk management reports**
- **Equipment manuals, warranties, and technical documentation**
- **Building inspection reports**

### 1.8 Correspondence and Administrative Records
- **All correspondence** sent or received by the strata corporation and council
- **Complaint records and dispute documentation**
- **Arbitrator and judge decisions** involving the corporation
- **Legal opinions** obtained by the corporation
- **Common property resolutions** (e.g., Section 218 resolutions)

### 1.9 Owner and Resident Records
- **List of strata council members** with contact information
- **Owner registry** with addresses, lot numbers, parking/storage assignments
- **Mortgagee names and addresses** (Form C filers)
- **Tenant names** and assigned rights
- **Registration lists and voting cards**

---

## 2. Document Versioning and Access Control Best Practices

### 2.1 Versioning Strategy for a Small Community Portal

For a 12-building strata with elderly owners, the versioning system must be simple and transparent:

**Recommended Approach -- Simple Version History:**
- Store each document upload as an immutable version with a timestamp and uploader name
- Display the "current" version prominently, with a collapsible "Previous Versions" section
- Use clear date-based labels (e.g., "Bylaws -- Amended January 15, 2026") rather than version numbers (v1, v2, v3)
- Automatically archive superseded versions rather than deleting them
- Maintain an audit trail showing who uploaded, when, and what changed (brief description)

**Version Control Rules:**
- Governing documents (bylaws, rules): Every amendment creates a new version; all previous versions are permanently archived
- Financial documents: Each fiscal year is a distinct document, not a version of the same document
- Meeting minutes: Approved minutes replace draft minutes; both are retained
- Insurance certificates: New policy period replaces previous; expired certificates are archived
- Depreciation reports: Each report is a distinct document tied to its preparation date

**What to Avoid:**
- Complex branching or merging systems (confusing for elderly users)
- Version numbers without context (use dates instead)
- Allowing document deletion by anyone other than the administrator
- Overwriting files without creating a version history entry

### 2.2 Access Control Model

For a self-managed strata with 12 buildings, implement a straightforward role-based access control (RBAC) system:

**Role Definitions:**

| Role | Description | Permissions |
|------|-------------|-------------|
| **Administrator** | Portal administrator (typically 1-2 tech-savvy council members) | Full access: upload, edit, delete, manage users, configure system |
| **Council Member** | Current strata council members | Upload documents, view all documents, manage maintenance records |
| **Owner** | Registered strata lot owners | View all non-restricted documents, download, print, request Form B/F |
| **Tenant** | Assigned tenants with rights | View bylaws, rules, meeting minutes, notices, and maintenance schedules |
| **Public/Buyer** | Prospective buyers via Form B | Access only to Form B package (generated on request) |

**Access Control Rules:**
- All owners can view bylaws, rules, meeting minutes, budgets, financial statements, depreciation reports, insurance summaries, and general correspondence
- Personal financial information (individual unit levies, arrears) is visible only to the owner of that unit and council members
- Draft documents (e.g., draft minutes pending approval) should be visible only to council members until approved
- The SPA requires that documents cannot be redacted when provided to owners
- Maximum fee for copies: $0.25 per page; inspection must be free of charge
- Owners must be able to access bylaws/rules within 1 week of request, and other records within 2 weeks

**Privacy Compliance (PIPA):**
- Personal contact information of owners and tenants must be protected
- Access to owner/tenant registries should be limited to council members and authorized parties
- The portal must comply with BC's Personal Information Protection Act (PIPA)

---

## 3. Document Categorization and Taxonomy

### 3.1 Recommended Top-Level Categories

Based on best practices for information architecture (broad and shallow, 7-12 top-level categories, no more than 2 levels deep), the following taxonomy is recommended:

```
1. Bylaws & Rules
   - Current Bylaws
   - Bylaw Amendment History
   - Current Rules
   - Rule Amendment History

2. Financial Records
   - Annual Budgets
   - Financial Statements
   - Special Levies
   - Tax Returns
   - Bank Statements & Receipts

3. Meeting Minutes
   - Annual General Meetings
   - Special General Meetings
   - Council Meetings

4. Insurance
   - Current Policies
   - Insurance Certificates
   - Claim Records
   - Expired Policies (Archive)

5. Depreciation Reports
   - Current Report
   - Previous Reports

6. Building & Maintenance
   - Maintenance Reports
   - Contractor Agreements
   - Building Plans & Permits
   - Equipment Manuals & Warranties
   - Inspection Reports

7. Forms & Certificates
   - Form B (Information Certificates)
   - Form F (Payment Certificates)
   - Other Strata Forms

8. Notices & Correspondence
   - Council Notices to Owners
   - Owner Correspondence
   - External Correspondence

9. Legal Documents
   - Court & Tribunal Decisions
   - Legal Opinions
   - Common Property Resolutions
   - Strata Plan & Amendments

10. Owner Information
    - Contact Lists (restricted access)
    - Parking & Storage Assignments
```

### 3.2 Taxonomy Design Principles

- **Flat hierarchy**: Maximum 2 levels deep. Elderly users struggle with deeply nested folder trees.
- **Plain language labels**: Use "Meeting Minutes" not "Governance Documentation." Use "Building & Maintenance" not "Facilities Management."
- **Consistent naming convention**: `[Document Type] - [Date or Period] - [Brief Description]` (e.g., "AGM Minutes - 2026-01-15 - Annual General Meeting")
- **No overlapping categories**: Each document belongs in exactly one category. For example, the depreciation report goes in "Depreciation Reports," not also in "Financial Records."
- **Date ordering within categories**: Most recent documents appear first.
- **Color-coded categories**: Assign a distinct color to each top-level category for quick visual identification.

### 3.3 Metadata Tags

In addition to the folder structure, each document should carry metadata for search and filtering:

- **Document type** (e.g., "Minutes," "Budget," "Insurance Certificate")
- **Date** (document date, not upload date)
- **Fiscal/calendar year** (e.g., "2025-2026")
- **Building** (if applicable to a specific building among the 12)
- **Status** (Current, Archived, Draft)
- **Uploaded by** (name of the council member or administrator)

---

## 4. Search and Retrieval for Non-Technical Elderly Users (60-80 Age Range)

### 4.1 Core UX Principles from Research

Research from the Nielsen Norman Group, Smashing Magazine, and accessibility experts identifies these critical design requirements for users aged 60-80:

**Visual Design:**
- Minimum 16px base font size; recommend 18px for body text
- High contrast ratios (minimum WCAG AA: 4.5:1 for normal text, 3:1 for large text)
- Avoid low-contrast color combinations (grey on white, light blue on white)
- Large, clearly labeled buttons (minimum 44x44px touch targets)
- Generous whitespace and padding between interactive elements

**Navigation:**
- Simple, consistent navigation that does not change between pages
- Breadcrumb trails showing the user's current location (e.g., Home > Meeting Minutes > AGM 2025)
- Avoid deep navigation requiring more than 2-3 clicks to reach any document
- Prominent "Home" button always visible
- No auto-play carousels, animations, or content that moves unexpectedly

**Cognitive Load:**
- Progressive disclosure: Show the most important information first, with optional "Show more" for details
- Plain language at a 6th-8th grade reading level
- Icons always paired with text labels (never icons alone)
- Clear, actionable error messages ("We could not find that document. Try browsing the categories below." not "Error 404")
- Helpful tooltips and contextual guidance

### 4.2 Search Interface Design

**Primary Search:**
- Large, prominent search bar at the top of every page
- Placeholder text: "Search for documents (e.g., meeting minutes, budget 2025)"
- Search should work with natural language queries, partial matches, and common misspellings
- Full-text search across document names, descriptions, and PDF content
- Search results displayed as a simple list with document name, category, date, and a brief description

**Filtered Browsing (Recommended Primary Method for Elderly Users):**
- Large category tiles/cards on the main page, each with a label and icon
- Click a category to see all documents in that category, sorted by date (newest first)
- Simple date-range filter (dropdown: "This Year," "Last Year," "All Time")
- Building filter (dropdown listing all 12 buildings, plus "All Buildings")

**Search Results Display:**
- Show document name, category (color-coded), date, and file size
- One-click to preview the document (in-browser PDF viewer)
- Clear "Download" and "Print" buttons with text labels
- Show "No results found" with suggestions to browse categories instead
- Limit results to 10-20 per page with simple "Next" and "Previous" buttons

### 4.3 Accessibility Features

- Screen reader compatibility (ARIA labels, semantic HTML)
- Keyboard navigation for all features
- Adjustable text size controls (A / A+ / A++ button in the header)
- High-contrast mode toggle
- "Print this page" button on every document view
- Support for browser zoom up to 200% without layout breaking

---

## 5. File Format Considerations

### 5.1 Storage and Display Formats

**PDF as the Standard Format:**
- All official documents should be stored and distributed as PDF files
- PDFs preserve formatting, are universally readable, and are printable
- PDFs comply with the SPA requirement to provide copies (digital equivalent of paper)
- Use PDF/A format for long-term archival of permanent records

**PDF Accessibility (PDF/UA and WCAG 2.1 AA):**
- Generated PDFs should be tagged for accessibility (headings, reading order, alt text for images)
- Text must be selectable (not scanned images without OCR)
- Minimum font size of 12pt within PDF documents
- Adequate contrast within PDF content

**Supported Upload Formats:**
- Accept PDF, DOCX, XLSX, JPG, and PNG for uploads
- Automatically convert DOCX and XLSX to PDF for viewing (retain original for download)
- Scanned paper documents should be OCR-processed for searchability

### 5.2 PDF Generation

The portal should be capable of generating the following PDFs:
- **Form B packages**: Auto-assembled from current bylaws, rules, budget, depreciation report, and insurance summary
- **Form F certificates**: Generated from the financial system with current payment status
- **Meeting notice packages**: Compiled AGM/SGM notice with agenda, budget, and proxy form
- **Document bundles**: Allow council to select multiple documents and generate a single combined PDF for distribution

### 5.3 Printability

Given the demographic (60-80 age range), robust print support is essential:
- Every document page should have a "Print" button
- Print stylesheets that produce clean, readable output
- Option to print document listings (e.g., "Print list of all meeting minutes")
- Letter-size (8.5" x 11") formatting for all generated documents
- Clear page headers and footers with document title and page numbers

---

## 6. Retention Policies by Document Type

Based on the BC Strata Property Act requirements, supplemented by best practices:

### 6.1 Permanent Retention (Never Delete)

| Document Type | Legal Basis |
|---------------|-------------|
| Registered strata plan and amendments | SPA Reg. 4.1 |
| Building permit plans | SPA Reg. 4.1 |
| Disclosure statements (owner developer) | SPA Reg. 4.1 |
| Depreciation reports (all versions) | SPA Reg. 4.1 |
| Common property resolutions (Section 218) | SPA Reg. 4.1 |
| Arbitrator and judge decisions | SPA Reg. 4.1 |
| Legal opinions | SPA Reg. 4.1 |
| Repair and maintenance reports | SPA Reg. 4.1 |
| Electrical planning reports | SPA Reg. 4.1 |
| Equipment manuals, warranties, technical docs | SPA Reg. 4.1 |
| Contractor and consultant information | SPA Reg. 4.1 |
| Bylaws and bylaw amendments (all versions) | Best practice |

### 6.2 Minimum 6-Year Retention

| Document Type | Legal Basis |
|---------------|-------------|
| Meeting minutes (AGM, SGM, council) with voting results | SPA s.35 |
| Books of account with receipts and expenditures | SPA s.35 |
| Annual budgets and financial statements | SPA s.35 |
| Income tax returns | SPA s.35 |
| Bank statements, cancelled cheques, deposit certificates | SPA s.35 |
| Form B Information Certificates (issued copies) | SPA s.35 |
| Meeting waivers and written consents | SPA s.35 |
| Contracts and insurance policies (6 years after expiration) | SPA s.35 |
| Owner developer financial records (if applicable) | SPA s.35 |

### 6.3 Minimum 2-Year Retention

| Document Type | Legal Basis |
|---------------|-------------|
| All correspondence sent or received | SPA s.35 |

### 6.4 Recommended Extended Retention (Beyond Minimums)

For a self-managed strata, it is strongly recommended to exceed the legal minimums:

- **Correspondence**: Keep for 6 years (not just 2), as disputes and litigation can reference older correspondence
- **Meeting minutes**: Keep permanently (storage cost is negligible for digital records)
- **Financial records**: Keep for 10 years (aligns with CRA audit window for certain situations)
- **Insurance policies**: Keep permanently (historical coverage questions can arise decades later)
- **All records during litigation**: Suspend any retention schedule for documents related to pending or threatened legal proceedings (litigation hold)

### 6.5 Automated Retention Management

The portal should implement:
- **Retention flags** on each document type with the minimum retention period
- **Alerts to administrators** when documents approach their retention expiry (e.g., "The following correspondence items are approaching their 2-year minimum retention. Review before archival.")
- **No automatic deletion**: Documents should never be auto-deleted. Instead, flag them for review by an administrator.
- **Permanent archive storage**: Expired documents move to an "Archive" section rather than being deleted, given the negligible cost of digital storage.

---

## 7. Notification Systems for New Documents

### 7.1 Notification Types

| Event | Who Gets Notified | Priority |
|-------|-------------------|----------|
| New document uploaded (general) | All owners | Normal |
| AGM/SGM notice package published | All owners | High |
| New bylaw or rule adopted | All owners and tenants | High |
| Budget or financial statement published | All owners | Normal |
| New depreciation report published | All owners | High |
| Insurance certificate updated | All owners | Normal |
| Council meeting minutes approved | All owners | Low |
| Form B/F requested | Council members only | Normal |
| Maintenance notice (specific building) | Owners in that building | Normal |
| Document approaching retention review | Administrators only | Low |

### 7.2 Notification Delivery Methods

Given the elderly demographic, multiple channels are essential:

**Email Notifications (Primary):**
- Clear, simple HTML email with large text
- Subject line format: "[Strata Name] New Document: [Document Title]"
- Email body includes: Document title, category, brief description, and a large "View Document" button
- Direct link to the document in the portal
- Unsubscribe option per notification type (not global unsubscribe)

**In-Portal Notifications:**
- Bell icon with a red badge showing unread count on the portal dashboard
- Notification panel listing recent document uploads with links
- "Mark all as read" button

**Optional: Printed Mail for Critical Notices:**
- For legally required notices (AGM packages, special levy notices), the portal should support generating print-ready packages for physical mailing
- This is a regulatory requirement under the SPA for certain notices and serves owners who may not regularly check email or the portal

### 7.3 Notification Preferences

Allow each owner to configure:
- **Frequency**: Immediate, daily digest, or weekly digest
- **Types**: Opt in/out per notification category (but legally required notices cannot be opted out of)
- **Delivery method**: Email, portal only, or both

### 7.4 Design Considerations for Elderly Users

- Email notifications should be plain and readable (no complex layouts, minimal images)
- Use a recognizable sender name (the strata corporation name, not a generic "noreply" address)
- Include a phone number or contact for owners who have trouble accessing the portal
- Provide a summary of all documents published in the past month as a recurring monthly digest (even for owners who do not log in regularly)

---

## 8. Existing Strata Document Management Solutions

### 8.1 BC-Specific Solutions

#### StrataPress (Simple Strata Solutions, Inc.)
**Focus:** Document management and automated Form B/F sales for BC stratas.

**Strengths:**
- Purpose-built for BC Strata Property Act compliance
- Automated Form B and Form F certificate generation and sales
- Centralized document management (minutes, bylaws, notices, financials)
- Owner portal with secure login and document access
- Automated email notifications when new documents are posted
- Hosted on Microsoft Azure data centers in Canada (Toronto/Montreal)
- Pricing for self-managed stratas: $10-15/unit/year

**Weaknesses:**
- Primary focus is on document sales to third parties (realtors, lawyers), not on owner-facing portal experience
- Limited maintenance tracking and work order management
- No meeting management or voting features
- Interface designed for property managers; may not be as intuitive for elderly self-managed council members

#### PowerStrata (Power Strata Systems, North Vancouver)
**Focus:** Cloud-based strata management with website hosting for BC stratas.

**Strengths:**
- BC-specific compliance features
- Cloud-based document storage with multi-user portal and different access levels
- Maintenance tracking (routine and preventive)
- Low cost ($35/month for a 25-unit strata)
- Testimonials from BC strata industry leaders (including CHOA executive endorsement)
- Localized data centers

**Weaknesses:**
- Limited publicly available feature documentation
- Unclear mobile/responsive design capabilities
- No publicly listed integration options
- Training and onboarding process not well documented
- Limited information about search and accessibility features

#### eStrataHub
**Focus:** Self-managed strata corporation tools.

**Strengths:**
- Designed specifically for self-managed stratas
- Document storage and sharing capabilities
- BC regulatory compliance features

**Weaknesses:**
- Smaller platform with less market visibility
- Limited feature set compared to larger platforms
- Less community support and documentation available

### 8.2 General Strata/HOA Platforms

#### BuildingLink
**Strengths:**
- Strong document management (rated 9.3/10 on G2)
- User-friendly interface praised by reviewers
- Comprehensive feature set including package tracking, amenity booking
- Established market presence

**Weaknesses:**
- Not BC-specific; lacks Form B/F automation
- Pricing oriented toward larger managed properties
- Overkill for a small self-managed strata
- North American focus but not tailored to BC legislation

#### Condo Control
**Strengths:**
- Document management rated 9.3/10 (matching BuildingLink)
- Free document storage for basic plans
- Communication tools integrated with document management
- Canadian company with understanding of Canadian strata/condo law

**Weaknesses:**
- Document management interface rated less user-friendly than BuildingLink
- Designed for managed properties, not self-managed
- Feature complexity can overwhelm non-technical users
- Monthly subscription model may be expensive for small self-managed stratas

#### MYBOS
**Strengths:**
- Comprehensive strata-specific functionality
- Stores bylaws, meeting minutes, and levy information securely
- Centralized, searchable document system
- Historical records accessible for AGMs, audits, and owner requests
- Strong maintenance and contractor compliance tracking

**Weaknesses:**
- Australian origin; BC compliance features would need verification
- Pricing and availability for Canadian market unclear
- May be over-featured for a small 12-building strata
- Learning curve for non-technical administrators

### 8.3 Analysis: What Existing Solutions Do Well and Poorly

**Common Strengths Across Platforms:**
- Centralized cloud storage eliminates the problem of lost records during council transitions
- PDF document handling is universally supported
- Role-based access control is available in most platforms
- Email notifications for new documents are standard

**Common Weaknesses Relevant to This Project:**
1. **Poor accessibility for elderly users**: None of the reviewed platforms explicitly advertise WCAG compliance or senior-friendly design. Interfaces are designed for property managers in their 30s-50s, not 70-year-old self-managed council members.
2. **Limited offline/print support**: Most platforms assume constant internet access and screen-based reading, which does not suit elderly users who prefer printed documents.
3. **Over-complexity**: Platforms like MYBOS, BuildingLink, and Condo Control offer features (package tracking, amenity booking, violation tracking) that are irrelevant for a 12-building Salt Spring Island strata and add interface clutter.
4. **Self-management gaps**: Most platforms are designed for professional property management companies, not volunteer council members. The administration interfaces assume familiarity with property management software.
5. **Form B/F automation**: Only StrataPress offers robust Form B/F generation. Other platforms require manual assembly of these legally required packages.
6. **Search limitations**: Most platforms offer basic filename/folder browsing but lack full-text PDF search, which is critical for finding information within meeting minutes or financial statements.
7. **Retention management**: No reviewed platform offers automated retention period tracking or alerts. Document lifecycle management is entirely manual.
8. **Cost structure**: Monthly per-unit fees can be excessive for a small strata that only needs document management and basic communication, not a full property management suite.

---

## 9. Recommendations for the Salt Spring Island Strata Portal

### 9.1 Build vs. Buy Decision Factors

Given the analysis of existing solutions, a custom-built portal has significant advantages for this specific use case:

**Reasons to Build Custom:**
- No existing solution adequately serves elderly users (60-80) with accessibility-first design
- The 12-building strata's needs are simpler than what commercial platforms offer, but require BC-specific compliance features that generic platforms lack
- A custom portal can be optimized for the specific document taxonomy and workflows of this strata
- Long-term cost savings vs. perpetual subscription fees
- Full control over the user interface and experience
- Can be designed from the ground up for WCAG AA accessibility

**Reasons to Consider Existing Solutions:**
- Faster time to deployment
- No ongoing development/maintenance burden
- StrataPress + a simple shared drive could cover 80% of needs at low cost

### 9.2 Key Document Management Features to Implement

1. **Document upload with metadata**: Simple drag-and-drop upload with category selection, date picker, and optional description
2. **Automatic PDF conversion**: Convert uploaded DOCX/XLSX files to PDF for viewing
3. **Full-text search**: Index PDF content for searchable text within documents
4. **Version history**: Automatic versioning with date labels and previous version access
5. **Category-based browsing**: Large, clearly labeled category tiles as the primary navigation method
6. **Form B/F generation**: Automated assembly of Form B packages from stored documents; Form F generation from financial data
7. **Retention tracking**: Automated flags and administrator alerts based on document type retention periods
8. **Multi-channel notifications**: Email (with digest options), in-portal bell notifications, and print-ready notice generation
9. **Print-first design**: Every document view optimized for printing with clean print stylesheets
10. **Role-based access control**: Administrator, Council Member, Owner, and Tenant roles with appropriate permissions
11. **Audit trail**: Complete log of who uploaded, viewed, downloaded, and printed each document
12. **Building-specific filtering**: Tag documents by building for the 12-building complex
13. **Bulk download**: Allow owners to download all documents in a category as a ZIP file
14. **Mobile-responsive design**: Works on tablets and phones (many elderly users have iPads)

### 9.3 Technology Considerations

- **Storage**: Use cloud storage (e.g., AWS S3, Google Cloud Storage) with Canadian data residency
- **Search**: Implement full-text search using a search engine (e.g., Elasticsearch, Meilisearch) with OCR for scanned documents
- **PDF handling**: Use a server-side PDF library for generation, merging, and conversion
- **Backup**: Daily automated backups with 30-day retention; monthly backups retained for 1 year
- **Security**: HTTPS only, encrypted storage at rest, bcrypt password hashing, session management with timeout

---

## Sources

- [BC Government -- Information and Record Keeping in Stratas](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/information-and-record-keeping)
- [VISOA -- What Records Must the Strata Keep?](https://visoa.bc.ca/resources/what-records-must-the-strata-keep/)
- [BC Government -- Form B: Information Certificate](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/renting-buying-selling/buying-and-selling-strata/paperwork-for-buyers-and-sellers/form-b-information-certificate)
- [BC Government -- Form F: Certificate of Payment](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/renting-buying-selling/buying-and-selling-strata/paperwork-for-buyers-and-sellers/form-f-certificate-of-payment)
- [BC Government -- Depreciation Report Requirements](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/repairs-and-maintenance/depreciation-reports/depreciation-report-requirements)
- [CHOA -- Keeping Strata Corporation Records (April 2025)](https://choa.bc.ca/wp-content/uploads/400-014-Record-Keeping-April-2025.pdf)
- [BC Strata Property Act -- BC Laws](https://www.bclaws.gov.bc.ca/civix/document/id/complete/statreg/98043_04)
- [StrataPress -- Features](https://stratapress.com/features/)
- [PowerStrata](https://www.powerstrata.com/)
- [MYBOS -- Strata Management Software](https://mybos.com/strata-management-software/)
- [Condo Control -- Record Retention for Condos and HOAs](https://www.condocontrol.com/blog/record-retention-for-condos-and-hoas/)
- [Nielsen Norman Group -- UX Design for Seniors](https://www.nngroup.com/reports/senior-citizens-on-the-web/)
- [Smashing Magazine -- Guide to Designing for Older Adults](https://www.smashingmagazine.com/2024/02/guide-designing-older-adults/)
- [Toptal -- UI Design for Older Adults](https://www.toptal.com/designers/ui/ui-design-for-older-adults)
- [GovWebworks -- Senior-Friendly Digital Design](https://www.govwebworks.com/2025/09/03/senior-friendly-digital-design/)
- [WCAG PDF Techniques](https://www.w3.org/TR/WCAG20-TECHS/pdf)
