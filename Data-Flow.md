> **Türkçe:** [Veri-Akisi](Veri-Akisi)

# Data Flow

All data comes from static modules imported at build time; there are no network requests. The four flows below cover the whole site.

## 1. Featured projects on the home page
```mermaid
flowchart LR
    D[("data/projects.ts::projects")] --> F["FeaturedProjects: projects.slice(0, 3)"]
    F --> C["ProjectCard x3"]
    C --> L["Link /projects/id"]
```
1. `app/page.tsx` renders `Hero` and `FeaturedProjects`.
2. `components/FeaturedProjects.tsx` takes the **first three** entries — array order decides what is featured.
3. Each entry goes to `components/ProjectCard.tsx`; the card is a `Link` to `/projects/${project.id}`.

## 2. Project list and technology filter (client)
```mermaid
sequenceDiagram
    participant U as User
    participant P as app/projects/page.tsx
    participant D as data/projects.ts
    D->>P: projects array
    P->>P: allTechs = All + unique tech
    U->>P: Filter button (isFilterOpen)
    U->>P: Pick technology (setSelectedTech)
    P->>P: filteredProjects = tech.includes(selected)
    P->>U: Redraw grid with AnimatePresence
```
1. `allTechs` is derived from `projects.flatMap(p => p.tech)` through a `Set`, with `"All"` prepended. No separate tag list is kept.
2. If `selectedTech` is `"All"` every project is shown, otherwise those where `project.tech.includes(selectedTech)`.
3. The menu closes after a pick; an empty result shows "No projects found for this technology."
4. Filter state lives only in component state; it is not written to the URL and resets on reload.

## 3. Project detail page
```mermaid
flowchart LR
    U["URL /projects/:id"] --> P["await params"]
    P --> N["Number(id)"]
    N --> F["projects.find"]
    F -->|found| R["Title, tech, links, details"]
    F -->|missing| E["404 - Project not found text"]
```
1. `app/projects/[id]/page.tsx::ProjectDetailPage` awaits `params` (a Promise).
2. The `id` is converted to a number and looked up with `projects.find`. If missing, an inline "404" message is rendered (Next.js `notFound()` is not used; the resulting HTTP status is not determined from the code).
3. Buttons render when `githubUrl` / `demoUrl` exist; cards render when `features` / `learnings` are non-empty; a fallback text replaces a missing `longDescription`.

## 4. Breadcrumb (Navbar)
```mermaid
flowchart LR
    U["usePathname()"] --> S["split on slash, drop empties"]
    S --> M["href for each segment"]
    M --> Q{"previous segment is projects"}
    Q -->|yes| T["show title via projects.find"]
    Q -->|no| R["show segment as is"]
```
`components/Navbar.tsx` renders the path like a terminal prompt (`~/projects/<title>`); it maps the numeric segment under `/projects/` to the project title from `data/projects.ts`. The last segment is not a link and is followed by a blinking cursor (`animate-terminal-blink`).
