**Status:** Planned · Last updated: 22 Dec 2026

The organisation structure says where each employee works, what they do, and who manages them. Leave approval and manager rights both depend on it.

> A change to someone's job is a new row. The application does not overwrite history.

## The three parts

| Part | Fields | Rule |
|---|---|---|
| Department | `name` | Unique per company. Flat list, no nesting in v1. |
| Position | `title` | Unique per company |
| Job assignment | `employee_id`, `department_id`, `position_id`, `manager_id`, `effective_from` | One per employee and date |

The manager is an employee and is optional.

## Which assignment is current

The current job assignment is the latest one whose `effective_from` is not in the future.

| `effective_from` | Position | On 1 Jun 2027 |
|---|---|---|
| 4 Jan 2027 | Engineer | Past |
| 3 May 2027 | Senior Engineer | **Current** |
| 2 Aug 2027 | Lead Engineer | Future |

This lets HR enter a promotion early. The new position and manager take effect on their date without anyone returning to the screen. "Today" needs a time zone, and each company has a `time_zone` setting.

## Manager

The system never stores "manager" as a role. A person is a manager when at least one current job assignment of another employee names them. Moving the last direct report away removes the manager's rights.

## Flows

Add a department or position:

1. Open the list.
2. Enter a unique name or title.
3. Save.

Change someone's job:

1. Open the employee record.
2. Add a job assignment.
3. Choose the department, position and manager.
4. Set `effective_from`.
5. Save.

## Who can do it

| Action | Who |
|---|---|
| Manage departments and positions | HR admin |
| Add job assignments | HR admin |
| View a direct report's job | Manager, HR admin |

Departments and positions arrive in issue 4. Job assignments arrive with employee records in issue 5.

## Rules and edge cases

- Department names and position titles may repeat across companies, never inside one.
- A job assignment can point only to rows of the same company.
- Two assignments for one employee cannot share an `effective_from`.
- An employee with no manager is valid. An HR admin approves their leave.

## Screens

All people, companies and numbers are fake. Each title links to its HTML file. To click through the pages, clone the repository and open `design/index.html` in a browser.

**[Departments](https://github.com/TjandraD/open-hris/blob/main/design/departments.html).** A flat list. The panel renames a department and shows some of its employees.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/departments.png" alt="Departments screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/departments.png)

**[Positions](https://github.com/TjandraD/open-hris/blob/main/design/positions.html).** The same pattern as departments.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/positions.png" alt="Positions screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/positions.png)

## Open questions

- What happens when HR deletes a department or position that a job assignment uses?
- Must the application refuse manager loops, including someone who manages themself?
- May HR correct a mistaken job assignment in place, or only add a new one? A second row cannot share the date.
- What happens to direct reports when their manager is terminated?
- Is "today" for the current assignment taken from the company's `time_zone`?
