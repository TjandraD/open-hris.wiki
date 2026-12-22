**Status:** Planned · Last updated: 22 Dec 2026

Employees request time off, a manager decides, and the system keeps count. The count lives in a ledger, so anyone can see why a balance is what it is.

> Balance = SUM of ledger days for one employee, leave type and leave year. Rows are never edited or deleted.

The leave year is the calendar year. A mistake gets a new row that corrects it. See (0005) in the [architecture decision records](https://github.com/TjandraD/open-hris/blob/main/docs/adr/).

## Ledger kinds

| Kind | Sign | Posted when |
|---|---|---|
| `grant` | + | Up front, for the whole year |
| `usage` | - | A request is approved |
| `reversal` | + | Approved leave is cancelled |
| `adjustment` | + or - | An HR admin corrects a balance; a note is mandatory |

A leave type has a name and `annual_grant_days`. The sample data uses 12 days of annual leave.

## Request states

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> approved
    pending --> rejected
    pending --> cancelled
    approved --> cancelled
    rejected --> [*]
    cancelled --> [*]
```

Only approval and the cancellation of approved leave write ledger rows.

## Flow

1. Choose a leave type, start date and end date.
2. Enter a reason.
3. Submit the request.
4. The current direct manager approves or rejects it. An HR admin does this when there is no manager.
5. On approval, the system fixes the day count and posts a `usage` row.
6. To cancel approved leave, the employee cancels and the system posts a `reversal`.

## Counting days

A request counts the company's working days in the range, minus [public holidays](Public-Holidays). Only full days count. A range that crosses a year posts one `usage` row per year. Later changes to holidays do not alter an approved count.

## Worked example

An employee has annual leave with 12 days. The working week is Monday to Friday. Tuesday 17 August 2027 is a public holiday.

| Event | Kind | Days | 2027 balance |
|---|---|---|---|
| Grant for 2027 | `grant` | +12 | 12 |
| Mon 16 to Fri 20 Aug approved: 5 working days minus 1 holiday | `usage` | -4 | 8 |
| Mon 4 to Tue 5 Oct approved | `usage` | -2 | 6 |
| That October leave is cancelled | `reversal` | +2 | 8 |
| HR adds a day, note "Correction agreed with employee" | `adjustment` | +1 | 9 |
| Thu 30 Dec 2027 to Tue 4 Jan 2028 approved, 2027 part (30, 31 Dec) | `usage` | -2 | 7 |

The same request posts a second row for 3 and 4 January 2028. If the 2028 `grant` of +12 is posted, the 2028 balance is 12 - 2 = 10. 1 and 2 January 2028 fall on a weekend.

## Rules

- A request may not exceed the balance minus other pending requests. With 7 days and 3 pending, a new request may ask for 4 at most.
- Requests of one employee may not overlap.
- A request with zero working days is refused.
- Nobody approves their own leave.
- Approval has one step.

## Who can do it

| Action | Who |
|---|---|
| Request and cancel own leave | Everyone with an employee record |
| Approve | Direct manager; HR admin only when there is no manager |
| Manage leave types, adjust balances | HR admin |

## The reason field

**The reason is stored as plain text.** The owner chose this exception to PII encryption, although people may write health details there.

## Edge cases

- A manager change while a request is pending moves approval to the current manager.
- Cancelling a pending request posts no ledger row.
- Cancelling leave that spans two years must return the days to each year.

## Screens

All people, companies and numbers are fake. Each title links to its HTML file. To click through the pages, clone the repository and open `design/index.html` in a browser.

**[Leave requests](https://github.com/TjandraD/open-hris/blob/main/design/leave-requests.html).** HR sees every request, and decides only when the employee has no manager.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/leave-requests.png" alt="Leave requests screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/leave-requests.png)

### On a phone

| Screen | What to notice |
|---|---|
| <a href="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/my-leave.png"><img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/my-leave.png" alt="My leave screen" width="240"></a> | **[My leave](https://github.com/TjandraD/open-hris/blob/main/design/my-leave.html)**<br>The balance is the last line of its own ledger. |
| <a href="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/request-leave.png"><img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/request-leave.png" alt="Request leave screen" width="240"></a> | **[Request leave](https://github.com/TjandraD/open-hris/blob/main/design/request-leave.html)**<br>The date strip shows which days count, and the line above the button shows what is left. |
| <a href="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/request-leave-refused.png"><img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/request-leave-refused.png" alt="Request refused screen" width="240"></a> | **[Request refused](https://github.com/TjandraD/open-hris/blob/main/design/request-leave-refused.html)**<br>The page explains the refusal and keeps the input. |
| <a href="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/team-leave.png"><img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/team-leave.png" alt="Team leave screen" width="240"></a> | **[Team leave](https://github.com/TjandraD/open-hris/blob/main/design/team-leave.html)**<br>A manager decides, with the balance after approval beside each request. |
| <a href="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/my-leave-empty.png"><img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/my-leave-empty.png" alt="First visit screen" width="240"></a> | **[First visit](https://github.com/TjandraD/open-hris/blob/main/design/my-leave-empty.html)**<br>A new employee sees the grant and no requests yet. |

<details>
<summary>More screens and states</summary>

**[One employee's leave](https://github.com/TjandraD/open-hris/blob/main/design/employee-leave.html).** HR reads the ledger and adds an adjustment with a note.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/employee-leave.png" alt="One employee's leave screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/employee-leave.png)

**[Leave types](https://github.com/TjandraD/open-hris/blob/main/design/leave-types.html).** Each leave type has a name and its days a year.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/leave-types.png" alt="Leave types screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/leave-types.png)

</details>

## Open questions

- Should a mid-year joiner get a pro-rata grant? v1 gives the full grant, and HR corrects it with an `adjustment`.
- Should unused days carry over? v1 has none, so the balance stays in its year.
- What posts the grant: a yearly job, a hire, or a new leave type? When does next year's grant exist?
- May an employee cancel leave that has started or passed?
- Does the system check the balance again at approval?
- Who approves when the manager has no user, or when the only HR admin has no manager?
- Does the manager see the reason?
