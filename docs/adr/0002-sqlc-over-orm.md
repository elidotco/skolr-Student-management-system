# ADR 0002: Database Access — sqlc over an ORM

**Status:** Superseded by [ADR 0005](0005-database-postgres-prisma.md)
**Date:** 2026-07-29
**Superseded:** 2026-07-30

> Kept for record. sqlc is Go-specific; superseded by the Node.js switch.
> See ADR 0005 for the Node/TypeScript database-access decision.

## Context

Go database-access options considered: GORM (ORM), sqlc (generates
type-safe Go from hand-written SQL), or the standard library `database/sql`
directly.

## Decision

Use **sqlc**.

## Rationale

- The project's explicit goal includes learning backend fundamentals
  deeply, not just shipping fast. sqlc requires writing real SQL for
  every query, which builds actual Postgres/SQL fluency.
- Generated code is type-safe (compile-time checked against the schema)
  without hiding what queries actually run — important for a system with
  audit logging and reporting, where "what exactly happened in the
  database" needs to be traceable.
- Avoids ORM pitfalls like N+1 queries generated implicitly, or unclear
  generated SQL that's hard to reason about under load.
- Raw `database/sql` was rejected as strictly more boilerplate than sqlc
  for the same amount of learning value — sqlc still requires writing the
  SQL, just removes the manual struct-scanning code.

## Consequences

- Every new query requires writing SQL + regenerating code (`sqlc
  generate`), which is a slower loop than an ORM's method chaining.
- Complex dynamic queries (e.g. flexible filtering on the audit log
  endpoint) need more deliberate query design up front, since sqlc
  queries are static SQL, not composable at runtime like an ORM query
  builder.
