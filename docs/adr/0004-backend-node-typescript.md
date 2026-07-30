# ADR 0004: Backend Language — Node.js + TypeScript

**Status:** Accepted
**Date:** 2026-07-30
**Supersedes:** [ADR 0001](0001-backend-language-go.md)

## Context

ADR 0001 chose Go specifically as a learning goal. After starting the
scaffold, the decision was revisited in favor of a MERN-style stack.

## Decision

Use **Node.js + Express + TypeScript** for the backend.

## Rationale

- Reprioritized: rather than learning an entirely new language mid-project,
  the learning goal shifts to **TypeScript end-to-end** — shared
  discipline (strict types, shared validation patterns) across frontend
  and backend, without the added friction of a new language's tooling,
  deployment model, and ecosystem all at once.
- Faster to build a genuinely complete, polished, "production-ready"
  system in the available time — momentum matters for a portfolio piece
  that's also meant to become sellable.
- Keeps frontend and backend in the same language, which allows sharing
  types (e.g. a `Student` interface) between them if useful later,
  reducing the duplication risk called out as a consequence in ADR 0001.

## Consequences

- The explicit "learn a new backend language" goal from ADR 0001 is
  dropped for this project. If that goal still matters, it's better
  pursued as a separate, smaller project rather than bolted onto one
  that's also trying to be a complete, sellable product.
- Express is unopinionated — project structure (folders, layering,
  conventions) is defined explicitly in this repo rather than inherited
  from a framework, and needs to stay consistent as the codebase grows.
