# Database Architecture Research: Salt Spring Island Strata Management Portal

## Executive Summary

This report outlines the data architecture for a self-managed strata management portal serving a 12-lot bare land strata corporation on Salt Spring Island, BC. The system must store owner/lot records, governance documents, meeting minutes, financial records, maintenance requests, and compliance data -- all while meeting BC PIPA privacy obligations. Given the small user base (12 owners plus a handful of council/management roles), the architecture prioritises **simplicity, low operational overhead, and long-term maintainability** over enterprise-grade scalability.

**Primary recommendation**: PostgreSQL (single instance) with filesystem-based document storage and daily automated backups to off-site storage.

---

## 1. Data Model Design

### 1.1 Core Domain Entities

The data model is organised around the following entity groups, derived from the BC Strata Property Act record-keeping requirements and the operational needs of a small strata corporation.

#### People and Access

| Entity | Purpose |
|--------|---------|
| **user_accounts** | Authentication credentials, email, login history, MFA tokens |
| **persons** | Name, phone, mailing address, emergency contact -- separated from auth for privacy |
| **owners** | Links a person to one or more strata lots; tracks ownership period (start/end dates) |
| **roles** | Named roles: owner, council_member, secretary, treasurer, president, strata_manager |
| **user_roles** | Many-to-many join between user_accounts and roles, with effective_from / effective_until dates |

#### Property

| Entity | Purpose |
|--------|---------|
| **strata_corporation** | Top-level entity: strata plan number (e.g., VIS1234), legal name, registration date, address |
| **strata_lots** | Lot number, unit entitlement, schedule of unit entitlement, civic address, lot type, square footage |
| **common_property** | Name/description, category (road, water system, drainage, recreational, parking, etc.), condition notes |
| **limited_common_property** | Common property designated for exclusive use by specific lot(s); references both common_property and strata_lots |

#### Governance

| Entity | Purpose |
|--------|---------|
| **meetings** | Type (AGM, SGM, council), date, location, quorum_met, called_by, notice_date |
| **meeting_attendees** | Who attended each meeting (person_id, proxy_for if applicable) |
| **agenda_items** | Ordered items for a meeting |
| **minutes** | Full text of approved minutes for a meeting; approval_date, approved_by |
| **motions** | Text of motion, moved_by, seconded_by, meeting_id |
| **votes** | Per-motion voting record: motion_id, voter_id, vote (for/against/abstain), unit_entitlement_weight |
| **resolutions** | Outcome of a motion: resolution_type (majority, 3/4, unanimous), passed (boolean), effective_date |
| **bylaws** | Bylaw number, title, full text, effective_date, repealed_date, filed_with_lto (boolean) |

#### Maintenance and Operations

| Entity | Purpose |
|--------|---------|
| **maintenance_requests** | Submitted by owner or council; description, priority, status, category (plumbing, road, drainage, etc.), location (lot or common_property reference) |
| **work_orders** | Created from a maintenance_request or proactively; assigned_contractor, estimated_cost, actual_cost, status, completion_date |
| **contractors** | Company name, contact person, phone, email, trade/specialty, insurance_expiry, WCB number, rating |
| **inspections** | Scheduled or ad-hoc inspections of common property or lots; inspector, date, findings, follow_up_required |

#### Financial

| Entity | Purpose |
|--------|---------|
| **financial_accounts** | Chart of accounts: operating fund, contingency reserve fund (CRF), special levy accounts |
| **budgets** | Annual budget: fiscal_year, account, budgeted_amount, approved_at_meeting_id |
| **transactions** | Date, amount, account (operating/CRF/special levy), category, description, payee/payer, cheque_number, receipt_reference |
| **strata_fees** | Monthly fee schedule per lot: lot_id, amount, effective_date, includes breakdown (operating portion, CRF portion) |
| **fee_payments** | Payment of strata fees: lot_id, amount, date_paid, method, period_covered, late_fee_applied |
| **special_levies** | Levy purpose, total amount, per-lot amount (by unit entitlement), due_date, approved_at_meeting_id |
| **levy_payments** | Payment tracking for special levies per lot |
| **depreciation_reports** | Report date, preparer, next_due_date, document_id (link to stored PDF) |

#### Documents

| Entity | Purpose |
|--------|---------|
| **documents** | Metadata: title, description, category, uploaded_by, upload_date, file_path, file_size, mime_type, checksum (SHA-256) |
| **document_categories** | Lookup table: minutes, financial_statements, bylaws, insurance, depreciation_reports, correspondence, contracts, form_b, strata_plan, etc. |
| **document_access_log** | Who accessed which document and when (for PIPA compliance) |

#### Compliance

| Entity | Purpose |
|--------|---------|
| **insurance_policies** | Policy number, provider, type (property, liability, D&O), coverage_amount, premium, start_date, expiry_date |
| **compliance_items** | Regulatory requirements and their status: description, category, due_date, status, responsible_person |
| **privacy_consents** | PIPA consent records: person_id, consent_type, granted_date, withdrawn_date, purpose |
| **form_b_certificates** | Generated Form B records: requesting_party, issue_date, lot_id, fee_charged |

---

### 1.2 Key Design Decisions

1. **Persons vs User Accounts separation**: Not every person referenced in the system (e.g., former owners, contractors) needs a login. Separating identity from authentication prevents orphaned auth records and simplifies PIPA data retention.

2. **Temporal ownership tracking**: Owners come and go. The `owners` table uses `ownership_start` / `ownership_end` dates so that historical records (who owned lot 5 when the 2022 levy was approved?) remain queryable without mutation.

3. **Unit entitlement as a first-class value**: BC strata votes are weighted by unit entitlement. Storing this on the lot record and referencing it in vote calculations ensures correct governance outcomes.

