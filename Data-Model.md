> **Türkçe:** [Veri-Modeli](Veri-Modeli)

# Content and Data Model

There is no database and no persisted state. Content is defined in three kinds of places; all of it is read-only and nothing is written at runtime.

| Content | Where | Read by |
|---|---|---|
| Projects | `data/projects.ts::projects` (`Project[]`) | `FeaturedProjects`, `app/projects/page.tsx`, `app/projects/[id]/page.tsx`, `Navbar` |
| Skills | `components/Skills.tsx::skillCategories` | `Skills` only |
| Education / work experience | `components/Experience.tsx::educationData`, `workData` (`ExperienceItem[]`) | `Experience` only |
| Hero, About, Contact texts and social links | inline JSX: `components/Hero.tsx`, `app/about/page.tsx`, `app/contact/page.tsx` | that component |
| Profile image | under `public/`, used by `Hero.tsx` via `next/image` | `Hero` |

```mermaid
erDiagram
    PROJECT {
        number id "URL key, must be unique"
        string title
        string description "card and detail summary"
        string_array tech "filter and icon source"
        string link "declared but unused"
        string longDescription "optional"
        string githubUrl "optional"
        string demoUrl "optional"
        string_array features "optional"
        string_array learnings "optional"
    }
    SKILL_CATEGORY {
        string title
        string_array skills
        string borderColor "Tailwind class"
        string textColor "Tailwind class"
    }
    EXPERIENCE_ITEM {
        number id
        string title
        string organization
        string date
        string description "optional, not rendered"
    }
```

## Rules
- `id` drives both the URL (`/projects/<id>`) and the breadcrumb mapping; it must be unique and numeric.
- Array order matters: the first three projects are featured on the home page.
- `tech` values are free text; the filter list is derived from them automatically. For a value to get an icon on the card it must appear with the same spelling in `components/ProjectCard.tsx::techIcons`, otherwise `FaCode` is shown.
- The `Project.link` and `ExperienceItem.description` fields are not rendered anywhere in the code.

Details: [Content Flow](Content-Flow).
