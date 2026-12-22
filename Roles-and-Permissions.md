**Status:** Planned · Last updated: 22 Dec 2026

A person signs in as a user and acts inside one company through a membership. The membership decides what they may see and do.

> The system stores two roles, `employee` and `hr_admin`. It never stores "manager".

## Users, employees and memberships

| Record | What it is |
|---|---|
| User | A login, with email address and password |
| Employee | The HR record |
| Membership | Joins a user to a company, holds the role, optionally points to an employee |

A former employee loses access, but the company keeps the record.

A manager is anyone with at least one current direct report. The current [job assignments](Organisation-Structure) decide this, so it changes when they change.

The operator is not a role inside a company. The operator runs the installation and creates each company with `bin/rails companies:create`. The same command invites the first HR admin.

## Permissions

| Action | Employee | Manager | HR admin |
|---|---|---|---|
| View own record | yes | yes | yes |
| View direct reports' work details (job, dates, leave) | no | yes | yes |
| View any employee's full record including PII | no | no | yes |
| Create, edit and terminate employees; import | no | no | yes |
| Manage departments, positions, leave types, public holidays | no | no | yes |
| Request and cancel own leave | yes | yes | yes |
| Approve leave | no | direct reports only | only when the employee has no manager |
| Adjust leave balances | no | no | yes |
| Invite people | no | no | yes |

**Nobody approves their own leave.**

Pundit enforces these rules. Hiding a button is not enough, so the server checks every action.

## Signing in

The application uses the authentication built into Rails 8. It has no public sign-up.

1. An HR admin creates an invitation with an email address and a role.
2. The invited person opens the invitation and accepts it.
3. The person signs in.
4. With one membership, the app opens that company.
5. With several memberships, the app shows the company picker.

The invitation stores a digest of its token, an expiry time and an acceptance time.

## Edge cases

- A manager without direct reports after a reorganisation loses manager rights at once.
- A future-dated job assignment gives no rights until its date arrives.
- One user can be an HR admin in one company and an employee in another.

## Screens

All people, companies and numbers are fake. Each title links to its HTML file. To click through the pages, clone the repository and open `design/index.html` in a browser.

**[Invitations](https://github.com/TjandraD/open-hris/blob/main/design/invitations.html).** An HR admin sends an invitation and sees which ones wait, expired or were accepted.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/invitations.png" alt="Invitations screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/invitations.png)

**[Choose a company](https://github.com/TjandraD/open-hris/blob/main/design/choose-company.html).** Only a person with several memberships sees this page.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/choose-company.png" alt="Choose a company screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/choose-company.png)

### On a phone

| Screen | What to notice |
|---|---|
| <a href="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/accept-invitation.png"><img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/accept-invitation.png" alt="Accept an invitation screen" width="240"></a> | **[Accept an invitation](https://github.com/TjandraD/open-hris/blob/main/design/accept-invitation.html)**<br>A new person chooses a password. |
| <a href="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/accept-invitation-existing.png"><img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/accept-invitation-existing.png" alt="Join a second company screen" width="240"></a> | **[Join a second company](https://github.com/TjandraD/open-hris/blob/main/design/accept-invitation-existing.html)**<br>A person who already has a login signs in to add the company. |
| <a href="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/accept-invitation-expired.png"><img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/accept-invitation-expired.png" alt="Expired invitation screen" width="240"></a> | **[Expired invitation](https://github.com/TjandraD/open-hris/blob/main/design/accept-invitation-expired.html)**<br>The page sends the person back to their HR admin. |

<details>
<summary>More screens and states</summary>

**[Sign in](https://github.com/TjandraD/open-hris/blob/main/design/sign-in.html).** There is no sign-up link, because people join by invitation only.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/sign-in.png" alt="Sign in screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/sign-in.png)

**[Sign in: refused](https://github.com/TjandraD/open-hris/blob/main/design/sign-in-error.html).** The message does not say whether the email or the password is wrong.

[<img src="https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/sign-in-error.png" alt="Sign in: refused screen" width="800">](https://raw.githubusercontent.com/wiki/TjandraD/open-hris/images/sign-in-error.png)

</details>

## Open questions

- How long does an invitation stay valid?
- How does a person who already has a user accept an invitation to a second company?
- What removes access on termination: deleting the membership, or a check on the termination date?
- Does a terminated direct report still make someone a manager?
- Who approves the leave of an HR admin who has no manager, when the company has no second HR admin?
