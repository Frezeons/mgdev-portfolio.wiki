> **Türkçe:** [Animasyon-Kurallari](Animasyon-Kurallari)

# Deep Dive: Animation Conventions

Animation uses three tools: Framer Motion (`motion`, `AnimatePresence`), Tailwind transition classes (`transition-*`, `hover:`) and the single custom keyframe in `@theme` (`terminal-blink`).

```mermaid
flowchart TD
    R["Route change"] --> T["app/template.tsx: blur fade"]
    T --> M["In-page entrance: initial/animate"]
    T --> S["Scroll reveal: whileInView, once"]
    T --> LA["Filter grid: layout + AnimatePresence popLayout"]
    T --> H["Hover: Tailwind transition classes"]
```

## Patterns
| Pattern | Where | Values (from code) |
|---|---|---|
| Page transition | `app/template.tsx` | `opacity 0→1`, `y 15→0`, `blur(10px)→blur(0px)`, `easeOut`, `0.4s` |
| Hero entrance | `components/Hero.tsx` | text `x -30→0` `0.6s` delay `0.2`; image `scale 0.8→1` + blur, delay `0.4` |
| Scroll reveal | `Skills.tsx`, `Experience.tsx` | `y 30→0`, `whileInView`, `viewport { once: true, margin: "-50px" }`, `0.5s`; Skills delays by `index * 0.15` (stagger) |
| Header entrance | `app/projects/page.tsx` | `y -20→0`, `0.5s`, filter area `delay 0.1` |
| Filter grid | `app/projects/page.tsx` | container `layout`; items `layout`, `scale 0.9→1`, with `exit`, `AnimatePresence mode="popLayout"`, `0.3s` |
| Filter panel open/close | `app/projects/page.tsx` | not Framer: `max-h-0`/`max-h-[500px]` + `transition-all duration-500` |
| Card hover | `ProjectCard.tsx` | `hover:-translate-y-1`, `duration-300` |
| Terminal cursor | `Navbar.tsx` | `animate-terminal-blink` (1 s, infinite) |

## Rules
- Every component using Framer Motion must be `'use client'`. Server components (`FeaturedProjects`, `ProjectCard`, the detail page) use Tailwind transitions only.
- `template.tsx` remounts on every navigation (this is how it differs from a layout), so the entrance plays on every page. The Navbar lives in the layout and is not animated.
- Scale: durations 0.3–0.6 s, easing `easeOut`. Keeping new animations in this range keeps them consistent.
- `components/PageTransition.tsx` is an empty file; the transition lives in `template.tsx`.
- The code has no special handling for `prefers-reduced-motion`.
