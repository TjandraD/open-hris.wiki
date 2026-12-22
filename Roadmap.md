The project ships in three versions. Each version adds one layer on top of the one before it.

## v1: people and leave

v1 is eight issues, built in this order.

| # | Item | What it delivers | Depends on | Spec |
|---|---|---|---|---|
| 1 | Tenancy base | Companies, tenant scoping, row-level security, two database roles, two demo companies | None | [Tenancy](Tenancy) |
| 2 | Login, invitations and memberships | Sign-in, invitations, company picker | 1 | [Roles and Permissions](Roles-and-Permissions) |
| 3 | Company creation command | The operator creates a company and invites its first HR admin | 1, 2 | [Tenancy](Tenancy) |
| 4 | Organisation structure | Departments and positions | 1, 2 | [Organisation Structure](Organisation-Structure) |
| 5 | Employee records and job history | Records, encryption, audit, name search | 4 | [Employee Records](Employee-Records) |
| 6 | Employee import | Create many employees from one CSV file | 5 | [Employee Import](Employee-Import) |
| 7 | Public holidays and working week | The calendar that leave counting uses | 1, 2 | [Public Holidays](Public-Holidays) |
| 8 | Leave | Leave types, requests, approval, ledger | 5, 7 | [Leave](Leave) |

The order follows risk. Tenancy comes first, because adding it later would mean changing every table and query. Leave comes last, because it needs employees, managers and public holidays.

## v2: attendance and overtime

v2 adds attendance and overtime on top of the v1 employee records. It has no design yet. It gets its own wiki pages before any code starts.

## v3: payroll

v3 adds payroll, THR, BPJS and PPh 21. These carry Indonesian rules, which the [Glossary](Glossary) introduces. The project collects bank and tax details only from this version, because nothing earlier needs them. v3 has no design yet.

## Not scheduled

[Vision and Scope](Vision-and-Scope) lists the ideas that may come later and the features the project will never build.

## How work moves

Each item is a GitHub issue with one pull request. A branch is named `{issue}-short-description`. A commit reads `type(scope): short description (#issue)` on one line, under 70 characters. The pull request says `Closes #n`. CI must be green and test coverage must be 100%.
