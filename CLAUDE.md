# Mise

Spin up a recipe from random ingredients and whatever's in your kitchen, snap your fridge and get dinner out of it, or open the app to a recipe of the day picked for your tastes. Mise is a cooking game that ends in a meal you want to eat.

## Stack
- Node (pnpm), React, React Native, Expo, Fastify, Prisma, Zod, Vitest, Turborepo, TypeScript

## Commands
- `pnpm dev`: `turbo run dev`
- `pnpm build`: `turbo run build`
- `pnpm test`: `turbo run test`
- `pnpm lint`: `eslint .`
- `pnpm typecheck`: `turbo run typecheck`
- `pnpm format`: `prettier --write .`
- `pnpm db:migrate`: `pnpm --filter @mise/api db:migrate`
- `pnpm db:up`: `docker compose up -d db`
- `pnpm dev:api`: `turbo run dev --filter=@mise/api`
- `pnpm dev:mobile`: `pnpm --filter @mise/mobile start`
- Prisma: `prisma migrate dev` locally, `prisma migrate deploy` in prod

## Layout
- `apps/`: `api`, `mobile`
- `docs/`
- `packages/`: `ai`, `engine`, `schema`, `tsconfig`
- Root config: `docker-compose.yml`, `package.json`, `pnpm-workspace.yaml`, `turbo.json`

## Decisions
- _(add as they're made)_
<!-- claude-state:start -->
## Current State
_Snapshot 2026-12-12, generated from the repo. Update this section at the end of every session._

- Branch: `feat/mise-build` · remote: `https://github.com/wpf002/mise.git`
- Uncommitted changes at snapshot: 0 file(s)
- Recent commits:
  - 2026-11-06 feat: replace chaos dial with Easy / Medium / Hard level
  - 2026-11-06 feat: drop timer and judging, full-detail recipes, Cook Mode
  - 2026-11-06 fix: keep judge finish on Kitchen, a/an in gear note, distinct Air Fried glyph
  - 2026-11-06 Build Mise: engine, AI adapter, API, and mobile app
- Working on now: _(next session fills this in)_
- Broken / blocked: _(next session fills this in)_
- Next steps: _(next session fills this in)_

## Session Protocol
- On start: read this file, then run `git log -10 --oneline` and `git status`. Don't re-explore the whole codebase unless the task needs it.
- On end (or when Will says "wrap up" / "handoff"): rewrite **Current State** with what changed, what's broken, decisions made, and the next 1–3 steps. Keep it short. Commit it with the work.
- Record lasting decisions (stack choices, naming, constraints) under **Decisions** so they aren't re-litigated.
<!-- claude-state:end -->
