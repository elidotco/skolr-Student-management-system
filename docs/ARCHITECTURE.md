# Architecture

## 1. Overview

The system is split into two independently deployable services:

- **Frontend** — Next.js app. Renders UI, calls the backend API, handles
  client-side auth state (stores access token in memory, refresh token in
  an httpOnly cookie set by the backend).
- **Backend** — Go API service. Owns all business logic, database access,
  auth issuance/verification, RBAC enforcement, and PDF report generation.

The frontend has **no direct database access**. Every read/write goes
through the Go API. This is deliberate: it keeps a single source of truth
for business rules (e.g. "a teacher can only mark attendance for their own
class") and makes the backend independently testable and reusable — e.g. a
future mobile app or a school's existing system could integrate against the
same API.

```
┌─────────────┐        HTTPS/JSON        ┌─────────────┐        SQL        ┌────────────┐
│  Next.js     │ ───────────────────────▶ │  Go (Fiber)  │ ─────────────────▶ │ PostgreSQL │
│  Frontend    │ ◀─────────────────────── │  Backend API │ ◀───────────────── │ (Supabase) │
└─────────────┘                          └─────────────┘                    └────────────┘
```

## 2. Why these choices

**Go + Fiber over Node/Express**
Chosen deliberately as a learning goal for this project. Fiber gives an
Express-like ergonomics curve (familiar routing/middleware patterns) while
forcing explicit handling of concurrency, types, and errors — the parts of
backend engineering that JavaScript tends to paper over.

**sqlc over an ORM (GORM)**
sqlc generates type-safe Go functions from hand-written SQL. Chosen over
GORM specifically because the goal is to *learn* SQL and Postgres deeply,
not abstract it away. It also produces predictable, inspectable queries —
important for an audit-logged, report-generating system where "what SQL
actually ran" needs to be obvious.

**Multi-tenancy via `school_id` column (not separate DBs/schemas)**
Simplest model that still supports selling to multiple schools later:
every business table carries `school_id`, and every query is scoped to the
authenticated user's school(s) via middleware. Row-level isolation is
enforced in application code first; Postgres Row-Level Security (RLS) can
be layered on later as defense-in-depth without a schema change.

**Custom JWT auth (not a third-party auth provider)**
Slower to build than Supabase Auth or Clerk, but the explicit goal is to
learn the mechanics: password hashing (bcrypt/argon2), access token
issuance (short-lived JWT), refresh token rotation (stored hashed in
`refresh_tokens`, revocable), and middleware-based verification.

**Server-generated PDFs**
Report cards are generated on the backend (Go) rather than the client, so
that: (a) the exact same report can be regenerated later for audit
purposes, (b) formatting is consistent regardless of client device, and
(c) generation can be batched (e.g. all report cards for a class,
end-of-term) as a background job.

## 3. Request flow example — marking attendance

1. Teacher (frontend) submits attendance for their class → `POST
   /api/v1/attendance`.
2. Backend middleware: verify JWT → resolve `user_id` + `school_id` →
   check role is `teacher` or higher.
3. Handler verifies the teacher is assigned to `class_id` (ownership
   check, not just role check).
4. Insert into `attendance_records` (one row per student per day, unique
   constraint prevents duplicate entries).
5. Write an `audit_logs` row: actor, action `attendance.create`, entity
   references.
6. Return the created records.

## 4. Environments

| Env | Frontend | Backend | Database |
|---|---|---|---|
| Local dev | `localhost:3000` | `localhost:8080` | local Postgres or Supabase dev project |
| Staging | Vercel preview | Fly.io/Railway staging | Supabase staging project |
| Production | Vercel | Fly.io/Railway prod | Supabase prod project |

## 5. Non-functional requirements (what "enterprise-grade" means here)

- **RBAC** enforced at the middleware layer, not just hidden in the UI
- **Audit logging** on every create/update/delete of academically or
  administratively significant records
- **Migrations** are versioned SQL files, never manual DB edits
- **Input validation** at the API boundary (reject bad data before it
  touches the DB)
- **Structured logging** (JSON logs) and centralized error handling in the
  backend
- **Automated tests**: unit tests for business logic, integration tests
  for API endpoints, before a feature is considered done
- **Documentation kept current**: schema changes require a migration +
  update to `docs/DATABASE.md`; API changes require an update to
  `docs/API_CONTRACT.md`
