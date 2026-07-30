# Database

Schema source of truth: [`backend/db/migrations/0001_init.up.sql`](../backend/db/migrations/0001_init.up.sql)

## Entity overview

```
schools ──┬── memberships ── users ── refresh_tokens
          ├── academic_years ── terms
          ├── classes ── students
          ├── subjects
          ├── attendance_records
          ├── grades
          ├── report_cards
          └── audit_logs
```

## Tables

### `schools`
The tenant root. Every other business table references `school_id`
(directly or transitively) so that a single deployment can serve multiple
schools without data leaking between them.

### `users` / `memberships`
Auth identity (`users`) is separate from school-scoped role (`memberships`)
because one person can plausibly belong to more than one school (e.g. a
teacher who also tutors elsewhere, or a super_admin managing several
schools on the platform). `role` lives on `memberships`, not `users`.

### `refresh_tokens`
Refresh tokens are stored **hashed**, never in plaintext, so a database
leak doesn't hand out valid tokens. Each has an expiry and can be revoked
(logout, password change, suspected compromise).

### `academic_years` / `terms`
A school's calendar. `terms` (Term 1/2/3) are what attendance and grades
are actually scoped to for reporting.

### `classes`
A class/section (e.g. "Basic 5A"). Has an optional `teacher_id` for the
form/class teacher, used for ownership checks (a teacher can only mark
attendance for their own class unless they're an admin).

### `students`
Core student record. `admission_number` is unique per school (not
globally), since two different schools may use overlapping numbering
schemes.

### `attendance_records`
One row per student per day. The `UNIQUE (student_id, date)` constraint
prevents double-marking; re-marking the same day is an *update*, not an
insert — this is enforced at the handler level and logged in `audit_logs`.

### `grades`
Raw scores per student/subject/term. `report_cards` are generated *from*
this data, not the source of truth themselves.

### `report_cards`
Represents a generated (or draft) report for a student/term. `pdf_path`
points to storage once generated. Kept `draft`/`final` so a report can be
regenerated/corrected before being marked final and sent to parents.

### `audit_logs`
Append-only. Every significant mutation writes here: actor, action,
entity type/id, and a `metadata` JSONB blob for context (e.g. before/after
values on a correction). This table is never updated or deleted from the
application layer.

## Indexing notes

- `attendance_records (school_id, date)` and `(class_id, date)` — the two
  most common query patterns (daily attendance for a school, daily
  attendance for a class).
- `audit_logs (school_id, created_at DESC)` — audit trail is always viewed
  most-recent-first, scoped to a school.
- Unique constraints double as data-integrity guards, not just indexes:
  `(school_id, admission_number)`, `(student_id, date)`,
  `(student_id, subject_id, term_id)`, `(student_id, term_id)`.

## Multi-tenancy enforcement

Two layers, deliberately redundant:

1. **Application layer (primary, v1)**: every query built by the backend
   includes `WHERE school_id = $current_school_id`, injected by middleware
   from the authenticated user's session — handlers never accept
   `school_id` as client input.
2. **Database layer (planned, defense-in-depth)**: Postgres Row-Level
   Security policies mirroring the same rule, added once the app-layer
   enforcement is stable and tested. Tracked in the roadmap, not part of
   v1.

## Migrations

Plain versioned SQL files in `backend/db/migrations/`, applied with
[`golang-migrate`](https://github.com/golang-migrate/migrate). No ORM-driven
auto-migration — schema changes are explicit, reviewable, and reversible
(`.up.sql` / `.down.sql` pairs).
