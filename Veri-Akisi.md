> **English:** [Data-Flow](Data-Flow)

# Veri Akışı

Tüm veri derleme zamanında import edilen statik modüllerden gelir; ağ isteği yoktur. Aşağıdaki dört akış sitenin tamamını kapsar.

## 1. Ana sayfadaki öne çıkan projeler
```mermaid
flowchart LR
    D[("data/projects.ts::projects")] --> F["FeaturedProjects: projects.slice(0, 3)"]
    F --> C["ProjectCard x3"]
    C --> L["Link /projects/id"]
```
1. `app/page.tsx` `Hero` ve `FeaturedProjects`'i render eder.
2. `components/FeaturedProjects.tsx` dizinin **ilk üç** elemanını alır — dizideki sıra öne çıkanları belirler.
3. Her öğe `components/ProjectCard.tsx`'e verilir; kart `/projects/${project.id}` adresine `Link`'tir.

## 2. Proje listesi ve teknoloji filtresi (istemci)
```mermaid
sequenceDiagram
    participant K as Kullanıcı
    participant P as app/projects/page.tsx
    participant D as data/projects.ts
    D->>P: projects dizisi
    P->>P: allTechs = All + benzersiz tech
    K->>P: Filtre butonu (isFilterOpen)
    K->>P: Teknoloji seç (setSelectedTech)
    P->>P: filteredProjects = tech.includes(seçili)
    P->>K: AnimatePresence ile ızgarayı yeniden çiz
```
1. `allTechs`, `projects.flatMap(p => p.tech)` üzerinden bir `Set` ile türetilir, başına `"All"` eklenir. Ayrı bir etiket listesi tutulmaz.
2. `selectedTech` `"All"` ise tüm projeler, değilse `project.tech.includes(selectedTech)` olanlar gösterilir.
3. Seçimden sonra menü kapanır; sonuç boşsa "No projects found for this technology." yazar.
4. Filtre durumu yalnızca bileşen state'indedir; URL'ye yazılmaz, sayfa yenilenince sıfırlanır.

## 3. Proje detay sayfası
```mermaid
flowchart LR
    U["URL /projects/:id"] --> P["await params"]
    P --> N["Number(id)"]
    N --> F["projects.find"]
    F -->|bulundu| R["Başlık, tech, bağlantılar, detaylar"]
    F -->|yok| E["404 - Project not found metni"]
```
1. `app/projects/[id]/page.tsx::ProjectDetailPage` `params`'ı `await` eder (Promise).
2. `id` sayıya çevrilip `projects.find` ile aranır. Bulunamazsa satır içi bir "404" mesajı render edilir (Next.js `notFound()` kullanılmaz; dönen HTTP durum kodu koddan belirlenemedi).
3. `githubUrl` / `demoUrl` varsa butonları; `features` / `learnings` doluysa kartları gösterilir; `longDescription` yoksa yedek metin çıkar.

## 4. Breadcrumb (Navbar)
```mermaid
flowchart LR
    U["usePathname()"] --> S["split slash, boşları at"]
    S --> M["her parça için href"]
    M --> Q{"önceki parça projects mi"}
    Q -->|evet| T["projects.find ile başlığı göster"]
    Q -->|hayır| R["parçayı aynen göster"]
```
`components/Navbar.tsx` yolu terminal istemi gibi (`~/projects/<başlık>`) gösterir; `/projects/` altındaki sayısal parçayı `data/projects.ts`'ten proje başlığına çevirir. Son parça link değildir; sonunda yanıp sönen imleç (`animate-terminal-blink`) vardır.
