> **Türkçe:** [Katki-Rehberi](Katki-Rehberi)

# Contributing

## Conventions
- Package manager is npm. Prefer what is installed (`framer-motion`, `react-icons`, Tailwind) over new dependencies.
- Code and identifiers are in English; site copy is in English. Code comments are in Turkish.
- Use only `@theme` tokens for colour (`text-macchiato-*`); do not write raw hex. See [Theming-and-Tokens](Theming-and-Tokens).
- When adding animation, stay within the duration/easing range in [Animation-Conventions](Animation-Conventions); a component that needs Framer Motion must be `'use client'`.
- Use the `@/` alias for imports.

## Branches and commits
- No direct commits to `main`; one branch per piece of work.
- Conventional Commits: `type(scope): short description` (`feat`, `fix`, `refactor`, `docs`, `chore`...). Subject in English, imperative mood; non-trivial commits need an explanatory body (what and why).

## Known traps
- A colour name not in `@theme` (e.g. `macchiato-surface2`) silently produces no style.
- Tailwind class names must appear in full in the source; classes built by string concatenation do not reach the CSS.
- If a `tech` spelling does not exactly match a `techIcons` key, the card shows the generic `FaCode` icon.
- Project order decides what is featured (`slice(0, 3)`).
- In `app/projects/[id]/page.tsx`, `params` is a Promise; it cannot be used without `await`.

## Good first places to look
1. `data/projects.ts` — to see the content model and what every page consumes.
2. `components/Navbar.tsx` — breadcrumb generation with `usePathname`; small and self-contained.
3. `app/projects/page.tsx` — client state and Framer Motion layout animation together.
4. `app/globals.css` — the whole theme in one file.
5. Small clean-up opportunities: empty `components/PageTransition.tsx`, unused `Project.link` field and `mocha` tokens, undefined `surface2` class.
