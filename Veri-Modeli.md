> **English:** [Data-Model](Data-Model)

# İçerik ve Veri Modeli

Veritabanı ve kalıcı durum yoktur. İçerik üç yerde tanımlıdır; hepsi yalnızca okunur, çalışma zamanında hiçbir şey yazmaz.

| İçerik | Nerede | Okuyan |
|---|---|---|
| Projeler | `data/projects.ts::projects` (`Project[]`) | `FeaturedProjects`, `app/projects/page.tsx`, `app/projects/[id]/page.tsx`, `Navbar` |
| Yetenekler | `components/Skills.tsx::skillCategories` | yalnızca `Skills` |
| Eğitim / iş deneyimi | `components/Experience.tsx::educationData`, `workData` (`ExperienceItem[]`) | yalnızca `Experience` |
| Hero, Hakkımda, İletişim metinleri ve sosyal bağlantılar | doğrudan JSX içinde: `components/Hero.tsx`, `app/about/page.tsx`, `app/contact/page.tsx` | ilgili bileşen |
| Profil görseli | `public/` altında, `Hero.tsx` `next/image` ile | `Hero` |

```mermaid
erDiagram
    PROJECT {
        number id "URL anahtarı, benzersiz olmalı"
        string title
        string description "kart ve detay özeti"
        string_array tech "filtre ve ikon kaynağı"
        string link "tanımlı ama kullanılmıyor"
        string longDescription "opsiyonel"
        string githubUrl "opsiyonel"
        string demoUrl "opsiyonel"
        string_array features "opsiyonel"
        string_array learnings "opsiyonel"
    }
    SKILL_CATEGORY {
        string title
        string_array skills
        string borderColor "Tailwind sınıfı"
        string textColor "Tailwind sınıfı"
    }
    EXPERIENCE_ITEM {
        number id
        string title
        string organization
        string date
        string description "opsiyonel, render edilmiyor"
    }
```

## Kurallar
- `id` hem URL'yi (`/projects/<id>`) hem breadcrumb eşlemesini belirler; benzersiz ve sayısal olmalı.
- Dizideki sıra önemlidir: ilk üç proje ana sayfada öne çıkar.
- `tech` değerleri serbest metindir; filtre listesi bunlardan otomatik türetilir. Bir değerin kartta ikonu olması için `components/ProjectCard.tsx::techIcons` eşlemesinde aynı yazımla bulunması gerekir, yoksa `FaCode` gösterilir.
- `Project.link` ve `ExperienceItem.description` alanları kodda hiçbir yerde render edilmiyor.

Ayrıntı: [İçerik Akışı](Icerik-Akisi).
