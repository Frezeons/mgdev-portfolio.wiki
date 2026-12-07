> **Türkçe:** [Icerik-Akisi](Icerik-Akisi)

# Deep Dive: How Content Is Defined and Flows into Pages

```mermaid
flowchart TD
    subgraph Source
      D[("data/projects.ts")]
      SK["Skills.tsx::skillCategories"]
      EX["Experience.tsx::educationData, workData"]
      J["JSX texts: Hero, about, contact"]
    end
    D --> FP["FeaturedProjects - first 3"]
    D --> PL["/projects - filter"]
    D --> PD["/projects/[id] - detail"]
    D --> NB["Navbar - breadcrumb title"]
    FP --> PC["ProjectCard + techIcons"]
    PL --> PC
    SK --> AB["/about"]
    EX --> AB
    J --> HP["/ and /contact"]
```

## Adding a project
1. Add an object to the `projects` array in `data/projects.ts`; the `Project` interface type-checks the required fields (`id`, `title`, `description`, `tech`, `link`).
2. Give it a unique numeric `id`. To feature it on the home page, put it within the first three positions.
3. If a `tech` value has no icon, add a `react-icons` icon to `components/ProjectCard.tsx::techIcons` (exact, case-sensitive key match).
4. Nothing else needs registering: the filter, detail route and breadcrumb work automatically.

## Adding a skill or experience
- Skill: the `skills` array of the relevant category in `components/Skills.tsx::skillCategories`. New category colours must be written as full Tailwind class names (`border-t-macchiato-peach`) because Tailwind scans source text for classes; dynamically concatenated class names are not generated.
- Experience: `educationData` / `workData` in `components/Experience.tsx`. An empty array makes the component show a fallback text.

## Static generation
`app/projects/[id]/page.tsx` does not export `generateStaticParams`; whether the route is prerendered at build or rendered on request is not stated explicitly in the code (left to the Next.js default).
