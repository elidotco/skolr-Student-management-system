# API Contract

Base URL: `/api/v1`
Format: JSON only. `Content-Type: application/json` required on all
request bodies.

## Conventions

- **Auth**: `Authorization: Bearer <access_token>` on all endpoints except
  `/auth/login` and `/auth/refresh`.
- **Pagination**: list endpoints accept `?page=1&limit=20`, respond with
  `{ "data": [...], "page": 1, "limit": 20, "total": 143 }`.
- **Errors**: consistent shape across all endpoints:
  ```json
  { "error": { "code": "VALIDATION_ERROR", "message": "email is required", "details": {} } }
  ```
  Standard codes: `VALIDATION_ERROR` (400), `UNAUTHORIZED` (401),
  `FORBIDDEN` (403), `NOT_FOUND` (404), `CONFLICT` (409),
  `INTERNAL_ERROR` (500).
- **IDs**: all resource IDs are UUIDs.
- **Timestamps**: ISO 8601, UTC.

## Endpoints (v1 scope)

### Auth
| Method | Path | Description |
|---|---|---|
| POST | `/auth/login` | Email + password → access + refresh token |
| POST | `/auth/refresh` | Refresh token → new access token |
| POST | `/auth/logout` | Revoke refresh token |

### Students
| Method | Path | Roles |
|---|---|---|
| GET | `/students` | admin, registrar, teacher (own class) |
| GET | `/students/:id` | admin, registrar, teacher (own class), parent (own child) |
| POST | `/students` | admin, registrar |
| PATCH | `/students/:id` | admin, registrar |
| DELETE | `/students/:id` | admin |

### Classes
| Method | Path | Roles |
|---|---|---|
| GET | `/classes` | admin, registrar, teacher |
| POST | `/classes` | admin |
| PATCH | `/classes/:id` | admin |

### Attendance
| Method | Path | Roles |
|---|---|---|
| GET | `/attendance?classId=&date=` | admin, teacher (own class) |
| POST | `/attendance` | admin, teacher (own class) — bulk create for a class/date |
| PATCH | `/attendance/:id` | admin, teacher (own class) |

### Grades
| Method | Path | Roles |
|---|---|---|
| GET | `/grades?studentId=&termId=` | admin, teacher (own class), parent (own child) |
| POST | `/grades` | admin, teacher (own subject/class) |

### Report cards
| Method | Path | Roles |
|---|---|---|
| POST | `/report-cards/generate` | admin — body: `{ classId, termId }`, generates for all students in class |
| GET | `/report-cards/:id` | admin, teacher (own class), parent (own child) |
| GET | `/report-cards/:id/pdf` | admin, teacher (own class), parent (own child) — streams the PDF |

### Audit log
| Method | Path | Roles |
|---|---|---|
| GET | `/audit-logs?entityType=&from=&to=` | admin |

## Status

This is the **v1 contract as designed**, not yet implemented. It will be
updated as endpoints are actually built and any deviations are discovered
(this is a living document, matching the convention used in the DCIT 208
Droff Logistics API contract work).
