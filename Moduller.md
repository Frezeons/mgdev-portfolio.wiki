> **English:** [Modules](Modules)

# Modüller

| Modül | Tür | Amaç | Bağımlılıklar | Kullanan |
|---|---|---|---|---|
| `app/layout.tsx` | sunucu | Kök HTML, font, `globals.css`, kapsayıcı, `Navbar` | `Navbar`, `next/font/google` | Next.js |
| `app/template.tsx` | istemci | Rota geçiş animasyonu | `framer-motion` | Next.js |
| `app/page.tsx` | sunucu | `/` | `Hero`, `FeaturedProjects` | — |
| `app/about/page.tsx` | sunucu | `/about`: tanıtım metni | `Skills`, `Experience` | — |
| `app/projects/page.tsx` | istemci | `/projects`: filtrelenebilir ızgara | `data/projects`, `ProjectCard`, `framer-motion` | — |
| `app/projects/[id]/page.tsx` | sunucu, async | `/projects/:id` detay | `data/projects`, `next/link` | `ProjectCard` linkleri |
| `app/contact/page.tsx` | sunucu | `/contact`: e-posta ve sosyal kartları (`mailto:` ve dış linkler; form yok) | `react-icons` | — |
| `components/Navbar.tsx` | istemci | Breadcrumb + menü | `usePathname`, `data/projects` | `layout` |
| `components/Hero.tsx` | istemci | Ad, unvan, tanıtım, sosyal linkler, profil görseli | `next/image`, `framer-motion` | `app/page` |
| `components/FeaturedProjects.tsx` | sunucu | İlk 3 proje | `data/projects`, `ProjectCard` | `app/page` |
| `components/ProjectCard.tsx` | sunucu | Tek proje kartı + tech ikonları (`techIcons`) | `Project` tipi, `react-icons` | `FeaturedProjects`, `/projects` |
| `components/Skills.tsx` | istemci | Yetenek kategorileri | `framer-motion` | `/about` |
| `components/Experience.tsx` | istemci | Eğitim / iş deneyimi | `framer-motion` | `/about` |
| `components/PageTransition.tsx` | — | Boş dosya, hiçbir yerde import edilmiyor | — | — |
| `data/projects.ts` | veri | `Project` arayüzü + `projects` | — | 4 tüketici, bkz. [Veri-Modeli](Veri-Modeli) |

## Herkese açık giriş noktaları
- Rotalar: `/`, `/about`, `/projects`, `/projects/[id]`, `/contact`.
- Dışa aktarılan tip: `data/projects.ts::Project` (kullanan: `ProjectCard`).
- Metadata: `app/layout.tsx::metadata` (başlık ve açıklama), favicon `app/icon.svg`.