4. **Soft deletes for most entities**: Rather than hard-deleting records, a `deleted_at` timestamp column allows recovery and audit continuity. Financial records and governance records must never be hard-deleted (statutory retention requirements).

---

## 2. Entity-Relationship Diagram (Text-Based)

```
 STRATA_CORPORATION
       |
       |--- 1:N --- STRATA_LOTS
       |                |
       |                |--- N:M --- OWNERS --- N:1 --- PERSONS --- 1:1 --- USER_ACCOUNTS
       |                |                                   |
       |                |--- 1:N --- STRATA_FEES            |--- N:M --- USER_ROLES --- N:1 --- ROLES
       |                |--- 1:N --- FEE_PAYMENTS           |
       |                |--- 1:N --- LEVY_PAYMENTS          |--- 1:N --- PRIVACY_CONSENTS
       |                |
       |                |--- N:M --- LIMITED_COMMON_PROPERTY
       |                                |
       |--- 1:N --- COMMON_PROPERTY ----+
       |                |
       |                |--- 1:N --- INSPECTIONS
       |
       |--- 1:N --- MEETINGS
       |                |
       |                |--- 1:N --- MEETING_ATTENDEES
       |                |--- 1:N --- AGENDA_ITEMS
       |                |--- 1:1 --- MINUTES
       |                |--- 1:N --- MOTIONS
       |                                |
       |                                |--- 1:N --- VOTES
       |                                |--- 1:1 --- RESOLUTIONS
       |
       |--- 1:N --- BYLAWS
       |
       |--- 1:N --- MAINTENANCE_REQUESTS
       |                |
       |                |--- 1:N --- WORK_ORDERS --- N:1 --- CONTRACTORS
       |
       |--- 1:N --- FINANCIAL_ACCOUNTS
       |                |
       |                |--- 1:N --- TRANSACTIONS
       |                |--- 1:N --- BUDGETS
       |
       |--- 1:N --- SPECIAL_LEVIES --- 1:N --- LEVY_PAYMENTS
       |
       |--- 1:N --- DOCUMENTS --- N:1 --- DOCUMENT_CATEGORIES
       |                |
       |                |--- 1:N --- DOCUMENT_ACCESS_LOG
       |
       |--- 1:N --- INSURANCE_POLICIES
       |--- 1:N --- COMPLIANCE_ITEMS
       |--- 1:N --- DEPRECIATION_REPORTS --- 1:1 --- DOCUMENTS
       |--- 1:N --- FORM_B_CERTIFICATES
```

### Key Relationship Notes

- **OWNERS** is an associative entity between PERSONS and STRATA_LOTS with temporal attributes (start/end dates). A lot may have multiple owners over time; a person may own multiple lots.
- **LIMITED_COMMON_PROPERTY** is a junction between COMMON_PROPERTY and STRATA_LOTS (designating exclusive-use areas).
- **RESOLUTIONS** have a 1:1 relationship with MOTIONS (every motion produces exactly one resolution record, even if it fails).
- **DOCUMENTS** is a polymorphic reference point -- minutes, depreciation reports, insurance certificates, and contracts all link to a document record for their stored files.

---

## 3. Database Technology Recommendation

### Recommendation: PostgreSQL (Single Instance)

| Criterion | PostgreSQL | SQLite |
|-----------|-----------|--------|
| **Concurrent access** | Full MVCC -- readers never block writers | Single-writer lock; adequate for low traffic but risky for web apps |
| **Data integrity** | CHECK constraints, foreign keys enforced by default, triggers, row-level security | Foreign keys optional (must be enabled per-connection); limited constraint support |
| **Full-text search** | Built-in tsvector/tsquery with ranking | FTS5 extension available but less featureful |
| **JSON support** | jsonb with indexing -- useful for flexible metadata | JSON functions available but no indexable JSON type |
| **Backup/recovery** | pg_dump, pg_basebackup, WAL archiving, point-in-time recovery | File copy (simple but no point-in-time recovery) |
| **Operational overhead** | Moderate -- requires a running server process | Zero -- single file, no server |
| **Ecosystem** | Massive: PostGIS, pgcrypto, pg_trgm, pgAudit, etc. | Minimal extensions |

### Justification

Despite the tiny user base (12 owners), PostgreSQL is the right choice for the following reasons:

1. **Web application concurrency**: Even 12 users hitting the portal simultaneously (e.g., during AGM voting or document uploads) creates concurrent write scenarios that SQLite handles poorly due to file-level locking.

2. **Data integrity**: Financial records, governance votes, and legal documents demand strong referential integrity. PostgreSQL's constraint enforcement is more robust and default-on compared to SQLite.

3. **Row-level security (RLS)**: PostgreSQL's built-in RLS can enforce RBAC policies at the database level, providing defence-in-depth beyond application-level checks. This is particularly valuable for PIPA compliance.

4. **Full-text search**: Built-in tsvector indexing eliminates the need for a separate search engine (Elasticsearch, Meilisearch) for searching meeting minutes, bylaws, and documents -- a significant simplification.

5. **Audit trail support**: PostgreSQL triggers and the pgAudit extension provide mature, well-documented patterns for the audit logging required by the Strata Property Act.

6. **Future-proofing at minimal cost**: PostgreSQL is free, and a single instance on a small VPS (2 GB RAM) handles this workload trivially. If the portal ever needs to serve multiple strata corporations, PostgreSQL's schemas or row-level security make multi-tenancy straightforward.

### SQLite consideration

SQLite would be acceptable if the portal were a purely offline/desktop application or a read-heavy reference site with no concurrent writes. For a web portal with login sessions, form submissions, and document uploads, PostgreSQL is the safer and more maintainable choice even at this small scale. The operational overhead is modest -- a single `docker-compose` service or managed database instance.

