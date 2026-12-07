> **Türkçe:** [Kurulum](Kurulum)

# Getting Started

## Prerequisites
- Node.js and npm (the package manager is npm; the repo ships a `package-lock.json`). No Node version is pinned in the repo (no `engines` field); Next.js 16's own minimum applies.

## Install and run
```bash
git clone <repo-url>
cd mgdev-portfolio
npm install
npm run dev        # next dev
```
Open `http://localhost:3000`.

| Script | Command | Purpose |
|---|---|---|
| `dev` | `next dev` | Development server |
| `build` | `next build` | Production build |
| `start` | `next start` | Serve the built app |
| `lint` | `eslint` | `eslint.config.mjs` (Next core-web-vitals + TypeScript rules) |

## Port
The scripts set no port, so the Next.js default `3000` is used. For another port pass the Next.js CLI `-p` flag (e.g. `npm run dev -- -p 3001`).

## Environment variables
None. The code has no `process.env` reads and there is no `.env.example`. The site needs no keys.
