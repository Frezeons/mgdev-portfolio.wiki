> **English:** [Architecture](Architecture)

# Mimari

Uygulama tek katmanlıdır: Next.js App Router sayfaları, paylaşılan React bileşenlerini ve statik içerik dosyasını import eder. Sunucuya gidip gelen veri, API route'u veya durum yönetimi kütüphanesi yoktur.

```mermaid
flowchart TD
    L["app/layout.tsx - kök düzen"] --> N["components/Navbar.tsx"]
    L --> T["app/template.tsx - sayfa geçişi"]
    T --> H["app/page.tsx - ana sayfa"]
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
    CSS["app/globals.css - renk token'ları"] -.-> L
```

## Katmanlar
| Katman | Yer | Sorumluluk |
|---|---|---|
| Kök düzen | `app/layout.tsx` | Font, `globals.css`, gövde renkleri, ortalanmış kapsayıcı, her sayfada `Navbar` |
| Sayfa geçişi | `app/template.tsx` | Her rota değişiminde içeriği bulanıklıktan netleştirerek gösterir |
| Sayfalar | `app/**/page.tsx` | Rota başına içerik ve bileşen kompozisyonu |
| Bileşenler | `components/` | Yeniden kullanılan arayüz parçaları |
| İçerik | `data/projects.ts` (+ bileşen içi sabitler) | Projeler listesi ve `Project` tipi |
| Tema | `app/globals.css` | Tailwind 4 `@theme` ile renk ve animasyon token'ları |

## Sunucu ve istemci bileşenleri
`'use client'` olanlar: `app/template.tsx`, `app/projects/page.tsx` (filtre state'i), `components/Navbar.tsx` (`usePathname`), `components/Hero.tsx`, `components/Skills.tsx`, `components/Experience.tsx` (Framer Motion). Diğerleri (`app/page.tsx`, `app/about/page.tsx`, `app/contact/page.tsx`, `app/projects/[id]/page.tsx`, `FeaturedProjects`, `ProjectCard`) sunucu bileşenidir.

## Dizin haritası
```
app/
  layout.tsx          kök düzen + Navbar
  template.tsx        rota geçiş animasyonu
  globals.css         Tailwind import + @theme token'ları
  icon.svg            favicon (App Router dosya kuralı)
  page.tsx            /          Hero + FeaturedProjects
  about/page.tsx      /about     metin + Skills + Experience
  projects/page.tsx   /projects  filtrelenebilir proje ızgarası
  projects/[id]/page.tsx  /projects/:id  proje detayı
  contact/page.tsx    /contact   iletişim kartları
components/           Navbar, Hero, FeaturedProjects, ProjectCard, Skills, Experience, PageTransition (boş)
data/projects.ts      Project arayüzü + projects dizisi
public/               statik dosyalar (profil görseli, Next varsayılan SVG'leri)
```
`next.config.ts` boş bir yapılandırma döndürür. `@/` yolu `tsconfig.json`'da proje köküne eşlenmiştir.
