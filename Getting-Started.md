> **Türkçe:** [Kurulum](Kurulum)

# Getting Started

## Prerequisites
- Node.js and npm (the package manager is npm; the repo ships a `package-lock.json`). No Node version is pinned in the repo (no `engines` field); Next.js 16's own minimum applies.

## Install and run
```bash
git clone <repo-url>
cd mgdev-portfolio
npm install
npm run dev        # next dev -p 3004
```
Open `http://localhost:3004`.

| Script | Command | Purpose |
|---|---|---|
| `dev` | `next dev -p 3004` | Development server |
| `build` | `next build` | Production build |
| `start` | `next start -p 3004` | Serve the built app |
| `lint` | `eslint` | `eslint.config.mjs` (Next core-web-vitals + TypeScript rules) |

## Port
Port `3004` is fixed with `-p` in `package.json`; the `PORT` environment variable does not override it.

## Environment variables
None. The code has no `process.env` reads and there is no `.env.example`. The site needs no keys.
