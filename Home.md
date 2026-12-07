> **English:** [Home-EN](Home-EN)

# mgdev-portfolio

Kişisel geliştirici portfolyo sitesi. Dört sayfası var (ana sayfa, hakkımda, projeler, iletişim) ve bir proje detay sayfası. Veritabanı, API ya da sunucu tarafı veri kaynağı yoktur: tüm içerik TypeScript dosyalarında ve bileşenlerin içinde statik olarak tanımlıdır.

## Durum
Çalışan, statik içerikli bir Next.js App Router uygulaması. Ortam değişkeni okumaz, harici servise bağlanmaz. Otomatik test yoktur; doğrulama `npm run lint` + tarayıcıda gezinmedir.

## Yığın
| Katman | Teknoloji (`package.json`) |
|---|---|
| Framework | Next.js `^16.2.0`, React `19.2.3` |
| Dil | TypeScript `^5` |
| Stil | Tailwind CSS `^4` (`@tailwindcss/postcss`), Catppuccin renkleri (`app/globals.css`) |
| Animasyon | Framer Motion `^12.38.0` |
| İkonlar | `react-icons` `^5.6.0` |
| Font | JetBrains Mono (`next/font/google`, `app/layout.tsx`) |

## Buradan başla
1. [Kurulum](Kurulum) — çalıştır.
2. [Mimari](Mimari) — dosyalar nerede, neden.
3. [Veri Akışı](Veri-Akisi) — içerik sayfalara nasıl ulaşıyor.
4. [İçerik ve Veri Modeli](Veri-Modeli) — `data/projects.ts` ve diğer içerik yerleri.
5. [Modüller](Moduller) — bileşen bileşen rehber.
6. Derinlemesine: [Tema ve Token'lar](Tema-ve-Tokenlar), [Animasyon Kuralları](Animasyon-Kurallari).
7. [Test ve Doğrulama](Test-ve-Dogrulama), [Katkı Rehberi](Katki-Rehberi).