### Deployment recommendation

For a self-managed system on Salt Spring Island, run PostgreSQL via Docker on a small VPS (e.g., DigitalOcean, Hetzner, or a local server). Estimated resource needs:

- **CPU**: 1 vCPU (shared is fine)
- **RAM**: 1-2 GB
- **Storage**: 10-20 GB for database; additional for document storage
- **Estimated monthly cost**: $5-12 CAD for a VPS

---

## 4. Role-Based Access Control (RBAC) Schema

### 4.1 Role Definitions

| Role | Description | Typical holders |
|------|-------------|-----------------|
| **owner** | Basic authenticated strata lot owner | All 12 lot owners |
| **council_member** | Elected council member with expanded access | 3-5 owners per Strata Property Act |
| **secretary** | Council member responsible for records and correspondence | 1 council member |
| **treasurer** | Council member responsible for financial records | 1 council member |
| **president** | Council chair with administrative authority | 1 council member |
| **strata_manager** | External property manager (if hired) with delegated authority | 0-1 external person |
| **admin** | System administrator for technical operations | 1 technical contact |

### 4.2 Permission Matrix

| Resource / Action | owner | council_member | secretary | treasurer | president | strata_manager | admin |
|-------------------|:-----:|:--------------:|:---------:|:---------:|:---------:|:--------------:|:-----:|
| View own lot details | Y | Y | Y | Y | Y | Y | Y |
| View all lot details | - | Y | Y | Y | Y | Y | Y |
| View meeting minutes | Y | Y | Y | Y | Y | Y | Y |
| Create/edit meeting minutes | - | - | Y | - | Y | Y | - |
| View financial summary | Y | Y | Y | Y | Y | Y | Y |
| View detailed financials | - | Y | Y | Y | Y | Y | - |
| Create/edit transactions | - | - | - | Y | - | Y | - |
| Approve budgets/levies | - | - | - | - | - | - | - |
| Submit maintenance request | Y | Y | Y | Y | Y | Y | - |
| Manage work orders | - | Y | Y | Y | Y | Y | - |
| Upload documents | - | Y | Y | Y | Y | Y | - |
| View all documents | Y | Y | Y | Y | Y | Y | Y |
| Manage bylaws | - | - | Y | - | Y | Y | - |
| Manage user accounts | - | - | - | - | - | - | Y |
| View audit logs | - | - | - | - | Y | Y | Y |
| Generate Form B | - | - | Y | Y | Y | Y | - |
| Manage insurance records | - | - | Y | Y | Y | Y | - |
| Access privacy consents | - | - | - | - | Y | Y | Y |

*Note: Budget and levy **approval** is done via resolution at a general meeting (all owners vote), not by any single role.*

### 4.3 Database Schema for RBAC

```sql
CREATE TABLE roles (
    id          SERIAL PRIMARY KEY,
    name        VARCHAR(50) UNIQUE NOT NULL,  -- 'owner', 'council_member', etc.
    description TEXT
);

CREATE TABLE permissions (
    id          SERIAL PRIMARY KEY,
    resource    VARCHAR(100) NOT NULL,  -- 'meetings', 'financials', 'documents', etc.
    action      VARCHAR(50) NOT NULL,   -- 'read', 'create', 'update', 'delete'
    UNIQUE(resource, action)
);

CREATE TABLE role_permissions (
    role_id       INT REFERENCES roles(id),
    permission_id INT REFERENCES permissions(id),
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE user_roles (
    user_id        INT REFERENCES user_accounts(id),
    role_id        INT REFERENCES roles(id),
    effective_from DATE NOT NULL DEFAULT CURRENT_DATE,
    effective_until DATE,  -- NULL = currently active
    granted_by     INT REFERENCES user_accounts(id),
    PRIMARY KEY (user_id, role_id, effective_from)
);
```

### 4.4 Implementation Approach

For a 12-user system, the RBAC model should be **simple and explicit**:

1. **Roles are few and stable**: The 7 roles listed above cover all real-world strata scenarios. Avoid the temptation to create fine-grained dynamic permissions -- this is a 12-person organisation, not an enterprise.

2. **Check at the application layer**: Use middleware that checks `user_roles` + `role_permissions` on each request. A simple function like `hasPermission(userId, resource, action)` is sufficient.

3. **PostgreSQL Row-Level Security as a safety net**: For sensitive tables (financial transactions, privacy consents), add RLS policies so that even direct database access respects role boundaries:

```sql
ALTER TABLE transactions ENABLE ROW LEVEL SECURITY;

CREATE POLICY treasurer_full_access ON transactions
    FOR ALL
    TO strata_treasurer
    USING (true);

CREATE POLICY owner_read_summary ON transactions
    FOR SELECT
    TO strata_owner
    USING (category = 'summary');
```

4. **Role assignment is council business**: Only the president, strata manager, or system admin can assign roles. Role changes are logged in the audit trail.

---

## 5. Audit Trail / History Tracking

### 5.1 Approach: Trigger-Based Unified Audit Table

For a small system, a single audit log table with PostgreSQL triggers is the most maintainable approach. It avoids the complexity of shadow tables for every entity while providing complete change history.

### 5.2 Audit Table Schema

