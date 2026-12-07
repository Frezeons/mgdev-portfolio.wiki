> **Türkçe:** [Moduller](Moduller)

# Modules

| Module | Kind | Purpose | Depends on | Used by |
|---|---|---|---|---|
| `app/layout.tsx` | server | Root HTML, font, `globals.css`, container, `Navbar` | `Navbar`, `next/font/google` | Next.js |
| `app/template.tsx` | client | Route transition animation | `framer-motion` | Next.js |
| `app/page.tsx` | server | `/` | `Hero`, `FeaturedProjects` | — |
| `app/about/page.tsx` | server | `/about`: intro text | `Skills`, `Experience` | — |
| `app/projects/page.tsx` | client | `/projects`: filterable grid | `data/projects`, `ProjectCard`, `framer-motion` | — |
| `app/projects/[id]/page.tsx` | server, async | `/projects/:id` detail | `data/projects`, `next/link` | `ProjectCard` links |
| `app/contact/page.tsx` | server | `/contact`: e-mail and social cards (`mailto:` and external links; no form) | `react-icons` | — |
| `components/Navbar.tsx` | client | Breadcrumb + menu | `usePathname`, `data/projects` | `layout` |
| `components/Hero.tsx` | client | Name, title, intro, social links, profile image | `next/image`, `framer-motion` | `app/page` |
| `components/FeaturedProjects.tsx` | server | First 3 projects | `data/projects`, `ProjectCard` | `app/page` |
| `components/ProjectCard.tsx` | server | Single project card + tech icons (`techIcons`) | `Project` type, `react-icons` | `FeaturedProjects`, `/projects` |
| `components/Skills.tsx` | client | Skill categories | `framer-motion` | `/about` |
| `components/Experience.tsx` | client | Education / work experience | `framer-motion` | `/about` |
| `components/PageTransition.tsx` | — | Empty file, imported nowhere | — | — |
| `data/projects.ts` | data | `Project` interface + `projects` | — | 4 consumers, see [Data-Model](Data-Model) |

## Public entry points
- Routes: `/`, `/about`, `/projects`, `/projects/[id]`, `/contact`.
- Exported type: `data/projects.ts::Project` (used by `ProjectCard`).
- Metadata: `app/layout.tsx::metadata` (title and description), favicon `app/icon.svg`.
