**Status:** Planned · Last updated: 22 Dec 2026

A company that joins with 200 employees should not type 200 forms. The import creates employees from one CSV file, after showing HR every problem in it.

> All or nothing. Every row saves in one transaction, or no row saves.

v1 reads CSV only and only creates. An existing employee number is an error, not an update.

## Template columns

| Column | Note |
|---|---|
| `employee_number` | Must be new |
| `name`, `email`, `phone`, `address` | Personal details |
| `date_of_birth`, `national_id_number`, `emergency_contact` | Personal details |
| `hired_on` | Hire date |
| `department` | Must already exist |
| `position` | Must already exist |
| `manager_employee_number` | An existing employee or another row in the same file |

Create departments and positions first. See [Organisation Structure](Organisation-Structure).

## Flow

1. Download the template.
2. Fill in one row per employee.
3. Upload the file.
4. Wait while a background job checks every row.
5. Read the preview and its errors by row.
6. Fix the file and upload again if the import is invalid.
7. Confirm a ready import.

Only an import in state `ready` can be confirmed.

## States

```mermaid
stateDiagram-v2
    [*] --> uploaded
    uploaded --> checking
    checking --> invalid : errors found
    checking --> ready : all rows pass
    ready --> importing : HR confirms
    importing --> completed : all rows saved
    ready --> cancelled : HR cancels
    ready --> expired : time limit
    invalid --> expired : time limit
    completed --> [*]
    cancelled --> [*]
    expired --> [*]
```

| State | Meaning |
|---|---|
| `uploaded` | The file is stored and waits for the job |
| `checking` | The job reads every row |
| `invalid` | At least one row has an error |
| `ready` | Every row passed |
| `importing` | The rows are being saved |
| `completed` | All rows saved |
| `cancelled` | HR stopped it |
| `expired` | It passed its time limit |

## Handling the file

The CSV holds PII, so the application treats it with care.

- The content lives in an encrypted database column, never as a stored file.
- The application clears it when the import completes, is cancelled or expires. An import expires after 24 hours at most.
- On completion, the clearing happens in the same transaction that saves the rows.
- A row error stores the row number, column and message, never the cell value.
- Job arguments carry the record id only.

The import never sends invitations. HR invites people as a separate step.

## Who can do it

Only an HR admin can upload, preview, confirm or cancel an import. The `employee_imports` row records the membership that uploaded it.

## Edge cases

- One bad row makes the whole import `invalid`.
- A number repeated inside the file cannot save, because numbers are unique per company.
- A manager may appear lower in the file than the employee who reports to them.
- A file with an unknown department or position is invalid. The import does not create them.

## Screens

All people, companies and numbers are fake. Each title links to its HTML file. To click through the pages, clone the repository and open `design/index.html` in a browser.

**[Errors](https://github.com/TjandraD/open-hris/blob/main/design/import-errors.html).** Rows are numbered as in a spreadsheet, so row 1 holds the column names. Cell values never show.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/import-errors.png" alt="Errors screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/import-errors.png)

**[Ready to confirm](https://github.com/TjandraD/open-hris/blob/main/design/import-ready.html).** The button names the effect. Nothing is saved before it.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/import-ready.png" alt="Ready to confirm screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/import-ready.png)

<details>
<summary>More screens and states</summary>

**[Start an import](https://github.com/TjandraD/open-hris/blob/main/design/import-start.html).** The steps, the 12 columns and the upload.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/import-start.png" alt="Start an import screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/import-start.png)

**[Checking](https://github.com/TjandraD/open-hris/blob/main/design/import-checking.html).** HR can leave the page while the check runs.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/import-checking.png" alt="Checking screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/import-checking.png)

**[Done](https://github.com/TjandraD/open-hris/blob/main/design/import-done.html).** The file is gone, and nobody received an invitation.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/import-done.png" alt="Done screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/import-done.png)

</details>

## Open questions

- Which state follows when saving fails, for example because data changed after the check?
- Can HR cancel, or can time expire, an import in `uploaded`, `checking` or `invalid`?
- What `effective_from` does the first job assignment get: `hired_on` or the import date?
- Which columns are required, and which date format does the template use?
- What limits apply to file size and row count?