```sql
CREATE TABLE audit_log (
    id              BIGSERIAL PRIMARY KEY,
    table_name      VARCHAR(100) NOT NULL,
    record_id       INTEGER NOT NULL,
    action          VARCHAR(10) NOT NULL,  -- 'INSERT', 'UPDATE', 'DELETE'
    old_values      JSONB,                 -- Previous row state (NULL for INSERT)
    new_values      JSONB,                 -- New row state (NULL for DELETE)
    changed_fields  TEXT[],                -- List of fields that changed (UPDATE only)
    performed_by    INTEGER REFERENCES user_accounts(id),
    performed_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    ip_address      INET,
    user_agent      TEXT,
    session_id      VARCHAR(100)
);

CREATE INDEX idx_audit_log_table_record ON audit_log(table_name, record_id);
CREATE INDEX idx_audit_log_performed_at ON audit_log(performed_at);
CREATE INDEX idx_audit_log_performed_by ON audit_log(performed_by);
```

### 5.3 Generic Trigger Function

```sql
CREATE OR REPLACE FUNCTION audit_trigger_func()
RETURNS TRIGGER AS $$
DECLARE
    changed TEXT[];
    old_json JSONB;
    new_json JSONB;
    col TEXT;
BEGIN
    IF TG_OP = 'INSERT' THEN
        INSERT INTO audit_log (table_name, record_id, action, new_values, performed_by, performed_at)
        VALUES (TG_TABLE_NAME, NEW.id, 'INSERT', to_jsonb(NEW),
                current_setting('app.current_user_id', true)::INTEGER, NOW());
        RETURN NEW;

    ELSIF TG_OP = 'UPDATE' THEN
        old_json := to_jsonb(OLD);
        new_json := to_jsonb(NEW);
        -- Compute changed fields
        FOR col IN SELECT jsonb_object_keys(new_json)
        LOOP
            IF old_json->col IS DISTINCT FROM new_json->col THEN
                changed := array_append(changed, col);
            END IF;
        END LOOP;

        IF array_length(changed, 1) > 0 THEN
            INSERT INTO audit_log (table_name, record_id, action, old_values, new_values, changed_fields, performed_by, performed_at)
            VALUES (TG_TABLE_NAME, NEW.id, 'UPDATE', old_json, new_json, changed,
                    current_setting('app.current_user_id', true)::INTEGER, NOW());
        END IF;
        RETURN NEW;

    ELSIF TG_OP = 'DELETE' THEN
        INSERT INTO audit_log (table_name, record_id, action, old_values, performed_by, performed_at)
        VALUES (TG_TABLE_NAME, OLD.id, 'DELETE', to_jsonb(OLD),
                current_setting('app.current_user_id', true)::INTEGER, NOW());
        RETURN OLD;
    END IF;
END;
$$ LANGUAGE plpgsql;
```

### 5.4 Applying Triggers to Critical Tables

```sql
-- Apply to all tables that require audit tracking
CREATE TRIGGER audit_trigger AFTER INSERT OR UPDATE OR DELETE
    ON transactions FOR EACH ROW EXECUTE FUNCTION audit_trigger_func();

CREATE TRIGGER audit_trigger AFTER INSERT OR UPDATE OR DELETE
    ON motions FOR EACH ROW EXECUTE FUNCTION audit_trigger_func();

CREATE TRIGGER audit_trigger AFTER INSERT OR UPDATE OR DELETE
    ON resolutions FOR EACH ROW EXECUTE FUNCTION audit_trigger_func();

-- ... repeat for: owners, strata_fees, fee_payments, special_levies,
--     levy_payments, bylaws, user_roles, documents, work_orders
```

### 5.5 Tables That Should Be Audited

**Must audit** (statutory or governance requirement):
- `transactions`, `fee_payments`, `levy_payments` (financial)
- `motions`, `resolutions`, `votes`, `minutes` (governance)
- `bylaws`, `owners`, `strata_fees`, `special_levies` (legal)
- `user_roles`, `user_accounts` (access control)
- `documents` (record management)

**Optional audit** (useful but not legally required):
- `maintenance_requests`, `work_orders` (operational)
- `inspections`, `compliance_items` (oversight)

### 5.6 Retention

Audit logs for financial and governance records should be retained for a minimum of **6 years** per the Strata Property Act record-keeping requirements, and ideally indefinitely given the minimal storage cost. Implement a configurable retention policy:

```sql
-- Example: archive audit records older than 7 years to cold storage
DELETE FROM audit_log WHERE performed_at < NOW() - INTERVAL '7 years';
```

---

## 6. Document / File Storage Strategy

### 6.1 Recommendation: Filesystem with Database Metadata

For a 12-lot strata corporation, the document corpus is small (likely under 5 GB total even after years of operation). A hybrid approach is optimal:

| Component | Storage Location | Rationale |
|-----------|-----------------|-----------|
| **Document metadata** | PostgreSQL `documents` table | Enables search, access control, categorisation |
| **File content** | Local filesystem (server) | Simple, fast, no external dependencies |
| **Off-site backup** | S3-compatible storage (Backblaze B2, Wasabi, or MinIO) | Disaster recovery |

### 6.2 Filesystem Layout

```
/data/strata-documents/
    /{year}/
        /minutes/
            2024-agm-minutes.pdf
            2024-03-council-minutes.pdf
        /financials/
            2024-annual-financial-statement.pdf
            2024-budget.pdf
        /bylaws/
            bylaw-amendments-2024.pdf
        /insurance/
            property-insurance-2024-2025.pdf
        /depreciation-reports/
            depreciation-report-2023.pdf
        /maintenance/
            roof-inspection-2024-06.pdf
        /correspondence/
            letter-to-owner-lot-5-2024-03.pdf
        /contracts/
            landscaping-contract-2024.pdf
        /strata-plan/
            strata-plan-VIS1234.pdf
        /form-b/
            form-b-lot-3-2024-09.pdf
```

### 6.3 File Naming and Integrity

