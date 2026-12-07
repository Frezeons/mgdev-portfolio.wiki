> **English:** [Theming-and-Tokens](Theming-and-Tokens)

# Derinlemesine: Tema ve Token'lar

Tema Tailwind CSS 4'ün CSS-öncelikli yapılandırmasıyla kurulur; `tailwind.config.*` dosyası yoktur. PostCSS yalnızca `@tailwindcss/postcss` eklentisini çalıştırır (`postcss.config.mjs`).

```mermaid
flowchart LR
    G["app/globals.css: @import tailwindcss"] --> TH["@theme bloğu"]
    TH --> C["--color-macchiato-* ve --color-mocha-*"]
    TH --> AN["--animate-terminal-blink + @keyframes"]
    C --> U["bg-macchiato-base, text-macchiato-mauve, ..."]
    AN --> NB["Navbar imleci: animate-terminal-blink"]
    U --> L["layout.tsx body"]
```

## Renkler
`app/globals.css` içindeki `@theme` iki Catppuccin varyantından elle seçilmiş renkleri tanımlar:
- `--color-macchiato-*`: `base`, `text`, `mantle`, `crust`, `surface0`, `surface1`, `green`, `blue`, `mauve`, `peach`, `red`. **Sitede kullanılan palet budur.**
- `--color-mocha-*`: aynı adlar; tanımlı ama bileşenlerde kullanılmıyor.

Tailwind 4 her `--color-<ad>` değişkeninden `bg-<ad>`, `text-<ad>`, `border-<ad>` vb. yardımcı sınıfları üretir. Gövde `app/layout.tsx`'te `bg-macchiato-base text-macchiato-text` alır.

## Renk rolleri (kodda gözlenen kullanım)
| Token | Tipik kullanım |
|---|---|
| `macchiato-base` | sayfa arka planı |
| `macchiato-surface0` / `surface1` | kart zemini / kenarlık ve etiket zemini |
| `macchiato-text` | gövde metni |
| `macchiato-blue` | proje kartı başlığı, hover kenarlığı |
| `macchiato-red` | breadcrumb, link hover, imleç |
| `macchiato-mauve` | başlık ikonları, seçili filtre |
| `macchiato-peach`, `green` | ikincil vurgular (yetenek kategorileri, detay kartları) |
| `macchiato-crust` | koyu zemin üzerindeki metin (seçili buton) |

## Dikkat
- Yalnızca `@theme`'de tanımlı adlar sınıf üretir. Örneğin `text-macchiato-surface2` kodda kullanılıyor ama `surface2` tanımlı değil, bu yüzden stil uygulanmaz. Yeni bir ton gerekiyorsa önce `@theme`'e eklenmeli.
- `@catppuccin/tailwindcss` ve `@catppuccin/palette` paketleri bağımlılıklarda var ama `globals.css` bunları import etmiyor; renkler sabit hex olarak yazılı. `next-themes` de kurulu ama kullanılmıyor — açık/koyu tema geçişi yok, site yalnızca koyu.
- Font: `app/layout.tsx` JetBrains Mono'yu `next/font/google` ile 300–800 ağırlıklarında yükleyip `body`'ye sınıf olarak verir; terminal estetiğinin parçasıdır.
