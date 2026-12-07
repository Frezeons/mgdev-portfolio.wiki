> **English:** [Animation-Conventions](Animation-Conventions)

# Derinlemesine: Animasyon Kuralları

Animasyonlar üç araçla yapılır: Framer Motion (`motion`, `AnimatePresence`), Tailwind geçiş sınıfları (`transition-*`, `hover:`) ve `@theme`'deki tek özel keyframe (`terminal-blink`).

```mermaid
flowchart TD
    R["Rota değişimi"] --> T["app/template.tsx: blur fade"]
    T --> M["Sayfa içi giriş: initial/animate"]
    T --> S["Kaydırınca beliren: whileInView, once"]
    T --> LA["Filtre ızgarası: layout + AnimatePresence popLayout"]
    T --> H["Hover: Tailwind transition sınıfları"]
```

## Kalıplar
| Kalıp | Nerede | Değerler (koddan) |
|---|---|---|
| Sayfa geçişi | `app/template.tsx` | `opacity 0→1`, `y 15→0`, `blur(10px)→blur(0px)`, `easeOut`, `0.4s` |
| Hero girişi | `components/Hero.tsx` | metin `x -30→0` `0.6s` gecikme `0.2`; görsel `scale 0.8→1` + blur, gecikme `0.4` |
| Kaydırınca belirme | `Skills.tsx`, `Experience.tsx` | `y 30→0`, `whileInView`, `viewport { once: true, margin: "-50px" }`, `0.5s`; Skills'te gecikme `index * 0.15` (kademeli) |
| Başlık girişi | `app/projects/page.tsx` | `y -20→0`, `0.5s`, filtre alanı `delay 0.1` |
| Filtre ızgarası | `app/projects/page.tsx` | kapsayıcı `layout`; öğeler `layout`, `scale 0.9→1`, `exit` ile, `AnimatePresence mode="popLayout"`, `0.3s` |
| Filtre paneli aç/kapa | `app/projects/page.tsx` | Framer değil: `max-h-0`/`max-h-[500px]` + `transition-all duration-500` |
| Kart hover | `ProjectCard.tsx` | `hover:-translate-y-1`, `duration-300` |
| Terminal imleci | `Navbar.tsx` | `animate-terminal-blink` (1 s, sonsuz) |

## Kurallar
- Framer Motion kullanan her bileşen `'use client'` olmalı. Sunucu bileşeninde (`FeaturedProjects`, `ProjectCard`, detay sayfası) yalnızca Tailwind geçişleri kullanılır.
- `template.tsx` her gezinmede yeniden bağlanır (layout'tan farkı budur); bu yüzden giriş animasyonu her sayfada tekrar oynar. Navbar layout'ta olduğu için animasyona girmez.
- Ölçek: süreler 0.3–0.6 s, easing `easeOut`. Yeni animasyonlar bu aralıkta tutulursa tutarlı kalır.
- `components/PageTransition.tsx` boş bir dosyadır; geçiş `template.tsx`'tedir.
- Kodda `prefers-reduced-motion` için özel bir işlem yoktur.