- **Stored filename**: Use a UUID or hash-based filename on disk to avoid collisions and path traversal attacks. The original filename is preserved in the database metadata only.
- **Checksum**: Compute SHA-256 on upload and store in the `documents` table. Periodically verify checksums to detect corruption.
- **Mime-type validation**: Verify file content matches declared type on upload (defense against malicious uploads).

### 6.4 Why Not S3 as Primary Storage?

For 12 users on Salt Spring Island with potentially intermittent internet connectivity:

- **Latency**: Local filesystem access is faster and works offline.
- **Cost**: S3 adds API costs and egress fees (small, but unnecessary complexity).
- **Dependency**: A self-managed system should minimise external service dependencies.
- **Simplicity**: Filesystem storage requires no SDK, no credentials rotation, no IAM policies.

S3-compatible storage is ideal as a **backup target** (see Section 7), not as primary storage for this scale.

### 6.5 Why Not Store Files in the Database?

- Database backups become enormous and slow as document count grows.
- Binary data in PostgreSQL (using `bytea` or large objects) complicates queries and bloats WAL files.
- No benefit for this use case -- the documents are write-once, read-many artifacts.

---

## 7. Backup and Disaster Recovery

### 7.1 Strategy: Layered Backups with Off-Site Replication

For a self-managed system serving 12 owners with legal record retention obligations, the backup strategy must be:
- **Automated** (no reliance on someone remembering to run a backup)
- **Off-site** (protects against local hardware failure, fire, or theft)
- **Tested** (backups are worthless if restoration has never been verified)

### 7.2 Backup Components

| Component | Method | Frequency | Retention |
|-----------|--------|-----------|-----------|
| **PostgreSQL database** | `pg_dump` to compressed SQL | Daily at 02:00 | 30 daily, 12 monthly, 7 yearly |
| **Document files** | `rsync` to backup directory | Daily at 02:30 | Mirror (all files preserved) |
| **Off-site replication** | `rclone` sync to Backblaze B2 or Wasabi | Daily at 03:00 | Same retention as local |
| **Full system snapshot** | VPS provider snapshot | Weekly | 4 weekly snapshots |

### 7.3 Backup Script (Simplified)

```bash
#!/bin/bash
# /opt/strata-backup/backup.sh
# Run via cron: 0 2 * * * /opt/strata-backup/backup.sh

set -euo pipefail

BACKUP_DIR="/backups/strata"
DATE=$(date +%Y-%m-%d)
DB_NAME="strata_portal"

# 1. Database backup
pg_dump -Fc "$DB_NAME" > "$BACKUP_DIR/db/strata-$DATE.dump"

# 2. Document files backup
rsync -a --delete /data/strata-documents/ "$BACKUP_DIR/documents/"

# 3. Off-site sync (Backblaze B2 via rclone)
rclone sync "$BACKUP_DIR" b2:strata-backups-saltspring/ --transfers 4

# 4. Cleanup old local backups (keep 30 days)
find "$BACKUP_DIR/db" -name "*.dump" -mtime +30 -delete

# 5. Log success
echo "$DATE: Backup completed successfully" >> /var/log/strata-backup.log
```

### 7.4 Recovery Procedures

**Database recovery**:
```bash
pg_restore -d strata_portal /backups/strata/db/strata-2025-01-15.dump
```

**Document recovery**:
```bash
rsync -a /backups/strata/documents/ /data/strata-documents/
```

**Full disaster recovery** (new server):
1. Provision new VPS
2. Install PostgreSQL and application stack
3. Pull backups from Backblaze B2: `rclone sync b2:strata-backups-saltspring/ /backups/strata/`
4. Restore database and documents
5. Update DNS to point to new server

**Estimated recovery time**: 1-2 hours for a complete rebuild from off-site backups.

### 7.5 Backup Verification

- **Monthly**: Restore a database backup to a test instance and run integrity checks.
- **Quarterly**: Full disaster recovery drill -- spin up a second VPS, restore everything, verify application works.
- **Automated**: A daily script checks that backup files exist and are non-zero size, sending an email alert on failure.

### 7.6 Cost Estimate

- **Backblaze B2**: $0.005/GB/month storage, $0.01/GB egress. For 10 GB of data: ~$0.60 CAD/year.
- **VPS snapshots**: Usually included in VPS pricing.
- **Total backup cost**: Under $5 CAD/year.

---

## 8. Data Migration Considerations

### 8.1 Expected Source Data

A strata corporation transitioning to a digital portal will typically have:

| Source | Format | Volume Estimate |
|--------|--------|-----------------|
| Meeting minutes | Paper/PDF/Word | 5-20 years of documents |
| Financial statements | Excel/PDF/paper | 6+ years (statutory minimum) |
| Bylaws and amendments | PDF/paper | Entire history |
| Strata plan | PDF from LTSA | 1 document |
| Insurance policies | PDF | Current + recent expired |
| Depreciation report | PDF | 1-2 reports |
| Owner contact info | Spreadsheet/email list | 12 records |
| Maintenance history | Email threads/notes | Variable |
| Contractor contacts | Address book/notes | 5-20 contacts |

### 8.2 Migration Strategy

#### Phase 1: Structured Data Import

1. **Owner/lot data**: Prepare a CSV template with columns matching the `strata_lots` and `owners` tables. Manually enter or import from an existing spreadsheet.
2. **Financial data**: If historical financials exist in Excel, write a simple import script to map columns to the `transactions` table.
3. **Contractor list**: CSV import to `contractors` table.

#### Phase 2: Document Upload

1. **Bulk upload tool**: Build a simple admin tool that accepts a folder of files, auto-categorises based on subfolder name, and creates `documents` records.
2. **OCR for paper documents**: Scan paper records to PDF, then optionally run OCR (Tesseract) to extract text for search indexing.
3. **Naming convention**: Establish a consistent naming convention *before* migration to ensure documents are findable.

