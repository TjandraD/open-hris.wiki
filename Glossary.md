The project uses one term for one thing. Use these words in code, screens, issues and these pages.

## People and access

| Term | Definition |
|---|---|
| company | One customer of the system. It owns its own data. |
| employee | The HR record of a person who works, or worked, for a company. |
| user | A login. It is separate from the employee record. |
| membership | The link between a user and a company. It holds the role and may point to an employee. |
| invitation | An offer to join a company. It is the only way in. |
| HR admin | The role that manages HR data for one company. |
| manager | Anyone with at least one current direct report. The system never stores this as a role. |
| operator | The person who runs the installation. |

## Organisation

| Term | Definition |
|---|---|
| department | A named group inside a company. v1 has a flat list. |
| position | A job title inside a company. |
| job assignment | The department, position and manager of an employee from a given date. |

## Leave

| Term | Definition |
|---|---|
| leave type | A kind of leave with an annual grant, such as annual leave. |
| leave request | An employee's request to be away from a start date to an end date. |
| leave year | A calendar year. |
| leave ledger | The list of signed day entries. Rows are never edited or deleted. |
| balance | The sum of the ledger days for one employee, leave type and leave year. |
| public holiday | A date on the company's list that does not count as leave. |

## System

| Term | Definition |
|---|---|
| import | One upload of a CSV file that creates employees. |
| tenant (adjective only) | Describes data that belongs to one company, as in "tenant table". |
| PII | Personally identifiable information, such as a name or a national ID number. |
| row-level security | A Postgres feature that hides rows a session may not see. |

## Indonesian terms (v3)

| Term | Meaning |
|---|---|
| THR | *Tunjangan Hari Raya*, the religious holiday allowance. Employers pay it to employees ahead of a major religious holiday, on top of salary. |
| BPJS | *Badan Penyelenggara Jaminan Sosial*, Indonesia's social security system. It covers health and employment programmes, and employers and employees contribute. |
| PPh 21 | *Pajak Penghasilan Pasal 21*, income tax under Article 21. Employers withhold it from employee pay. |

None of these three is part of v1.
