> **Türkçe:** [Home](Home)

# mgdev-portfolio

A personal developer portfolio site. It has four pages (home, about, projects, contact) plus a project detail page. There is no database, API or server-side data source: all content is defined statically in TypeScript files and inside components.

## Status
A working Next.js App Router application with static content. It reads no environment variables and connects to no external service. There are no automated tests; verification is `npm run lint` plus clicking through the site in a browser.

## Stack
| Layer | Technology (`package.json`) |
|---|---|
| Framework | Next.js `^16.2.0`, React `19.2.3` |
| Language | TypeScript `^5` |
| Styling | Tailwind CSS `^4` (`@tailwindcss/postcss`), Catppuccin colours (`app/globals.css`) |
| Animation | Framer Motion `^12.38.0` |
| Icons | `react-icons` `^5.6.0` |
| Font | JetBrains Mono (`next/font/google`, `app/layout.tsx`) |

## Start here
1. [Getting Started](Getting-Started) — run it.
2. [Architecture](Architecture) — where files live and why.
3. [Data Flow](Data-Flow) — how content reaches pages.
4. [Content and Data Model](Data-Model) — `data/projects.ts` and other content locations.
5. [Modules](Modules) — component-by-component guide.
6. Deep dives: [Theming and Tokens](Theming-and-Tokens), [Animation Conventions](Animation-Conventions).
7. [Testing](Testing), [Contributing](Contributing).
