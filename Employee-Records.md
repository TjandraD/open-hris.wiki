**Status:** Planned · Last updated: 22 Dec 2026

An employee record is the company's HR file for one person. HR admins create and maintain it. It exists with or without a login.

> The record outlives the access. A former employee loses access, and the company keeps the record.

## Fields

| Field | Encrypted | Notes |
|---|---|---|
| `employee_number` | no | Unique per company |
| `name` | yes | |
| `email` | yes | |
| `phone` | yes | |
| `address` | yes | |
| `date_of_birth` | yes | |
| `national_id_number` | yes | |
| `emergency_contact` | yes | |
| `hired_on` | no | |
| `terminated_on` | no | Empty while employed |

Status is not a column. The application derives it from `hired_on` and `terminated_on`. Department, position and manager live in [job assignments](Organisation-Structure).

v1 does not collect bank or tax details. They arrive with payroll in v3.

## Encryption and its limits

The application uses Rails Active Record Encryption (`encrypts`). See (0004) in the [architecture decision records](https://github.com/TjandraD/open-hris/blob/main/docs/adr/).

**The leave reason is plain text.** This is a deliberate exception chosen by the project owner. People may write health details there, so treat it as a known trade-off. Employee number, department, position, manager, dates, status and leave type are also plain.

**Name search decrypts in Rails.** The database cannot search an encrypted name. So the application loads the company's employees, decrypts them, then filters and sorts in Rails. Partial matches work. The design target is about 5,000 employees per company.

## Flows

Create an employee:

1. Open the new employee form.
2. Enter the employee number, personal details and `hired_on`.
3. Choose a department, position, manager and effective date.
4. Save the record.

Terminate an employee:

1. Open the record.
2. Enter `terminated_on`.
3. Save the record.

To create many employees at once, use [Employee Import](Employee-Import).

## Audit

The `audited` gem records who changed what. It filters encrypted attributes, so the audit trail does not copy personal data. Audit rows belong to the company.

## Who can do it

| Action | Who |
|---|---|
| View own record | Everyone with an employee record |
| View a direct report's work details | Manager, HR admin |
| View any full record including PII | HR admin |
| Create, edit, terminate | HR admin |

A manager sees job, dates and leave of direct reports, not their PII. See [Roles and Permissions](Roles-and-Permissions).

## Edge cases

- Two companies may use the same employee number.
- A second employee with an existing number in the same company is refused.
- An employee without a user cannot sign in but still appears in lists.
- A record with no manager sends leave approval to an HR admin.

## Screens

All people, companies and numbers are fake. Each title links to its HTML file. To click through the pages, clone the repository and open `design/index.html` in a browser.

**[Employees](https://github.com/TjandraD/open-hris/blob/main/design/employees.html).** Choosing a row draws the reporting line. The names in it lead to those people.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/employees.png" alt="Employees screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/employees.png)

**[Employee record](https://github.com/TjandraD/open-hris/blob/main/design/employee.html).** Job history, personal data and the reporting line of one person.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/employee.png" alt="Employee record screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/employee.png)

### On a phone

| Screen | What to notice |
|---|---|
| <a href="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/my-record.png"><img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/my-record.png" alt="My record screen" width="240"></a> | **[My record](https://github.com/TjandraD/open-hris/blob/main/design/my-record.html)**<br>Employees see their own record and ask HR to correct it. |

<details>
<summary>More screens and states</summary>

**[Add employee](https://github.com/TjandraD/open-hris/blob/main/design/add-employee.html).** The reporting line follows the chosen manager.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/add-employee.png" alt="Add employee screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/add-employee.png)

**[Add employee: errors](https://github.com/TjandraD/open-hris/blob/main/design/add-employee-errors.html).** The input stays, and each message leads to its field.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/add-employee-errors.png" alt="Add employee: errors screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/add-employee-errors.png)

**[Edit employee](https://github.com/TjandraD/open-hris/blob/main/design/edit-employee.html).** Position, department and manager change through Change job instead.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/edit-employee.png" alt="Edit employee screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/edit-employee.png)

**[Change job](https://github.com/TjandraD/open-hris/blob/main/design/change-job.html).** The panel compares the job before and after, and draws the new reporting line.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/change-job.png" alt="Change job screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/change-job.png)

**[Terminate](https://github.com/TjandraD/open-hris/blob/main/design/terminate-employee.html).** The page states the effect and lists what is still open.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/terminate-employee.png" alt="Terminate screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/terminate-employee.png)

**[Employees: no match](https://github.com/TjandraD/open-hris/blob/main/design/employees-no-results.html).** The panel offers other ways to find an employee.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/employees-no-results.png" alt="Employees: no match screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/employees-no-results.png)

</details>

## Open questions

- What are the status names, and what status has an employee whose `hired_on` is in the future?
- Which fields are required?
- How does a company rehire a former employee?
- May an employee ask to correct their own details inside the app?
