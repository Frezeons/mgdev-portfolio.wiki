> **Türkçe:** [Test-ve-Dogrulama](Test-ve-Dogrulama)

# Testing

The project has no automated tests (unit or e2e) and no test script. Verification consists of:

1. `npm run lint` — ESLint with the `eslint-config-next` core-web-vitals and TypeScript rule sets (`eslint.config.mjs`).
2. `npm run build` — catches TypeScript type errors and route compilation problems.
3. Golden path in the browser (`npm run dev`, `http://localhost:3000`):
   - `/` → Hero and 3 featured cards appear; "view all projects" goes to `/projects`.
   - `/projects` → open the filter, pick a technology, the grid narrows; "All" brings everything back.
   - Click a card → `/projects/<id>`, the breadcrumb shows the project title; a non-existent id shows the inline 404 text.
   - `/about` → skill and experience cards reveal on scroll.
   - `/contact` → cards go to the right external links.

**"Done" means:** lint and build are clean and the path above works in the browser with no console errors.
