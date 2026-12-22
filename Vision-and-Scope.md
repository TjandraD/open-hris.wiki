open-hris is a portfolio-quality HRIS that many companies share as one service. It does a few HR jobs well and stays easy to read.

> Small, polished, and easy for a stranger to read and run.

When a feature and that rule conflict, the rule wins.

## Purpose

HR data is sensitive, and a shared system must keep each company's data apart. The project shows how to do that in an ordinary Rails application. It uses two separate locks for [tenancy](Tenancy) and encrypts personal data.

## Who it is for

| Reader or user | What they get |
|---|---|
| HR admin | One place for employee records, the organisation structure, leave and public holidays |
| Manager | The work details of direct reports, and their leave requests to approve |
| Employee | Their own record and their own leave |
| Operator | A command that creates a company and invites its first HR admin |
| Developer | A small Rails codebase with tests and written decisions |

[Roles and Permissions](Roles-and-Permissions) gives the exact rules.

## In v1

- Tenancy and login by invitation.
- [Employee records](Employee-Records) with job history.
- [Organisation structure](Organisation-Structure): departments, positions and managers.
- [Employee import](Employee-Import) from CSV.
- [Public holidays](Public-Holidays) and the working week.
- [Leave](Leave): leave types, requests, approval and the leave ledger.

The HR screens are the product. The project does not use a generated admin panel such as ActiveAdmin.

## Country-neutral core

The core holds no country rules. Indonesian values appear only as sample data and settings, such as 12 days of annual leave and Indonesian public holidays. The project has no country plugin system. All sample data is fake.

## Later

| Version | Content |
|---|---|
| v2 | Attendance and overtime |
| v3 | Payroll, THR, BPJS and PPh 21 |

The [Glossary](Glossary) explains the three Indonesian terms.

These are not in v1 and may come later:

- Google sign-in.
- A Bahasa Indonesia interface.
- Half-day leave, monthly accrual and carry-over.
- An operator admin screen.
- Custom roles.
- A hosted demo.

## Never

- Recruitment.
- Performance reviews.
- Earned wage access.

## Boundaries for contributors

All text in the repository and the wiki is English. Nobody can sign up from a public page. A company exists only after the operator creates it, and a person joins only by invitation.
