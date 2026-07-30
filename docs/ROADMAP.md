# Roadmap

Phased so each stage produces something runnable/demoable — useful both
for momentum and for content/documentation as you go.

## Phase 0 — Foundations (current)
- [x] Repo structure (frontend/backend split)
- [x] Database schema + migration
- [x] Architecture, database, RBAC, API contract docs
- [ ] ADRs for major decisions (Go/sqlc, multi-tenancy model, custom JWT)
- [ ] Go module init, Fiber skeleton, health-check endpoint
- [ ] Next.js scaffold
- [ ] Local dev environment docs (env vars, running Postgres, running both services)

## Phase 1 — Auth & RBAC
- [ ] User/membership models + sqlc queries
- [ ] Password hashing, login endpoint
- [ ] JWT issuance (access + refresh), refresh rotation, logout/revoke
- [ ] Auth middleware (verify token, attach user+role to context)
- [ ] RBAC middleware (role check) + ownership-check pattern established
- [ ] Frontend: login page, auth state, protected routes

## Phase 2 — Students & Classes
- [ ] CRUD for schools (admin-only, minimal — mostly seed data at this stage)
- [ ] CRUD for classes, subjects, academic years, terms
- [ ] CRUD for students
- [ ] Frontend: student list/detail/create/edit, class management

## Phase 3 — Attendance
- [ ] Bulk attendance-marking endpoint (whole class, one day)
- [ ] Attendance history/query endpoints
- [ ] Frontend: daily attendance-taking UI (teacher view), attendance history view

## Phase 4 — Grades & Report Cards
- [ ] Grade entry endpoints
- [ ] Report card generation (PDF), draft/final workflow
- [ ] Frontend: grade entry UI, report card view/download

## Phase 5 — Audit Log & Admin Dashboard
- [ ] Audit logging wired into all mutating endpoints
- [ ] Audit log query endpoint + admin UI
- [ ] Admin dashboard: attendance summary, at-a-glance stats

## Phase 6 — Hardening for "sellable to a real school"
- [ ] Automated tests (unit + integration) across backend
- [ ] Input validation audit across all endpoints
- [ ] Rate limiting, structured logging, error monitoring
- [ ] Deployment: staging + production environments
- [ ] Backup/restore procedure for the database
- [ ] Onboarding flow for a second school (proves multi-tenancy actually works)

## Explicitly out of scope for v1
- Payments/billing (fees module) — future phase if pursued commercially
- SMS/email notifications to parents — future phase (Africa's Talking, per your prior work)
- Mobile app — API is designed to support one later, not built now
