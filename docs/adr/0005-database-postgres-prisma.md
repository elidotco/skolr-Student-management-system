# ADR 0005: Database — PostgreSQL + Prisma

**Status:** Accepted
**Date:** 2026-07-30
**Supersedes:** [ADR 0002](0002-sqlc-over-orm.md)

## Context

Following the switch to Node/TypeScript (ADR 0004), the database decision
was reopened. MongoDB was briefly considered (fitting a "MERN" stack) but
rejected: the domain is fundamentally relational — a student belongs to
one class at a time, attendance records reference a student+class+date
uniquely, grades reference student+subject+term uniquely, report cards
aggregate across grades and attendance for a student+term. These are
exactly the constraints (foreign keys, unique constraints, joins) that a
relational database enforces natively and a document database would
require re-implementing in application code, with weaker guarantees.

## Decision

Use **PostgreSQL** as the database, accessed via **Prisma** as the
ORM/query layer, in TypeScript.

## Rationale

- The relational schema already designed (see `docs/DATABASE.md`) maps
  directly to Postgres tables with real foreign keys and constraints —
  no redesign needed, just a change of access layer from the original
  Go/sqlc plan.
- Prisma is the standard type-safe ORM for Node/TypeScript + Postgres:
  generates fully-typed query results from the schema, includes a
  migration system (`prisma migrate`) equivalent in spirit to the
  versioned SQL migrations originally planned, and has strong tooling
  (Prisma Studio for inspecting data during development).
- Compared to the earlier sqlc plan (ADR 0002), Prisma trades some raw
  SQL learning depth for significantly faster iteration — an acceptable
  trade now that the primary learning goal shifted to TypeScript
  discipline rather than SQL fluency specifically (see ADR 0004). Raw
  SQL is still written where Prisma's query builder can't express
  something efficiently (e.g. complex reporting aggregates).
- Keeps Supabase as a viable hosting option for Postgres, consistent
  with prior project experience, without requiring its client SDK —
  Prisma connects directly via the Postgres connection string.

## Consequences

- `docs/DATABASE.md`'s entity descriptions remain valid; only the
  "source of truth" and migration tooling references change (Prisma
  schema + `prisma migrate` instead of raw `.sql` files +
  `golang-migrate`).
- Enum types (`user_role`, `attendance_status`) are defined in the Prisma
  schema and map to native Postgres enums.
- Multi-tenancy enforcement (ADR 0003) is unaffected — still enforced at
  the application layer via `school_id` scoping in every query, now
  written as Prisma `where` clauses built from the authenticated
  request context rather than hand-written SQL `WHERE` clauses.
