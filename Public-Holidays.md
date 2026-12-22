**Status:** Planned · Last updated: 22 Dec 2026

Public holidays do not count as leave. Each company keeps its own list, because companies in different places observe different days.

> One company, one list, at most one public holiday per date.

The core stays country-neutral. The seeds show Indonesian public holidays as sample data only.

## Fields

| Field | Meaning |
|---|---|
| `date` | The holiday; unique per company |
| `name` | What HR calls it |

v1 has no automatic feed. An HR admin enters and maintains the list.

## The working week

Each company has `working_days`, with Monday to Friday as the default. Public holidays and working days together decide how many days a [leave request](Leave) costs.

| Date in a request | Counts as leave |
|---|---|
| Working day | Yes |
| Working day that is a public holiday | No |
| Non-working day | No |
| Non-working day that is a public holiday | No, and it is not subtracted twice |

For example, Monday 16 to Friday 20 August 2027 holds five working days. With a public holiday on Tuesday 17 August, the request counts four.

## Flows

Add a public holiday:

1. Open the public holiday list.
2. Enter the date and name.
3. Save.

Remove or correct a public holiday:

1. Select the entry.
2. Change it or delete it.
3. Save.

## Rules

- The application refuses a second holiday on the same date in one company.
- Two companies may list the same date.
- The system fixes a leave day count at approval. A later change to the list does not alter it.

That last rule keeps the ledger stable. Suppose HR adds a holiday inside leave that is already approved. The employee's balance stays as it was. An HR admin can return the day with an `adjustment` and a note.

## Who can do it

| Action | Who |
|---|---|
| Add, change, delete public holidays | HR admin |
| Count holidays in a leave request | The system |

## Edge cases

- A request made only of public holidays and non-working days counts zero and is refused.
- A request that crosses a year uses the holidays of both years.
- A company with no list simply subtracts nothing.

## Screens

All people, companies and numbers are fake. Each title links to its HTML file. To click through the pages, clone the repository and open `design/index.html` in a browser.

**[Public holidays and working week](https://github.com/TjandraD/open-hris/blob/main/design/public-holidays.html).** HR adds, corrects and deletes holidays, and sets the working days.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/public-holidays.png" alt="Public holidays and working week screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/public-holidays.png)

<details>
<summary>More screens and states</summary>

**[A year with no holidays](https://github.com/TjandraD/open-hris/blob/main/design/public-holidays-empty.html).** The page shows what a missing holiday costs.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/public-holidays-empty.png" alt="A year with no holidays screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/public-holidays-empty.png)

</details>

## Open questions

- Who can change `working_days` and `time_zone`? The permission table does not say.
- Can employees and managers view the list?
- Does a change to the list or to `working_days` recount pending requests?
