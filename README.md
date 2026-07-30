# School Management System

A production-grade platform for student records, attendance tracking, and
academic report generation — built as a portfolio project and designed to be
sellable to a real school.

## Status

🚧 In active development. See [`docs/ROADMAP.md`](docs/ROADMAP.md) for phase tracking.

## Stack

| Layer      | Technology                                  |
| ---------- | ------------------------------------------- |
| Frontend   | Next.js 15 (App Router) + TypeScript        |
| Backend    | Node.js + Express + TypeScript              |
| Database   | PostgreSQL (Supabase-hosted)                |
| DB access  | Prisma ORM                                  |
| Auth       | Custom JWT (access + refresh tokens)        |
| Reports    | Server-generated PDF report cards           |
| Deployment | Vercel (frontend), Railway/Render (backend) |

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the full rationale
behind each choice, and [`docs/adr/`](docs/adr/) for how we got here
(the stack pivoted twice — Go → MERN → this — each pivot documented).

## Repository layout

```
school-mgmt/
├── frontend/          # Next.js app
│   └── src/
│       ├── app/         # routes (App Router)
│       ├── components/  # UI components
│       ├── lib/         # API client, utilities
│       ├── hooks/       # React hooks
│       └── types/       # shared TS types
├── backend/           # Node.js/Express API service
│   ├── prisma/
│   │   └── schema.prisma   # DB schema + migrations source of truth
│   └── src/
│       ├── config/       # env, app config
│       ├── models/       # Prisma client wrapper / DB access helpers
│       ├── controllers/  # request handlers
│       ├── routes/       # Express route definitions
│       ├── middleware/   # auth, RBAC, error handling
│       ├── services/     # business logic
│       ├── validators/   # request validation schemas
│       ├── utils/        # shared helpers
│       └── types/        # shared TS types
└── docs/              # architecture, database, RBAC, roadmap, ADRs
```

## Documentation index

- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) — system design, why each
  technology was chosen, request flow
- [`docs/DATABASE.md`](docs/DATABASE.md) — schema, ERD description, indexing
  and multi-tenancy notes
- [`docs/RBAC.md`](docs/RBAC.md) — roles, permissions matrix, enforcement
  points
- [`docs/API_CONTRACT.md`](docs/API_CONTRACT.md) — REST endpoints, request/
  response shapes, error format
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — phased build plan
- [`docs/adr/`](docs/adr/) — architecture decision records

## Getting started

Setup instructions will be added once the backend and frontend scaffolds are
in place (Phase 1 of the roadmap). Placeholder for now:

```bash
# Backend
cd backend
npm install
npx prisma migrate dev
npm run dev

# Frontend
cd frontend
npm install
npm run dev
```

## License

Proprietary — portfolio project, not yet licensed for reuse.
