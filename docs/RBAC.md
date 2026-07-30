# RBAC — Roles & Permissions

## Roles

| Role | Description |
|---|---|
| `super_admin` | Platform-level. Manages schools themselves (onboarding a new school). Not tied to one school. |
| `school_admin` | Full control within their school: staff, classes, students, terms, reports. |
| `teacher` | Manages attendance and grades for classes they're assigned to. |
| `registrar` | Manages student records (enrollment, transfers) but not grades/attendance. |
| `parent` | Read-only access to their own child(ren)'s attendance and report cards. |

A user's role is per-`membership` (per-school), not global — see
[`DATABASE.md`](DATABASE.md#users--memberships).

## Permission matrix

| Action | super_admin | school_admin | teacher | registrar | parent |
|---|:---:|:---:|:---:|:---:|:---:|
| Create/manage schools | ✅ | ❌ | ❌ | ❌ | ❌ |
| Manage staff accounts | ✅ | ✅ | ❌ | ❌ | ❌ |
| Create/edit classes, terms, subjects | ✅ | ✅ | ❌ | ❌ | ❌ |
| Create/edit students | ✅ | ✅ | ❌ | ✅ | ❌ |
| View all students (school-wide) | ✅ | ✅ | ❌ | ✅ | ❌ |
| Mark attendance | ✅ | ✅ | ✅ (own class only) | ❌ | ❌ |
| View attendance | ✅ | ✅ | ✅ (own class) | ✅ | ✅ (own child) |
| Enter grades | ✅ | ✅ | ✅ (own class/subject) | ❌ | ❌ |
| Generate report cards | ✅ | ✅ | ❌ | ❌ | ❌ |
| View report cards | ✅ | ✅ | ✅ (own class) | ✅ | ✅ (own child) |
| View audit logs | ✅ | ✅ | ❌ | ❌ | ❌ |

## Enforcement points

RBAC is checked in **two layers** on every request:

1. **Role check** (middleware) — does this role generally have permission
   for this action? (e.g. only `teacher`+ can hit attendance-write
   endpoints)
2. **Ownership check** (handler) — even if the role permits the action in
   general, does *this specific user* own the resource? (e.g. a teacher
   can mark attendance, but only for the class they're assigned to; a
   parent can view report cards, but only for their own listed children)

Both checks must pass. Role check alone is not sufficient — this is a
common RBAC bug (checking "can users with this role ever do this" but
forgetting "can *this* user do this to *this* resource").

## Implementation notes (Go backend)

- Role and school context are extracted from the verified JWT claims in
  auth middleware and attached to the request context.
- Ownership checks live in the handler, close to the query, since they
  often require a DB lookup (e.g. "is this teacher assigned to this
  class?").
- Denials return `403 Forbidden` with a generic message (no information
  leakage about why, or whether the resource exists).
