> **Türkçe:** [Mimari](Mimari)

# Architecture

The app has a single layer: Next.js App Router pages import shared React components and a static content file. There is no server round-trip for data, no API route and no state-management library.

```mermaid
flowchart TD
    L["app/layout.tsx - root layout"] --> N["components/Navbar.tsx"]
    L --> T["app/template.tsx - page transition"]
    T --> H["app/page.tsx - home"]
    T --> A["app/about/page.tsx"]
    T --> PR["app/projects/page.tsx"]
    T --> PD["app/projects/[id]/page.tsx"]
    T --> C["app/contact/page.tsx"]
    H --> HE["components/Hero.tsx"]
    H --> FP["components/FeaturedProjects.tsx"]
    FP --> PC["components/ProjectCard.tsx"]
    PR --> PC
    A --> SK["components/Skills.tsx"]
    A --> EX["components/Experience.tsx"]
    D[("data/projects.ts")] --> FP
    D --> PR
    D --> PD
    D --> N
    CSS["app/globals.css - colour tokens"] -.-> L
```

## Layers
| Layer | Location | Responsibility |
|---|---|---|
| Root layout | `app/layout.tsx` | Font, `globals.css`, body colours, centred container, `Navbar` on every page |
| Page transition | `app/template.tsx` | Fades content in from blur on every route change |
| Pages | `app/**/page.tsx` | Per-route content and component composition |
| Components | `components/` | Reusable UI pieces |
| Content | `data/projects.ts` (+ constants inside components) | Project list and the `Project` type |
| Theme | `app/globals.css` | Colour and animation tokens via Tailwind 4 `@theme` |

## Server and client components
Marked `'use client'`: `app/template.tsx`, `app/projects/page.tsx` (filter state), `components/Navbar.tsx` (`usePathname`), `components/Hero.tsx`, `components/Skills.tsx`, `components/Experience.tsx` (Framer Motion). The rest (`app/page.tsx`, `app/about/page.tsx`, `app/contact/page.tsx`, `app/projects/[id]/page.tsx`, `FeaturedProjects`, `ProjectCard`) are server components.

## Directory map
```
app/
  layout.tsx          root layout + Navbar
  template.tsx        route transition animation
  globals.css         Tailwind import + @theme tokens
  icon.svg            favicon (App Router file convention)
  page.tsx            /          Hero + FeaturedProjects
  about/page.tsx      /about     text + Skills + Experience
  projects/page.tsx   /projects  filterable project grid
  projects/[id]/page.tsx  /projects/:id  project detail
  contact/page.tsx    /contact   contact cards
components/           Navbar, Hero, FeaturedProjects, ProjectCard, Skills, Experience, PageTransition (empty)
data/projects.ts      Project interface + projects array
public/               static files (profile image, default Next SVGs)
```
`next.config.ts` returns an empty config. The `@/` alias maps to the project root in `tsconfig.json`.