#### Phase 3: Verification

1. **Checklist**: Verify all statutory records (6 years of minutes, financial statements, bylaws) are present.
2. **Owner review**: Ask each owner to verify their lot details and contact information.
3. **Parallel operation**: Run the old record-keeping system (even if it is a filing cabinet) alongside the portal for 3-6 months.

### 8.3 Migration Tools

For a system this small, avoid heavy ETL frameworks. Simple scripts are sufficient:

```python
# Example: import owners from CSV
import csv
import psycopg2

conn = psycopg2.connect("dbname=strata_portal")
cur = conn.cursor()

with open('owners.csv') as f:
    reader = csv.DictReader(f)
    for row in reader:
        cur.execute("""
            INSERT INTO persons (first_name, last_name, email, phone)
            VALUES (%s, %s, %s, %s) RETURNING id
        """, (row['first_name'], row['last_name'], row['email'], row['phone']))
        person_id = cur.fetchone()[0]

        cur.execute("""
            INSERT INTO owners (person_id, lot_id, ownership_start)
            VALUES (%s, %s, %s)
        """, (person_id, row['lot_number'], row['ownership_start']))

conn.commit()
```

---

## 9. Search Indexing Strategy

### 9.1 Recommendation: PostgreSQL Full-Text Search (Built-In)

For 12 users searching a corpus of a few hundred documents and meeting minutes, PostgreSQL's native full-text search is more than adequate. Adding Elasticsearch or Meilisearch would be over-engineering.

### 9.2 Implementation

#### Text Search Columns

Add `tsvector` columns to searchable tables:

```sql
ALTER TABLE documents ADD COLUMN search_vector tsvector;
ALTER TABLE minutes ADD COLUMN search_vector tsvector;
ALTER TABLE bylaws ADD COLUMN search_vector tsvector;
ALTER TABLE motions ADD COLUMN search_vector tsvector;
ALTER TABLE maintenance_requests ADD COLUMN search_vector tsvector;

-- GIN index for fast search
CREATE INDEX idx_documents_search ON documents USING GIN(search_vector);
CREATE INDEX idx_minutes_search ON minutes USING GIN(search_vector);
CREATE INDEX idx_bylaws_search ON bylaws USING GIN(search_vector);
```

#### Auto-Update Triggers

```sql
CREATE OR REPLACE FUNCTION update_search_vector()
RETURNS TRIGGER AS $$
BEGIN
    NEW.search_vector :=
        setweight(to_tsvector('english', COALESCE(NEW.title, '')), 'A') ||
        setweight(to_tsvector('english', COALESCE(NEW.description, '')), 'B') ||
        setweight(to_tsvector('english', COALESCE(NEW.content, '')), 'C');
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_documents_search
    BEFORE INSERT OR UPDATE ON documents
    FOR EACH ROW EXECUTE FUNCTION update_search_vector();
```

#### Search Query

```sql
-- Search across all indexed content
SELECT
    'document' AS source,
    id,
    title,
    ts_rank(search_vector, query) AS rank
FROM documents, plainto_tsquery('english', 'roof repair estimate') AS query
WHERE search_vector @@ query
UNION ALL
SELECT
    'minutes' AS source,
    id,
    meeting_date::TEXT AS title,
    ts_rank(search_vector, query) AS rank
FROM minutes, plainto_tsquery('english', 'roof repair estimate') AS query
WHERE search_vector @@ query
ORDER BY rank DESC
LIMIT 20;
```

### 9.3 Document Content Indexing

For PDF documents, extract text at upload time and store in a `content_text` column:

- Use `pdftotext` (from poppler-utils) for PDF text extraction
- Use Tesseract OCR for scanned documents
- Index the extracted text in the `search_vector` column

### 9.4 Trigram Search for Fuzzy Matching

