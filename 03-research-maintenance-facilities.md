# Maintenance & Facilities Management Features for Strata Portal

## Research Report for Salt Spring Island Strata Corporation (12 Buildings)

---

## Table of Contents

1. [Common Maintenance Categories](#1-common-maintenance-categories)
2. [Preventive Maintenance Scheduling](#2-preventive-maintenance-scheduling-best-practices)
3. [Work Order / Maintenance Request Workflows](#3-work-order--maintenance-request-workflows)
4. [Contractor Management Features](#4-contractor-management-features)
5. [Asset Register Requirements](#5-asset-register-requirements)
6. [Capital Works Fund / Contingency Reserve Fund Planning](#6-capital-works-fund--contingency-reserve-fund-planning-and-tracking)
7. [Emergency Maintenance Protocols](#7-emergency-maintenance-protocols)
8. [Inspection Scheduling and Tracking](#8-inspection-scheduling-and-tracking)
9. [Integration with Financial Tracking](#9-integration-with-financial-tracking)
10. [Depreciation Report Integration](#10-depreciation-report-integration)

---

## 1. Common Maintenance Categories

For a 12-building strata on Salt Spring Island, BC, maintenance falls into the following major categories. Given the island setting, logistics around contractor availability, material delivery (ferry schedules), and weather exposure (coastal climate) are important planning considerations.

### 1.1 Grounds and Landscaping
- Lawn mowing, edging, and seasonal care
- Tree pruning and hazard tree removal (critical on Salt Spring with mature forests)
- Drainage management and storm water systems
- Irrigation system maintenance
- Common garden and pathway upkeep
- Snow/ice removal (occasional but important for elderly residents)
- Invasive species management (common on Gulf Islands)
- Fencing and boundary maintenance

### 1.2 Building Envelope and Exterior
- Siding inspection and repair (wood, vinyl, or composite)
- Exterior painting and staining (typically on a 5-7 year cycle)
- Window and door seal inspection and replacement
- Caulking and weather sealing
- Foundation inspection and waterproofing
- Gutter and downspout cleaning and repair
- Fascia and soffit maintenance

### 1.3 Roofing
- Annual roof inspections (minimum twice yearly recommended)
- Shingle/membrane repair and replacement
- Moss and debris removal (significant concern in BC's wet climate)
- Flashing repair
- Skylight maintenance
- Gutter and drainage maintenance
- Roof lifecycle tracking (typically 20-30 year lifespan depending on material)

### 1.4 Plumbing
- Common area pipe inspection and repair
- Water heater maintenance (shared systems)
- Backflow preventer testing (annual requirement)
- Water shut-off valve testing
- Drain cleaning and maintenance
- Septic system maintenance (if applicable on Salt Spring)
- Well and water distribution system maintenance (common on Salt Spring)
- Hose bib winterization

### 1.5 Electrical
- Common area lighting maintenance and upgrades
- Electrical panel inspections
- Emergency lighting and exit sign testing
- Outdoor/pathway lighting
- Electric vehicle charging stations (if applicable)
- Surge protection systems
- Generator maintenance (if applicable)

### 1.6 HVAC and Mechanical
- Heating system servicing (annual)
- Heat pump maintenance (if applicable)
- Ventilation system cleaning and filter replacement
- Common area temperature management
- Fireplace/chimney inspection and cleaning

### 1.7 Fire Safety and Life Safety
- Fire alarm system testing and inspection (annual minimum)
- Fire extinguisher inspection and servicing (annual)
- Smoke detector testing and battery replacement
- Fire suppression system maintenance (sprinklers)
- Emergency exit signage and lighting
- Fire Safety Plan updates (required under BC Fire Code)
- Carbon monoxide detector maintenance

### 1.8 Pest Control
- Rodent prevention and control
- Insect treatment (carpenter ants, wasps significant on Salt Spring)
- Wildlife management (deer fencing, racoons)
- Seasonal pest inspections

### 1.9 Roads and Parking
- Parking lot/driveway maintenance and resurfacing
- Pothole repair
- Line painting
- Speed bumps and signage
- Drainage management

### 1.10 Common Amenity Areas
- Clubhouse/meeting room maintenance
- Mailbox area upkeep
- Garbage/recycling enclosure maintenance
- Storage areas
- Walkways and common paths (ADA/accessibility compliance)
- Handrails and safety features (critical for 60-80 age demographic)

---

## 2. Preventive Maintenance Scheduling Best Practices

### 2.1 The PDCA Framework

The BC Government recommends a "Plan, Do, Check, Act" (PDCA) model for strata maintenance management:

- **Plan**: Identify maintenance needs through inspections, depreciation reports, and owner feedback
- **Do**: Execute scheduled maintenance according to the plan
- **Check**: Verify work was completed to standard through inspections and sign-offs
- **Act**: Adjust the maintenance plan based on findings and emerging issues

### 2.2 Scheduling Frequency Tiers

#### Daily/Weekly
- Common area cleaning and tidying
- Garbage/recycling collection monitoring
- Walkway and pathway safety checks (important for elderly residents)
- Basic grounds inspection (trip hazards, fallen branches)

#### Monthly
- Common area lighting checks (replace burned bulbs)
- Fire exit and emergency lighting verification
- Pest activity monitoring
- HVAC filter checks (seasonal)
- Grounds inspection (drainage, erosion, landscaping health)

#### Quarterly
- Detailed building exterior inspection
- Gutter and downspout cleaning (critical in BC's wet seasons)
- HVAC system servicing
- Common plumbing inspection
- Fire extinguisher visual inspection
- Pest control treatments (seasonal)

#### Semi-Annual (Spring and Fall)
- Professional roof inspections
- Building envelope detailed inspection
- Seasonal landscaping transition (fall cleanup, spring prep)
- Window and door seal inspections
- Drainage system flushing
- Exterior paint/stain touch-ups

#### Annual
- Fire alarm system full inspection and testing
- Backflow preventer testing and certification
- Electrical panel inspection
- Water heater servicing
- Comprehensive building condition assessment
- Chimney/fireplace inspection
- Parking area assessment
- Review and update of maintenance plan

#### Multi-Year Cycles
- Exterior painting/staining (5-7 years)
- Roof replacement (20-30 years depending on material)
- Major plumbing overhauls (15-25 years)
- Window replacement (20-25 years)
- Driveway/parking resurfacing (15-20 years)
- Siding replacement (20-30 years)

### 2.3 Seasonal Considerations for Salt Spring Island

| Season | Key Activities |
|--------|---------------|
| **Spring** (Mar-May) | Post-winter damage assessment, gutter cleaning, landscaping startup, exterior painting prep, drainage check |
| **Summer** (Jun-Aug) | Major exterior work (painting, roofing, siding), irrigation management, wildfire preparation/FireSmart maintenance |
| **Fall** (Sep-Nov) | Gutter cleaning, winterization prep, heating system servicing, storm drainage check, moss treatment on roofs |
| **Winter** (Dec-Feb) | Interior maintenance focus, emergency response readiness, de-icing walkways, storm damage monitoring |

### 2.4 Portal Features for Scheduling

The portal should include:
- **Automated schedule generation** based on asset type and maintenance frequency
- **Calendar view** showing upcoming maintenance across all 12 buildings
- **Email/SMS notifications** to owners about upcoming work (critical for elderly users -- simple, clear communication)
- **Completion tracking** with sign-off capability
- **Overdue alerts** escalated to council members
- **Seasonal maintenance templates** pre-loaded for Salt Spring climate
- **Building-specific schedules** (some buildings may have different ages, materials, or needs)

---

## 3. Work Order / Maintenance Request Workflows

### 3.1 Standard Workflow

The recommended workflow for non-emergency maintenance:

```
Owner Submits Request
        |
        v
Request Logged in System (auto-assigned ticket number)
        |
        v
Council/Property Manager Reviews
        |
        +---> Request Approved ---> Contractor Assigned
        |                                   |
        +---> More Info Needed              v
        |     (back to owner)        Work Scheduled
        |                                   |
        +---> Denied (with reason)          v
                                     Work Performed
                                            |
                                            v
                                    Completion Reported
                                            |
                                            v
                                    Verified/Inspected
                                            |
                                            v
                                    Request Closed
                                    (owner notified)
```

### 3.2 Request Submission Features

For owners aged 60-80, the submission process must be extremely simple:

- **Simple form** with large text, minimal required fields
- **Category dropdown** (pre-populated with common categories)
- **Location selector** (building number, unit number, common area)
- **Description field** with text area (generous size)
- **Photo upload** (optional, with clear instructions for phone camera)
- **Urgency level** selector: Routine / Urgent / Emergency
- **Phone-in option**: Council member or designated contact can submit on behalf of an owner who calls
- **Confirmation email/text** upon submission with ticket number

### 3.3 Status Tracking

Each work order should have clear statuses visible to the owner:

| Status | Description |
|--------|-------------|
| **Submitted** | Request received and logged |
| **Under Review** | Council/manager is reviewing |
| **Approved** | Work approved, contractor being arranged |
| **Scheduled** | Work date confirmed |
| **In Progress** | Contractor is performing work |
| **Completed** | Work finished, pending verification |
| **Verified** | Work inspected and confirmed satisfactory |
| **Closed** | Request fully resolved |
| **On Hold** | Awaiting parts, weather, or other factor |
| **Denied** | Not approved (reason provided) |

### 3.4 Communication Trail

- All communications about a work order stored in one thread
- Automatic notifications at each status change
- Ability for owner to add comments/updates
- Contractor notes visible to council
- Photo documentation of completed work
- Full audit trail for accountability

### 3.5 Priority Classification

| Priority | Response Time | Examples |
|----------|---------------|----------|
| **Emergency** | Within 2 hours | Water leak, fire damage, security breach, no heat in winter |
| **Urgent** | Within 24 hours | Broken window, blocked drain, electrical fault |
| **High** | Within 1 week | Roof leak (non-active), broken common area fixture |
| **Normal** | Within 2-4 weeks | Cosmetic repair, minor landscaping, painting touch-up |
| **Low/Planned** | Scheduled | Preventive maintenance, aesthetic improvements |

### 3.6 Responsibility Determination

The portal should help determine whether a maintenance item is:
- **Strata Corporation responsibility** (common property -- Section 72, Strata Property Act)
- **Owner responsibility** (strata lot -- per bylaws and Standard Bylaw 2)
- **Shared responsibility** (limited common property)

This determination should be guided by the strata's bylaws and the Strata Property Act, and the portal should flag items that may require further review by council.

---

## 4. Contractor Management Features

### 4.1 Contractor Database

The portal should maintain a comprehensive contractor registry:

**Contact Information**
- Company name and primary contact
- Phone number(s), email, website
- Physical address
- After-hours/emergency contact number
- Service area confirmation (must service Salt Spring Island)
- Ferry schedule awareness notation (for off-island contractors)

**Qualifications and Compliance**
- Trade license number and type
- WorkSafeBC registration number (mandatory in BC)
- Business license
- Professional certifications
- Insurance details:
  - General liability insurance (minimum $2M recommended for strata work)
  - Professional liability / errors and omissions
  - Automobile insurance
  - Policy numbers and expiry dates
  - **Automated alerts 30/60/90 days before expiry**
- WCB (Workers' Compensation) clearance letter

**Service Categories**
- Tag contractors by service type (plumbing, electrical, roofing, etc.)
- Preferred contractor designation per category
- Ability to indicate which contractors are island-based vs. off-island

### 4.2 Insurance Verification Workflow

```
Contractor Added to System
        |
        v
Insurance Documents Uploaded
        |
        v
Council/Manager Verifies Coverage
        |
        v
Expiry Dates Set with Auto-Alerts
        |
        v
Renewal Reminders Sent (30, 60, 90 days)
        |
        v
Contractor Uploads Renewal
        |
        v
Re-verified --> Status Updated
```

### 4.3 Performance Tracking

- **Star rating system** (1-5 stars) after each completed job
- **Review categories**: Quality, Timeliness, Communication, Value
- **Comments field** for council members to add notes
- **Historical performance dashboard** showing average ratings over time
- **Response time tracking**: Time from assignment to completion
- **Cost tracking**: Comparison of quoted vs. actual costs
- **Callback rate**: How often work needs to be redone

### 4.4 Preferred Contractor List

Maintain a tiered contractor list:
- **Tier 1 - Primary**: First call for each category; proven track record, island-based preferred
- **Tier 2 - Secondary**: Backup when primary unavailable
- **Tier 3 - Specialist**: For specialized work not frequently needed
- **Emergency contacts**: Available 24/7 for after-hours emergencies

### 4.5 Quote Management

- Request and store multiple quotes per job
- Side-by-side comparison view
- Council approval workflow for quotes exceeding threshold amounts
- Historical cost data for benchmarking
- Automatic quote request templates

### 4.6 Island-Specific Considerations

- **Ferry schedule integration**: Note which contractors require ferry travel, estimated additional costs
- **On-island contractor preference**: Flag local Salt Spring contractors for faster response
- **Seasonal availability**: Some contractors may have limited availability during peak tourist season
- **Material delivery lead times**: Longer for island locations; track in work order timeline

---

## 5. Asset Register Requirements

### 5.1 What is an Asset Register?

A fixed asset register is a documented record of all long-term, shared physical assets owned by the strata corporation. It supports proper maintenance planning, accurate insurance valuations, and predictable long-term financial forecasting. For a 12-building strata, a thorough asset register is essential.

### 5.2 Assets to Track per Building

For each of the 12 buildings, the following should be catalogued:

**Structural Components**
- Foundation type and condition
- Load-bearing walls
- Floor structure
- Roof structure and covering material
- Building envelope/cladding type

**Roofing**
- Roof type and material (asphalt shingle, metal, membrane)
- Installation date
- Expected lifespan
- Last inspection date
- Warranty information

**Building Envelope**
- Siding type and material
- Windows (type, count, installation date)
- Exterior doors
- Caulking and sealants
- Insulation

**Plumbing Systems**
- Main water supply lines (material and age)
- Hot water systems (type, capacity, age)
- Drain/waste/vent systems
- Shut-off valve locations
- Backflow prevention devices
- Septic or sewer connections

**Electrical Systems**
- Main electrical panels (capacity, age)
- Common area wiring
- Exterior/pathway lighting fixtures
- Emergency lighting
- Surge protection systems

**HVAC Systems**
- Heating systems per building (type, age, capacity)
- Heat pumps (if applicable)
- Ventilation systems
- Thermostats and controls

**Fire Safety Systems**
- Fire alarm panels and devices
- Smoke detectors (common areas)
- Fire extinguishers (type, location, last service)
- Sprinkler systems (if applicable)
- Emergency exit signage

### 5.3 Common Area / Site-Wide Assets

**Grounds and Infrastructure**
- Roads and driveways (surface type, area, condition)
- Parking areas (surface type, # of spaces)
- Walkways and pathways
- Retaining walls
- Fencing (type, length)
- Drainage systems (culverts, catch basins, French drains)
- Irrigation systems
- Outdoor lighting (count, type)

**Water Systems** (especially relevant on Salt Spring)
- Wells (if applicable)
- Water distribution system (piping, valves)
- Water storage tanks
- Water treatment systems
- Fire hydrants (if private)
- Pump houses and equipment

**Common Buildings/Structures**
- Clubhouse/community building
- Storage buildings
- Garbage/recycling enclosures
- Mail kiosk
- Signage

**Landscaping**
- Significant trees (species, location, condition)
- Garden beds and plantings
- Lawn areas
- Natural areas

### 5.4 Asset Register Data Fields

Each asset record should contain:

| Field | Description |
|-------|-------------|
| Asset ID | Unique identifier |
| Asset Name | Descriptive name |
| Category | Category from standard list |
| Location | Building number and specific location |
| Manufacturer | Manufacturer/brand |
| Model | Model number |
| Serial Number | If applicable |
| Installation Date | When installed/constructed |
| Expected Lifespan | Years of expected service |
| Replacement Cost | Current estimated replacement cost |
| Warranty Info | Warranty terms and expiry |
| Condition Rating | 1-5 scale (Poor to Excellent) |
| Last Inspection | Date of most recent inspection |
| Next Scheduled Maintenance | Upcoming maintenance date |
| Maintenance History | Linked maintenance records |
| Photos | Current condition photos |
| Documents | Linked manuals, warranties, certifications |
| Depreciation Report Reference | Link to relevant depreciation report line item |
| Notes | Additional notes |

### 5.5 Asset Condition Rating Scale

| Rating | Condition | Description |
|--------|-----------|-------------|
| 5 | Excellent | New or like-new condition |
| 4 | Good | Minor wear, fully functional |
| 3 | Fair | Moderate wear, functional but monitoring needed |
| 2 | Poor | Significant wear, repair needed soon |
| 1 | Critical | Failing or failed, immediate attention required |

---

## 6. Capital Works Fund / Contingency Reserve Fund Planning and Tracking

### 6.1 BC Legal Framework

Under the BC Strata Property Act:

- **Section 92**: Every strata corporation must establish a contingency reserve fund (CRF)
- **Section 93**: The strata corporation must contribute at least 10% of total annual budgeted operating expenses to the CRF, OR the amount recommended in the most recent depreciation report (if one exists)
- **Section 94**: Strata corporations with 5+ lots must obtain a depreciation report from a qualified professional
- **Section 96**: Expenditures from the CRF require a 3/4 vote at a general meeting, unless approved in the annual budget or needed for an emergency

### 6.2 CRF vs. Operating Fund

| Feature | Operating Fund | Contingency Reserve Fund |
|---------|---------------|--------------------------|
| **Purpose** | Day-to-day expenses | Major repairs, replacements, unexpected expenses |
| **Funding** | Monthly strata fees | Minimum 10% of operating budget or depreciation report amount |
| **Approval for spending** | Council authority for budgeted items | 3/4 vote required (with exceptions) |
| **Examples** | Landscaping, cleaning, minor repairs, utilities, insurance | Roof replacement, major plumbing, repainting, road resurfacing |

### 6.3 Portal Features for CRF Tracking

**Fund Balance Dashboard**
- Current CRF balance (real-time or updated monthly)
- Approved but not yet spent commitments
- Available balance after commitments
- Monthly contribution tracking
- Year-over-year balance trend chart
- Balance per strata lot (for context)

**Funding Model Tracking**
- Track actual contributions vs. depreciation report recommended contributions
- Show shortfall or surplus relative to each funding model
- Project future balance based on current contribution rates
- Flag when CRF is underfunded relative to recommended levels

**Capital Works Planning**
- List of planned major works from depreciation report
- Estimated cost for each item
- Planned year of execution
- Funding source breakdown (CRF, special levy, borrowing)
- Priority ranking

**Special Levy Tracking**
- Record of all special levies (past and current)
- Collection status per owner
- Purpose and authorization details
- Payment plan options and compliance

### 6.4 Financial Projections

The portal should provide:
- 5-year, 10-year, and 30-year CRF projections
- "What-if" scenarios (e.g., "What if we increase contributions by 5%?")
- Comparison against depreciation report funding models
- Inflation-adjusted estimates
- Visual charts/graphs accessible to non-financial users (important for the 60-80 age demographic)

### 6.5 Spending Approval Workflow

```
Capital Expenditure Proposed
        |
        v
Council Reviews and Recommends
        |
        v
Motion Placed on General Meeting Agenda
        |
        v
3/4 Vote at General Meeting
        |
        +---> Approved ---> Funds Released ---> Work Commissioned
        |
        +---> Not Approved ---> Back to Council for Alternatives
```

**Exception for Emergencies**: Under Section 98 of the Strata Property Act, the council may authorize emergency expenditures from the CRF without a vote if there are reasonable grounds to believe an immediate expenditure is necessary to ensure safety or prevent significant loss or damage. The amount must not exceed the minimum needed, and owners must be informed as soon as feasible.

---

## 7. Emergency Maintenance Protocols

### 7.1 BC Legal Framework for Emergencies

Under the Strata Property Act:
- Council may call an emergency meeting with less than the usual one week's notice, provided all council members either consent or are unavailable after reasonable contact attempts
- Emergency expenditures may be made from the operating fund or CRF without a vote when there are reasonable grounds to believe immediate expenditure is necessary for safety or to prevent significant loss/damage
- The amount spent must not exceed the minimum necessary
- Owners must be informed as soon as feasible

### 7.2 Emergency Classification

| Level | Type | Examples | Response |
|-------|------|----------|----------|
| **Level 1 - Critical** | Immediate danger to life or major property damage | Fire, gas leak, structural failure, major flood | Call 911 first, then emergency contact chain |
| **Level 2 - Urgent** | Significant property damage in progress | Active water leak, electrical hazard, broken window in storm, no heat in freezing weather | Emergency contractor within 2 hours |
| **Level 3 - Priority** | Potential for escalation if not addressed quickly | Blocked sewer, minor water leak, malfunctioning fire alarm | Same-day response |

### 7.3 Emergency Contact Chain

The portal should maintain and display a clear emergency contact chain:

1. **911** -- For life-threatening emergencies, fire, or gas leaks
2. **Emergency Council Contact** (designated council member on rotation)
3. **Property Manager** (if applicable)
4. **Emergency Contractors** (plumber, electrician, glass -- maintained in contractor database)
5. **Utility Companies** (BC Hydro, water utility)
6. **Insurance Company** (for claims)

### 7.4 Portal Features for Emergency Management

**Emergency Contact Display**
- Prominent, always-visible emergency contact information
- Large text, high contrast (critical for elderly users)
- One-tap phone calling on mobile devices
- Printable emergency contact card (for refrigerator posting)

**Emergency Reporting**
- Simplified emergency report form (minimal fields)
- One-click "Emergency" button on portal home page
- Automatic escalation to council emergency contact
- SMS/email notification to all council members simultaneously
- Option for voice reporting (phone-in)

**Emergency Response Tracking**
- Log of emergency events with timeline
- Actions taken and by whom
- Costs incurred
- Follow-up items generated
- Insurance claim reference

### 7.5 Fire Safety Plan Integration

Under the BC Fire Code, strata corporations must maintain a Fire Safety Plan. The portal should:
- Store the current Fire Safety Plan document
- Track fire safety equipment inspection dates
- Record fire drill dates and outcomes
- Maintain evacuation procedure documentation
- Track fire department inspection dates and findings
- Store building floor plans with fire equipment locations

### 7.6 Emergency Preparedness for Island Community

Salt Spring Island-specific considerations:
- **Ferry disruption contingency**: Plan for when off-island contractors cannot access the property
- **Power outage protocols**: BC Hydro outages may be prolonged on islands
- **Water supply emergencies**: Well failures or contamination (if on well water)
- **Earthquake preparedness**: BC seismic zone considerations
- **Wildfire preparation**: FireSmart maintenance and evacuation plans
- **Storm/wind damage protocols**: Coastal exposure
- **Tsunami/flooding awareness**: Low-elevation properties

---

## 8. Inspection Scheduling and Tracking

### 8.1 Types of Inspections

| Inspection Type | Frequency | Performed By | Regulatory Requirement |
|----------------|-----------|-------------|----------------------|
| General building walkthrough | Monthly | Council member/volunteer | Best practice |
| Roof inspection | Semi-annual (spring/fall) | Roofing professional | Best practice (required for warranty) |
| Fire alarm system | Annual | Certified fire alarm technician | BC Fire Code |
| Fire extinguishers | Annual | Certified technician | BC Fire Code |
| Backflow preventers | Annual | Certified plumber | Local bylaw requirement |
| Electrical systems | Every 3-5 years | Licensed electrician | Best practice |
| Building envelope | Annual visual / 5-year detailed | Building envelope consultant | Best practice |
| Plumbing systems | Annual | Licensed plumber | Best practice |
| Elevator (if applicable) | Annual / per code | Licensed elevator technician | BC Safety Authority |
| Playground equipment (if applicable) | Annual | Certified inspector | CAN/CSA-Z614 |
| Septic systems (if applicable) | Annual/per permit | Licensed professional | Health authority |
| Trees/hazard assessment | Annual or after major storms | Certified arborist | Best practice / liability |
| Depreciation report update | Every 3 years (BC requirement) | Qualified professional | Strata Property Act s.94 |

### 8.2 Inspection Workflow in Portal

```
Inspection Scheduled (auto or manual)
        |
        v
Notification Sent to Responsible Party
        |
        v
Reminder Sent (7 days, 1 day before)
        |
        v
Inspection Performed
        |
        v
Report/Findings Uploaded to Portal
        |
        v
Deficiencies Identified
        |
        +---> Work Orders Auto-Generated for Deficiencies
        |
        v
Follow-Up Scheduled (if needed)
        |
        v
Inspection Marked Complete
```

### 8.3 Portal Features for Inspection Management

**Scheduling**
- Calendar integration with all inspection schedules
- Automated recurring inspection creation
- Building-specific inspection schedules (12 buildings may have different needs/ages)
- Seasonal inspection templates
- Conflict detection (avoid scheduling multiple inspections same day)

**Tracking**
- Inspection status dashboard (upcoming, overdue, completed)
- Overdue inspection alerts (email to council)
- Compliance tracking for regulatory inspections
- Inspector/contractor assignment

**Documentation**
- Inspection report upload and storage
- Photo documentation
- Deficiency tracking with severity rating
- Historical inspection comparison (track condition changes over time)
- Link inspection findings to asset register
- Link inspection findings to work orders

**Reporting**
- Inspection compliance report (% on time)
- Building condition summary per building
- Deficiency trend analysis
- Cost of inspection-driven repairs

### 8.4 Inspection Checklist Templates

The portal should provide pre-built inspection checklists:
- Monthly walkthrough checklist (common areas, grounds, safety)
- Seasonal transition checklist (spring/fall)
- Post-storm damage assessment checklist
- Move-in/move-out common area checklist
- Annual comprehensive building inspection checklist
- Fire safety inspection checklist

---

## 9. Integration with Financial Tracking

### 9.1 Maintenance Cost Categories

The portal should track maintenance costs in categories that align with both the operating budget and the depreciation report:

**Operating Budget Categories**
- Grounds maintenance and landscaping
- Building maintenance and repairs (by building)
- Plumbing maintenance
- Electrical maintenance
- HVAC maintenance
- Fire safety/life safety
- Pest control
- Cleaning (common areas)
- Snow/ice removal
- Miscellaneous repairs

**Capital/CRF Categories**
- Roof replacement/major repair
- Building envelope (siding, windows, doors)
- Painting (exterior)
- Plumbing replacement (major)
- Electrical upgrades (major)
- Road/parking resurfacing
- Other major capital works

### 9.2 Budget vs. Actual Tracking

**Dashboard Features**
- Monthly and year-to-date spending vs. budget per category
- Spending by building (important for 12-building strata to identify costly buildings)
- Colour-coded variance indicators (green/yellow/red)
- Trend lines showing spending over multiple years
- Drill-down from summary to individual work orders
- Simple visual charts (bar, pie) accessible to non-financial users

**Alerts and Notifications**
- Budget threshold alerts (e.g., 75%, 90%, 100% of category budget)
- Year-end projection based on current spending rate
- Unusual expense flagging

### 9.3 Cost Per Building Analysis

For a 12-building strata, tracking costs per building is essential:

| Metric | Purpose |
|--------|---------|
| Total maintenance cost per building per year | Identify costly buildings |
| Cost per square foot per building | Normalize for building size |
| Maintenance cost trend per building | Identify deteriorating buildings |
| CRF allocation per building | Fair contribution planning |
| Repair frequency per building | Identify problem buildings |

### 9.4 Work Order to Financial Linkage

Every work order should connect to the financial system:

```
Work Order Created
        |
        v
Estimated Cost Recorded (from quote)
        |
        v
Budget Category Assigned (operating or CRF)
        |
        v
Work Completed
        |
        v
Invoice Received and Uploaded
        |
        v
Actual Cost Recorded
        |
        v
Payment Processed
        |
        v
Budget Updated (actual vs. estimated tracked)
```

### 9.5 Reporting

**Standard Financial Reports**
- Monthly maintenance expense report
- Quarterly budget vs. actual summary
- Annual maintenance cost report
- CRF contribution and expenditure report
- Contractor spending report (by vendor)
- Building-level cost report
- Category-level cost report

**Export Capabilities**
- CSV/Excel export for all reports
- PDF generation for council meetings
- Integration with accounting software (QuickBooks, Xero, or similar)
- Data for annual financial statements

### 9.6 Strata Fee Impact Analysis

The portal should help council understand how maintenance decisions affect strata fees:
- Show maintenance cost portion of total operating budget
- Project strata fee impact of planned capital works
- Compare current fees to industry benchmarks
- Model fee increase scenarios for different maintenance/CRF funding levels

---

## 10. Depreciation Report Integration

### 10.1 BC Requirements (Updated)

Under the Strata Property Act (Section 94) and recent regulatory changes:

- **Who must obtain one**: All strata corporations with 5 or more strata lots (unless exempted by 3/4 vote, which is restricted under new rules)
- **Update frequency**: Every 3 years after the initial report
- **Compliance deadline**: Strata corporations outside Metro Vancouver and CRD (which includes Salt Spring Island under Islands Trust): July 1, 2027
- **Qualified professionals**: Engineers, architects, applied science technologists, architectural technologists, certified technicians, accredited appraisers, certified reserve planners, and quantity surveyors

### 10.2 What the Depreciation Report Must Include

- Inventory of all common property and common assets
- Anticipated maintenance, repair, and replacement costs projected over **30 years**
- Expected useful life of each component
- Current condition of components
- Current CRF balance (minus approved but unspent amounts)
- Current CRF funding method
- At least **3 cash-flow funding models** over 30 years, which may include:
  - CRF contributions (strata fee increases)
  - Special levies
  - Borrowing
  - Combination approaches
- Projected inflation rates and interest on invested funds
- Factors and assumptions used in cost projections

### 10.3 Portal Integration Features

**Report Storage and Access**
- Current and all historical depreciation reports stored in portal
- Easy access for all owners (PDF download)
- Summary dashboard of key findings
- Side-by-side comparison with previous reports

**Asset Register Alignment**
- Every item in the depreciation report should map to an asset in the asset register
- When an asset's condition changes, flag the depreciation report for potential update
- Track actual replacement dates vs. projected replacement dates

**Funding Model Tracking**
- Display the 3+ funding models from the depreciation report
- Track which model council has adopted
- Show actual CRF contributions vs. adopted model's recommended contributions
- Visual gap analysis (are we on track?)
- Projection dashboard showing CRF balance trajectory

**Maintenance Alignment**
- Connect depreciation report line items to maintenance schedules
- Flag when maintenance is deferred on items in the depreciation report
- Track whether preventive maintenance is extending asset life (affecting depreciation projections)
- Generate reports showing maintenance spending vs. depreciation report assumptions

**Renewal Planning**
- Timeline view of upcoming major renewals (next 5, 10, 30 years)
- Cost estimates for each renewal (from depreciation report)
- Funding readiness indicator (can we afford this when it comes due?)
- Priority ranking for competing renewal needs
- What-if analysis for deferring or accelerating renewals

### 10.4 Reporting to Owners

Given the 60-80 age demographic, depreciation report information should be presented:
- **Simply**: Use plain language summaries, not technical jargon
- **Visually**: Charts and graphs showing CRF health, upcoming costs, funding status
- **Contextually**: Show what it means for their strata fees ("this roof replacement in 2030 will require a $X special levy unless we increase monthly contributions by $Y")
- **Accessibly**: Large fonts, high contrast, printable summaries
- **Transparently**: Clear explanation of council's chosen funding approach

### 10.5 Compliance Tracking

The portal should track:
- Date of current depreciation report
- Date next update is due (3-year cycle)
- Whether 3/4 vote exemption has been passed (and its validity)
- Qualified professional who prepared the report
- Compliance status with current BC regulations

---

## Summary: Key Portal Requirements for Maintenance & Facilities

### Must-Have Features

1. **Work order system** with simple submission, tracking, and completion workflow
2. **Preventive maintenance scheduler** with automated reminders and seasonal templates
3. **Contractor database** with insurance tracking and expiry alerts
4. **Asset register** linked to depreciation report line items
5. **CRF balance dashboard** with funding model tracking
6. **Emergency contact display** -- prominent, always accessible
7. **Inspection scheduler** with compliance tracking
8. **Budget vs. actual reporting** at category and building level
9. **Depreciation report integration** with funding gap analysis
10. **Document storage** for all maintenance records, reports, and warranties

### Design Principles for Elderly Users (Age 60-80)

- Large, clear text throughout
- Simple navigation with minimal clicks to common actions
- Status updates via email (not just in-portal)
- Printable summaries and reports
- Phone support option for submitting requests
- Clear, jargon-free language
- High-contrast visual design
- Step-by-step guided workflows

### Salt Spring Island Specific Considerations

- Contractor availability tracking (on-island vs. off-island)
- Ferry schedule awareness in work planning
- Material delivery lead time planning
- Emergency preparedness for island isolation scenarios
- Well water / private water system maintenance (if applicable)
- FireSmart wildfire preparation integration
- Weather exposure and coastal climate maintenance needs

---

## Sources

- [BC Government - Strata Repairs and Maintenance](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/repairs-and-maintenance)
- [BC Government - Doing Repair and Maintenance Work](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/repairs-and-maintenance/doing-repair-and-maintenance-work)
- [BC Government - Repair and Maintenance Documentation](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/repairs-and-maintenance/repair-and-maintenance-documentation)
- [BC Government - Depreciation Report Requirements](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/repairs-and-maintenance/depreciation-reports/depreciation-report-requirements)
- [BC Government - Contingency Reserve Fund](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/finances-and-insurance/the-contingency-reserve-fund-crf)
- [BC Government - Handling Emergencies in Strata](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/repairs-and-maintenance/handling-emergencies)
- [BC Government - Budgeting and Strata Fees](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/finances-and-insurance/budgeting-and-strata-fees)
- [BC Government - Division of Repair Duties](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/repairs-and-maintenance/division-of-repair-duties)
- [FirstService Residential BC - Maintenance Roles and Best Practices](https://www.fsresidential.com/british-columbia/news-events/articles/demystifying-maintenance-and-repair-roles-for-resi/)
- [FirstService Residential BC - Reserve Funding Strategies](https://www.fsresidential.com/british-columbia/news-events/articles/reserve-funding-strategies-for-budget-success/)
- [FirstService Residential BC - Depreciation Reports Guide](https://www.fsresidential.com/british-columbia/news-events/articles/six-facts-about-preparing-a-depreciation-report/)
- [VISOA - Strata Maintenance Guides](https://visoa.bc.ca/resources/strata-maintenance-guides/)
- [CHOA - Depreciation Reports, CRF, and Special Levies](https://www.choa.bc.ca/wp-content/uploads/pdf/100/Guide12_CRF_and_Special_levies.pdf)
- [C&C Property Management - BC Strata Property Act Repair Basics](https://cccm.bc.ca/blog/a-practical-guide-to-repair-and-maintenance-obligations-under-the-bc-strata-property-act/)
- [Paragon Roofing BC - Strata Roofing Compliance](https://www.paragonroofingbc.ca/blog/strata-roofing-bc-compliance-maintenance)
- [Strata Reports - BC Depreciation Reports Guide](https://www.stratareports.ca/blog/depreciation-reports-in-bc-a-key-strata-document-for-long-term-property)
- [Advantage PM - New Depreciation Report Requirements](https://advantagepm.ca/news/navigating-the-new-depreciation-report-requirements-in-british-columbia/)
- [Keystone Strata - Maintenance Checklist](https://www.keystonestrata.com.au/essential-strata-property-maintenance-checklist/)
- [Smart Strata - Asset Maintenance Scheduling](https://smartstrata.com/asset-maintenance-scheduling-and-records/)
- [Accord Property - Fixed Asset Register Guide](https://accordproperty.com.au/what-is-a-fixed-asset-register-a-guide-for-strata-property-owners/)
- [Ebix Trades Monitor - Contractor Compliance in Strata](https://tradesmonitor.com.au/the-importance-of-contractor-compliance-in-the-strata-industry/)
