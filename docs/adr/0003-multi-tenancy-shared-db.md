# ADR 0003: Multi-Tenancy Model — Shared Database, `school_id` Column

**Status:** Accepted
**Date:** 2026-07-29

## Context

The system is built as a portfolio project first, but with the explicit
intent to sell it to a real school and potentially onboard more schools
later. The tenancy model needs to be decided before schema/API work
begins, since retrofitting multi-tenancy is expensive.

Options: (a) separate database per school, (b) separate schema per school
within one database, (c) shared tables with a `school_id` column on every
row.

## Decision

**Shared tables, `school_id` column** (option c), enforced at the
application layer, with Postgres Row-Level Security planned as a later
defense-in-depth layer (not v1).

## Rationale

- Simplest to build and reason about for a single-school v1 launch, while
  still being structurally ready for multiple schools without a schema
  migration.
- Separate DB/schema per school adds real operational complexity
  (migrations must run N times, connection management scales with tenant
  count) that isn't justified until there's an actual second paying
  school.
- Shared-table model is the standard approach for SaaS products at this
  scale and is well understood/documented, which matters given this is
  also a learning project.

## Consequences

- Every query must be scoped by `school_id`, and this must never be
  accepted as client input — it's derived server-side from the
  authenticated user's session. A missed scope check is a data leak
  between schools.
- RLS is deferred, meaning app-layer enforcement is the *only* guard in
  v1. This is an accepted risk for now, tracked in
  `docs/ROADMAP.md` Phase 6, and should be treated as a blocking item
  before onboarding a real second school.
