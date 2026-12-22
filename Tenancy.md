**Status:** Planned · Last updated: 22 Dec 2026

Many companies share one installation and one database. A single missed filter in one query could show one company's employees to another. Tenancy is the design that prevents this.

> Every tenant row belongs to one company, and no request or job reads another company's rows.

## The two locks

Each lock works without the other. A bug must break both to leak data.

| Lock | Where | What it does |
|---|---|---|
| Scoping | Rails | Limits every tenant query to the current company |
| Row-level security | Postgres | Hides rows whose `company_id` differs from the session setting |

Every tenant table has a non-null `company_id`. A test checks that every tenant table has both the column and a row-level security policy. Foreign keys between tenant tables include `company_id`, so a row can never point at another company's row.

The row-level security decision is in the [architecture decision records](https://github.com/TjandraD/open-hris/blob/main/docs/adr/) (0002).

## When no company is set

The system fails closed.

| Layer | Behaviour with no current company |
|---|---|
| Rails | A tenant query raises an error |
| Postgres | The policy matches nothing, so the query returns no rows |

The current company comes from the membership chosen in the session. The application does not use subdomains.

The setting must never leak to the next request through the connection pool. Issue 1 decides the mechanism, for example `SET LOCAL` in a transaction or set and reset.

## The policy

This SQL is an illustration, not the final migration.

```sql
-- Illustration only
ALTER TABLE departments ENABLE ROW LEVEL SECURITY;

CREATE POLICY company_isolation ON departments
  USING (
    company_id =
      NULLIF(current_setting('app.current_company_id', true), '')::bigint
  );
```

An unset setting becomes `NULL`, and `NULL` matches no row. The schema lives in `structure.sql`, because `schema.rb` cannot store these policies.

## Two database roles

| Role | Used by | Rights |
|---|---|---|
| Owner role | Migrations and operator commands | Owns the tables |
| App role | The running application | Restricted |

The split matters. Superusers bypass row-level security, and table owners bypass it by default. An application that connects as the owner would have only one lock.

## Global tables and the memberships exception

| Table | Kind |
|---|---|
| `companies` | Tenant root |
| `users`, `sessions` | Global, not tenant tables |
| `memberships` | Tenant table with a second policy |

After login, the application must list the user's memberships before anyone has chosen a company. So `memberships` needs a second policy on the current user. That policy lets a user see their own memberships and nothing else from other companies. See (0003) in the [architecture decision records](https://github.com/TjandraD/open-hris/blob/main/docs/adr/).

## Background jobs

A job has no request and therefore no session. It follows three steps.

1. Carry the company id in the job arguments.
2. Set the current company before any other work.
3. Load records by id.

Job arguments hold record ids, never PII.

## Open questions

- An invited person has no current company when they open the invitation link. How does the app find the `invitations` row under row-level security?
- Does `companies` need its own policy?
- What is the session setting for the current user called, and does the second `memberships` policy allow reads only?
