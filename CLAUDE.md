# APEX — Evergreen GP (racing-sim)

A playable top-down browser racing game: race 2–10 AI cars over 1–10 laps, with AI that adapts to your pace and a saved personal-best ghost. No backend and no runtime dependencies. npm package name: `apex-racing-simulator`.

Shared rules for all repos: `~/Code/CLAUDE.md`.

## Stack

Vite, TypeScript, HTML5 Canvas, plain CSS. Tests use Node's built-in test runner via `tsx`. Node 22.12+ or 24+. Hosted on Cloudflare Pages.

## Commands

```sh
npm ci                       # install (README says `npm install`; ci keeps the lockfile)
npm run dev -- --port 5173   # Vite dev server on 0.0.0.0
npm run build                # tsc --noEmit && vite build -> dist/
npm run preview              # serve dist/ on 0.0.0.0
npm test                     # tsx --test tests/*.test.ts
```

There is no CI workflow in this repo; run `npm test` and `npm run build` before pushing.

## Deploy

Cloudflare Pages project `racing-sim` is Git-connected (output `dist`).

- Production: every push to `main` deploys https://racing-sim.pages.dev. Never push or merge to `main` without Krrish's yes.
- Preview: off. Only `main` has ever deployed, and pushing a branch (PR #1) produced no preview build, so preview deployments look disabled in the Pages settings. Turning them on is a settings change for Krrish to approve; until then, PRs have no preview link and should say so.

## Key folders

- `src/`: one module per concern. `physics.ts` (car model), `track.ts` (spline), `ai.ts` + `ai-pace.ts` (driving and adaptive pace), `racing-line.ts` (AI line optimiser), `race.ts` (timing, standings), `records.ts` + `lap-trace.ts` (PBs and ghost), `renderer.ts`, `input.ts`, `hud.ts`/`hud.css`, `mobile.css`, `main.ts` (app shell and loop). The README's "Modules" section describes each in detail.
- `tests/`: `simulation.test.ts` and `input.test.ts`.
- `public/`: favicon only.
- Root `racing-sim-*.png`: old screenshots, gitignored.

## Status

_Updated 2026-12-21._

- `main` (`6a62fc1`, merge of mobile landscape controls and compact touch HUD) is the live production deploy. Working tree clean, nothing unpushed.
- `feat/mobile-landscape-stick` is merged into `main`; the branch can be deleted locally and on GitHub.
- The GitHub repo was archived and then unarchived in December 2026, so pushes work.
- Known limitation (README): in a slow pack jam a recovering car can briefly put its body corners over the asphalt edge.
- Next: nothing in flight. Ideas from the README's limits section are the obvious follow-ups.
