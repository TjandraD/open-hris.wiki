**Status:** Planned · Last updated: 22 Dec 2026

This page lists the v1 tables. Primary keys are bigint, and the schema lives in `structure.sql`.

> Every tenant table has a non-null `company_id`, and foreign keys between tenant tables include it.

## Diagram

```mermaid
erDiagram
    companies ||--o{ memberships : has
    users ||--o{ memberships : holds
    users ||--o{ sessions : opens
    companies ||--o{ invitations : issues
    companies ||--o{ departments : has
    companies ||--o{ positions : has
    companies ||--o{ employees : employs
    employees |o--o| memberships : "linked to"
    employees |o--o{ invitations : "linked to"
    employees ||--o{ job_assignments : has
    departments ||--o{ job_assignments : groups
    positions ||--o{ job_assignments : titles
    employees |o--o{ job_assignments : manages
    companies ||--o{ employee_imports : has
    memberships ||--o{ employee_imports : uploads
    companies ||--o{ public_holidays : lists
    companies ||--o{ leave_types : defines
    employees ||--o{ leave_requests : makes
    leave_types ||--o{ leave_requests : classifies
    memberships |o--o{ leave_requests : decides
    employees ||--o{ leave_ledger_entries : owns
    leave_types ||--o{ leave_ledger_entries : classifies
    leave_requests |o--o{ leave_ledger_entries : causes
    memberships |o--o{ leave_ledger_entries : creates
    companies ||--o{ audits : records
```

In the tables below, **Enc** marks a column that Active Record Encryption protects. Columns named `company_id` and `id` carry their usual meaning.

## Access

| Table | Column | Meaning | Enc |
|---|---|---|---|
| `companies` | `name`, `time_zone` | Company settings | |
| | `working_days` | Default Monday to Friday | |
| `users` | `email_address` | Login name, unique, deterministic | Yes |
| | `password_digest` | Password hash | |
| `sessions` | `user_id` | Signed-in user | |
| `memberships` | `user_id`, `role` | `employee` or `hr_admin`; unique per company and user | |
| | `employee_id` | Optional link | |
| `invitations` | `email_address` | Invited address, deterministic | Yes |
| | `role`, `employee_id` | What the person gets; the link is optional | |
| | `token_digest`, `expires_at`, `accepted_at` | Invitation lifecycle | |

`users` and `sessions` are global. `companies` is the tenant root. See [Tenancy](Tenancy).

## People and organisation

| Table | Column | Meaning | Enc |
|---|---|---|---|
| `departments` | `name` | Unique per company | |
| `positions` | `title` | Unique per company | |
| `employees` | `employee_number` | Unique per company | |
| | `name`, `email`, `phone`, `address` | Personal details | Yes |
| | `date_of_birth`, `national_id_number`, `emergency_contact` | Personal details | Yes |
| | `hired_on`, `terminated_on` | Status comes from these dates | |
| `job_assignments` | `employee_id`, `effective_from` | Unique together | |
| | `department_id`, `position_id` | Where and what | |
| | `manager_id` | An employee, optional | |
| `employee_imports` | `membership_id` | Who uploaded | |
| | `status`, `row_errors`, `expires_at` | Progress and errors without cell values | |
| | `content` | The uploaded CSV | Yes |

## Leave and calendar

| Table | Column | Meaning | Enc |
|---|---|---|---|
| `public_holidays` | `date`, `name` | One per company and date | |
| `leave_types` | `name`, `annual_grant_days` | Kind of leave and its yearly grant | |
| `leave_requests` | `employee_id`, `leave_type_id` | Who and which type | |
| | `starts_on`, `ends_on`, `days` | Range and counted days | |
| | `reason` | Plain text, a known trade-off | |
| | `status` | `pending`, `approved`, `rejected`, `cancelled` | |
| | `decided_by_id`, `decided_at` | Membership that decided, and when | |
| `leave_ledger_entries` | `employee_id`, `leave_type_id`, `leave_year` | What the row counts toward | |
| | `kind`, `days` | `grant`, `usage`, `reversal`, `adjustment`; signed days | |
| | `leave_request_id`, `created_by_id` | Optional source request and membership | |
| | `note` | Mandatory for an adjustment | |

## Audit

The `audited` gem records who changed what. Its `audits` table gets an added `company_id`, so audit rows are tenant rows. The gem filters the attributes that Rails encrypts.

## Encryption

Only email addresses used for lookup need deterministic encryption. Other encrypted values are non-deterministic, so the database cannot search or sort them. See [Employee Records](Employee-Records).

`employees.email` is non-deterministic, because login never reads it. Login uses `users.email_address`.
