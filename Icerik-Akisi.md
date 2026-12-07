> **English:** [Content-Flow](Content-Flow)

# Derinlemesine: İçerik Nasıl Tanımlanır ve Sayfalara Akar

```mermaid
flowchart TD
    subgraph Kaynak
      D[("data/projects.ts")]
      SK["Skills.tsx::skillCategories"]
      EX["Experience.tsx::educationData, workData"]
      J["JSX metinleri: Hero, about, contact"]
    end
    D --> FP["FeaturedProjects - ilk 3"]
    D --> PL["/projects - filtre"]
    D --> PD["/projects/[id] - detay"]
    D --> NB["Navbar - breadcrumb başlığı"]
    FP --> PC["ProjectCard + techIcons"]
    PL --> PC
    SK --> AB["/about"]
    EX --> AB
    J --> HP["/ ve /contact"]
```

## Yeni proje eklemek
1. `data/projects.ts` içindeki `projects` dizisine yeni bir nesne ekle; `Project` arayüzü zorunlu alanları (`id`, `title`, `description`, `tech`, `link`) TypeScript ile denetler.
2. Benzersiz bir sayısal `id` ver. Ana sayfada görünmesini istiyorsan dizinin ilk üç sırasından birine koy.
3. `tech` değerlerinin ikonu yoksa `components/ProjectCard.tsx::techIcons`'a `react-icons`'tan bir ikon ekle (anahtar tam eşleşir, büyük/küçük harf duyarlı).
4. Başka bir yere kayıt gerekmez: filtre, detay rotası ve breadcrumb otomatik çalışır.

## Yetenek ya da deneyim eklemek
- Yetenek: `components/Skills.tsx::skillCategories` içindeki ilgili kategorinin `skills` dizisi. Yeni kategori renkleri tam Tailwind sınıf adı olarak yazılmalı (`border-t-macchiato-peach`), çünkü Tailwind sınıfları kaynak metinden tarar; dinamik birleştirilmiş sınıf adları üretilmez.
- Deneyim: `components/Experience.tsx` içindeki `educationData` / `workData`. Dizi boşsa bileşen yedek bir metin gösterir.

## Statik oluşturma
`app/projects/[id]/page.tsx` `generateStaticParams` dışa aktarmaz; bu rotanın derlemede önceden mi yoksa istek anında mı üretildiği kodda açıkça belirtilmemiştir (Next.js varsayılanına bırakılmıştır).
