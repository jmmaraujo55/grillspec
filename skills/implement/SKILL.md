---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets. If given an issue key/number/path, fetch it via the tracker adapter ([../setup/TRACKER.md](../setup/TRACKER.md)).

## Before starting

1. Update from the default branch: `git fetch origin`, then pull or rebase the current branch onto `origin/<default-branch>`. Diagnosing against a stale base wastes the session.
2. If on the default branch, create a branch for the work (`feat/<ticket-key>-<slug>` or `fix/...`, or the repo's own naming convention if it documents one).
3. Discover the project's real commands — typecheck, single test file, full suite, lint — from `package.json` / `Makefile` / CI config. Don't guess.

## Loop

Use `/tdd` where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

## Database migrations

- Generate migrations **only** with the project's own migration tool (Prisma, Drizzle, Alembic, Rails, Flyway, …). Never hand-write a migration that tool would generate.
- **Run** migrations only against a disposable target: a local database (e.g. in Docker) or an isolated development branch/instance. Before running, show the user the target host/database from the connection string. If the target is unclear, don't run — ask.
- Never run against production, staging, a provider's default/main branch, or any shared database. There, propose the SQL inline and let the user run it.

## Finish

1. Once done, use `/review` to review the work against the spec.
2. Commit to the current branch (never rewrite history you didn't create).
3. **Stop there.** No `git push`, PR, merge, or deploy unless the user explicitly authorizes it in their current message — a prior authorization doesn't carry over. When you are asked to merge, follow the repo's documented merge convention (`CONTRIBUTING.md`, `AGENTS.md` / `CLAUDE.md`, branch protection); if none is documented, ask which strategy to use.