Enable the `pg_trgm` extension for similarity-based search (handling typos and partial matches):

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_documents_title_trgm ON documents USING GIN(title gin_trgm_ops);
```

This allows queries like:
```sql
SELECT * FROM documents WHERE title % 'deprecation report';  -- finds "depreciation report"
```

---

## 10. Scalability Considerations

### 10.1 Is Scalability Worth Worrying About for 12 Users?

**No.** The primary design goal should be **simplicity and maintainability**, not scalability. Here is the honest reality:

- **12 users** generating perhaps 100 database writes per day is trivial for any database, including SQLite.
- **Document storage** will grow by maybe 100-500 MB per year.
- **Search index** covers at most a few thousand records after decades of operation.
- **Concurrent requests** will rarely exceed 2-3 simultaneous users.

The biggest risk for this system is not performance bottlenecks -- it is **abandonment due to complexity**. If the system is too complex to maintain, the next strata council will revert to paper records and a shared Google Drive.

### 10.2 Simplicity-First Architecture Decisions

1. **Single server**: No microservices, no message queues, no caching layers. One application server, one database, one filesystem.

2. **Monolithic application**: One codebase, one deployment. The entire application can be understood by a single developer.

3. **No horizontal scaling**: Vertical scaling (upgrading the VPS) can handle 100x the current load if ever needed.

4. **Avoid premature optimisation**: Do not add Redis, Elasticsearch, CDN, or load balancers. These solve problems this system will never have.

5. **Database connection pooling**: The only "scalability" measure worth implementing. Use a connection pooler (built into most ORMs) to limit PostgreSQL connections to 10-20.

### 10.3 What If It Needs to Scale?

If the portal grows to serve multiple strata corporations (see Section 12), the architecture decisions made here remain sound:

- PostgreSQL scales vertically to millions of rows trivially.
- The RBAC schema supports multi-tenancy with a `strata_corporation_id` foreign key on every table.
- Document storage can be migrated to S3 if filesystem limits are reached.
- Full-text search can be offloaded to a dedicated search engine if query performance degrades.

But none of these changes should be implemented until there is evidence of an actual need.

---

## 11. Privacy and Data Protection (BC PIPA Compliance)

### 11.1 PIPA Obligations for Strata Corporations

Under BC's Personal Information Protection Act (PIPA), a strata corporation is an "organization" with the following obligations:

1. **Designate a privacy officer**: The strata corporation must designate someone responsible for PIPA compliance and make their contact information publicly available.
2. **Consent**: Obtain consent before collecting, using, or disclosing personal information (with some exceptions for strata governance purposes).
3. **Purpose limitation**: Collect only information necessary for strata management purposes.
4. **Access rights**: Owners have the right to access their own personal information held by the strata corporation.
5. **Accuracy**: Keep personal information accurate and up to date.
6. **Retention limits**: Do not keep personal information longer than necessary.
7. **Security safeguards**: Protect personal information with reasonable security measures.

### 11.2 Database Schema for PIPA Compliance

#### Privacy Officer Record

```sql
CREATE TABLE privacy_settings (
    id                    SERIAL PRIMARY KEY,
    privacy_officer_id    INT REFERENCES persons(id),
    privacy_policy_text   TEXT,
    last_reviewed         DATE,
    next_review_due       DATE
);
```

#### Consent Tracking

```sql
CREATE TABLE privacy_consents (
    id              SERIAL PRIMARY KEY,
    person_id       INT REFERENCES persons(id) NOT NULL,
    consent_type    VARCHAR(100) NOT NULL,  -- 'contact_info_collection', 'email_communications', 'photo_publication', etc.
    purpose         TEXT NOT NULL,
    granted_date    DATE NOT NULL,
    withdrawn_date  DATE,                   -- NULL = consent still active
    method          VARCHAR(50),            -- 'written_form', 'online_portal', 'email'
    evidence_doc_id INT REFERENCES documents(id)  -- Link to signed consent form
);
```

#### Data Access Requests

```sql
CREATE TABLE data_access_requests (
    id              SERIAL PRIMARY KEY,
    requester_id    INT REFERENCES persons(id) NOT NULL,
    request_date    DATE NOT NULL,
    request_type    VARCHAR(50) NOT NULL,    -- 'access', 'correction', 'deletion'
    description     TEXT,
    status          VARCHAR(50) DEFAULT 'received',  -- 'received', 'processing', 'completed', 'denied'
    response_date   DATE,
    response_notes  TEXT,
    handled_by      INT REFERENCES user_accounts(id)
);
```

### 11.3 Technical Safeguards

| Measure | Implementation |
|---------|----------------|
| **Encryption at rest** | PostgreSQL data directory on encrypted filesystem (LUKS on Linux) |
| **Encryption in transit** | TLS for all web traffic; SSL for database connections |
| **Access logging** | `document_access_log` table records every document view |
| **Session management** | Secure session tokens with expiry; automatic logout after inactivity |
| **Password security** | bcrypt/argon2 hashing; minimum complexity requirements |
| **Two-factor auth** | Optional TOTP (recommended for treasurer and president roles) |
| **Data minimisation** | Only collect fields actually needed; no tracking cookies or analytics |
| **Right to deletion** | Soft-delete with anonymisation capability for departed owners (retain records but redact PII) |

### 11.4 Data Retention Schema

```sql
CREATE TABLE data_retention_policies (
    id                SERIAL PRIMARY KEY,
    data_category     VARCHAR(100) NOT NULL,  -- 'financial_records', 'meeting_minutes', 'owner_contact', etc.
    retention_period  INTERVAL NOT NULL,       -- '6 years', '2 years', 'indefinite'
    legal_basis       TEXT,                    -- Reference to SPA or PIPA section
    review_schedule   INTERVAL DEFAULT '1 year'
);

-- Example policies
INSERT INTO data_retention_policies (data_category, retention_period, legal_basis) VALUES
('financial_records', '6 years', 'Strata Property Act s.35 - books of account'),
('meeting_minutes', '6 years', 'Strata Property Act s.35 - minutes of meetings'),
('owner_contact_info', '2 years after ownership ends', 'PIPA s.35 - no longer necessary'),
('maintenance_records', '6 years', 'Strata Property Act s.35'),
('bylaws', 'indefinite', 'Active legal instruments until repealed');
```

### 11.5 Anonymisation for Former Owners

When an owner sells their lot and PIPA retention requirements are met:

```sql
-- Anonymise personal information while preserving record integrity
UPDATE persons SET
    first_name = 'Former',
    last_name = 'Owner (Lot ' || (SELECT lot_number FROM strata_lots sl JOIN owners o ON o.lot_id = sl.id WHERE o.person_id = persons.id LIMIT 1) || ')',
    email = NULL,
    phone = NULL,
    mailing_address = NULL
