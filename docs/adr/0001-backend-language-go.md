# ADR 0001: Backend Language — Go

**Status:** Superseded by [ADR 0004](0004-backend-node-typescript.md)
**Date:** 2026-07-29
**Superseded:** 2026-07-30

> Kept for record. See ADR 0004 for the reasoning behind the switch to
> Node.js + TypeScript.

## Context

The backend needs to serve a REST API for a multi-tenant school
management system (students, attendance, grades, report generation,
audit logging). Beyond the technical requirements, this project is also
an explicit opportunity to learn a new backend language.

Candidates considered: Node.js/TypeScript (existing skillset), Go, Python
(FastAPI), Java (Spring Boot), C# (.NET).

## Decision

Use **Go** with the **Fiber** web framework.

## Rationale

- Statically typed, which transfers reasonably well from TypeScript
  experience while forcing a deeper understanding of memory, concurrency,
  and explicit error handling than JS/TS requires.
- Widely used in enterprise/cloud-native backend contexts, making it
  relevant both for skill-building and for content aimed at a developer
  audience.
- Fiber's Express-like API keeps the learning curve manageable while
  still being idiomatic Go underneath.
- Compiles to a single binary — simple to deploy on Fly.io/Railway
  without a complex build pipeline.
- Goroutines make batch operations (e.g. generating report cards for an
  entire class) straightforward to implement efficiently.

## Alternatives rejected

- **Node/TypeScript**: fastest to build, but defeats the explicit
  learning goal of this project.
- **Python/FastAPI**: excellent for rapid API development and easiest
  transition, but less differentiated as a new skill given more
  overlap with tooling already familiar from adjacent data/scripting work.
- **Java/Spring Boot**: most "enterprise"-recognized, but significantly
  more ceremony/boilerplate; risks stalling momentum before a working
  system exists.
- **C#/.NET**: strong enterprise fit, but less relevant to the target
  market (Ghanaian tech ecosystem skews Node/Python/Go over .NET).

## Consequences

- Slower initial development than staying in Node/TypeScript.
- Frontend and backend are fully decoupled (separate languages), which
  reinforces a clean API boundary — no temptation to share code/types
  directly between them.
- Need for a documented API contract (see `docs/API_CONTRACT.md`)
  becomes more important since frontend and backend can't share
  TypeScript types.
