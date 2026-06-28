# GameTime

A self-contained, interactive demo of a jurisdiction-agnostic, certification-ready gaming
platform — built to showcase to potential buyers. It's a single static `index.html`: no build
step, no backend, no environment variables. It deploys to Vercel with zero configuration.

## What's inside

Three playable games on one shell (endless runner, blackjack, roulette), a demo→paid entitlement
engine with a paywall, a live double-entry **ledger tape**, two-phase reserve/settle on every bet,
provably-fair rounds (commit/reveal with one-click verify), a config-driven **jurisdiction switch**,
a back-office with a certified round log, white-label branding, and a **Buyer view** that annotates
every surface with the value it demonstrates.

## Deploy to Vercel

This repo is static — Vercel serves `index.html` at the root with no framework or build step.

**Connect the git repo (recommended for a persistent preview URL):**

1. Push this repo to GitHub/GitLab/Bitbucket (see below).
2. In Vercel → **Add New… → Project → Import** your `GameTime` repo.
3. Framework preset: **Other**. Build command: *none*. Output directory: *leave default*.
4. **Deploy.** Every push to the default branch then redeploys automatically.

**Or deploy straight from the CLI (no git host needed):**

```bash
npx vercel deploy          # preview URL
npx vercel deploy --prod   # production URL
```

## Get it onto GitHub

This folder ships with git history already initialized (one commit). Two ways to start:

**A — clone the bundle (preserves the included history):**

```bash
git clone GameTime.bundle GameTime
cd GameTime
```

**B — initialize fresh from the files:**

```bash
cd GameTime
git init -b main && git add -A && git commit -m "Initial commit: GameTime platform demo"
```

Then create the remote and push. With the GitHub CLI:

```bash
gh repo create GameTime --public --source=. --remote=origin --push
```

Or manually:

```bash
git remote add origin https://github.com/<you>/GameTime.git
git branch -M main
git push -u origin main
```

## Local preview

```bash
npx serve .        # or:  python3 -m http.server 8080
```

Then open the printed URL.

## Notes

The demo runs the platform's ledger and entitlement logic client-side for portability. The
production services (the NestJS wallet/ledger service, the OpenAPI contracts, the Postgres schema)
live alongside this in the wider platform deliverables.