WHERE id = :former_owner_person_id;
```

This preserves the linkage between governance records and the lot while removing personally identifiable information.

---

## 12. Multi-Tenancy Considerations

### 12.1 Current Scope: Single Strata Corporation

The portal is designed for **one strata corporation** (12 lots on Salt Spring Island). Multi-tenancy is not a current requirement.

### 12.2 Should We Design for Multi-Tenancy?

**No, but design so it is not impossible to add later.** The concrete recommendation:

1. **Include `strata_corporation_id` on all major tables** even for the single-tenant case. This costs nothing (one integer column) and makes future multi-tenancy a matter of adding rows rather than restructuring the schema.

2. **Do not build tenant isolation, tenant onboarding, or tenant-specific configuration.** This is speculative engineering that will never be needed if the portal serves only one strata corporation.

3. **Do not build SaaS billing, subscription management, or tenant admin dashboards.** These are entirely separate products.

### 12.3 Multi-Tenancy Patterns (For Future Reference Only)

If the portal were to evolve into a SaaS product, three patterns are available:

| Pattern | Description | Complexity | Data Isolation |
|---------|-------------|-----------|----------------|
| **Shared database, shared schema** | All tenants in the same tables, filtered by `strata_corporation_id` | Low | Low (application-enforced) |
| **Shared database, separate schemas** | Each tenant gets a PostgreSQL schema (`CREATE SCHEMA strata_VIS1234`) | Medium | Medium (database-enforced) |
| **Separate databases** | Each tenant gets their own PostgreSQL database | High | High (complete isolation) |

For a hypothetical expansion to serve 5-10 strata corporations on Salt Spring Island, the **shared schema** approach (pattern 1) with PostgreSQL Row-Level Security would be appropriate. The column already exists by recommendation (2) above.

### 12.4 Practical Schema Addition

```sql
-- Already included in the recommended schema:
ALTER TABLE strata_lots ADD COLUMN strata_corporation_id INT REFERENCES strata_corporation(id);
ALTER TABLE meetings ADD COLUMN strata_corporation_id INT REFERENCES strata_corporation(id);
ALTER TABLE transactions ADD COLUMN strata_corporation_id INT REFERENCES strata_corporation(id);
-- ... etc. for all major tables

-- For multi-tenancy, add RLS:
ALTER TABLE strata_lots ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON strata_lots
    USING (strata_corporation_id = current_setting('app.current_strata_id')::INT);
```

---

## 13. Recommended Schema Summary

### 13.1 Complete Table List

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
| **Total** | | **42** |

### 13.2 Key Indexes

Beyond primary keys and foreign keys, the following indexes are recommended:

```sql
-- Search performance
CREATE INDEX idx_documents_category ON documents(category_id);
CREATE INDEX idx_documents_upload_date ON documents(upload_date);
CREATE INDEX idx_transactions_date ON transactions(date);
CREATE INDEX idx_transactions_account ON transactions(account_id);
CREATE INDEX idx_meetings_date ON meetings(meeting_date);
CREATE INDEX idx_maintenance_requests_status ON maintenance_requests(status);
CREATE INDEX idx_work_orders_status ON work_orders(status);
CREATE INDEX idx_owners_lot ON owners(lot_id);
CREATE INDEX idx_owners_person ON owners(person_id);
CREATE INDEX idx_fee_payments_lot_period ON fee_payments(lot_id, period_covered);

-- Full-text search (GIN indexes on tsvector columns -- see Section 9)
-- Audit log (see Section 5)
-- Trigram search (see Section 9.4)
```

### 13.3 Common Columns on All Tables

Every table should include:

```sql
    created_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at    TIMESTAMPTZ,  -- soft delete (NULL = active)
```

With an auto-update trigger for `updated_at`:

```sql
CREATE OR REPLACE FUNCTION update_timestamp()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

---

## 14. Technology Stack Alignment

The database architecture is designed to work with any application framework. However, the following stack is recommended for alignment with the simplicity-first philosophy:

| Layer | Recommendation | Rationale |
|-------|---------------|-----------|
| **Database** | PostgreSQL 16+ | As detailed in Section 3 |
| **ORM / Query Builder** | Drizzle, Prisma, or SQLAlchemy | Type-safe queries; migration support |
| **Migrations** | Framework-native (e.g., Prisma Migrate, Alembic) | Version-controlled schema changes |
| **Connection pooling** | Built into ORM or PgBouncer | Limits connection count |
| **Backup** | pg_dump + rclone | See Section 7 |
| **Search** | PostgreSQL FTS (built-in) | See Section 9 |
| **File storage** | Local filesystem | See Section 6 |

---

## 15. References and Sources

- [BC Strata Property Act - Record Keeping Requirements](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/operating-a-strata/information-and-record-keeping)
- [PIPA and Strata Corporations - StrataPress](https://stratapress.com/personal-information-protection-act/)
- [Privacy Rights: Strata Corporations - BCCLA](https://bccla.org/wp-content/uploads/2019/02/privacy-strata-corporations.pdf)
- [Privacy Guidelines for Strata Corporations - CHOA](https://choa.bc.ca/wp-content/uploads/200-258-At-a-glance-Updated-Privacy-Guidelines-for-Strata-Corporations_Strata-Agents.pdf)
- [What Records Must the Strata Keep? - VISOA](https://visoa.bc.ca/resources/what-records-must-the-strata-keep/)
- [Common Property in Stratas - Province of BC](https://www2.gov.bc.ca/gov/content/housing-tenancy/strata-housing/understanding-stratas/common-property-and-limited-common-property)
- [SQLite vs PostgreSQL Comparison - Airbyte](https://airbyte.com/data-engineering-resources/sqlite-vs-postgresql)
- [PostgreSQL Audit Trails with Triggers](https://oneuptime.com/blog/post/2026-01-25-postgresql-audit-trails-triggers/view)
- [History Tracking with Postgres - The Gnar Company](https://www.thegnar.com/blog/history-tracking-with-postgres)
- [RBAC System Design - Medium](https://medium.com/@07rohit/designing-a-role-based-access-control-rbac-system-a-scalable-approach-441f05168933)
- [Databases vs Blob Storage - Medium](https://medium.com/@harshithgowdakt/databases-vs-blob-storage-what-to-use-and-when-d5b1ec0d11cd)
- [Guide to the Personal Information Protection Act - BC Government](https://www2.gov.bc.ca/assets/gov/business/business-management/protecting-personal-information/pipa-guide.pdf)
