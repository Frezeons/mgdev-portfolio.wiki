> **English:** [Contributing](Contributing)

# Katkı Rehberi

## Kurallar
- Paket yöneticisi npm. Yeni bağımlılık yerine kurulu olanları kullan (`framer-motion`, `react-icons`, Tailwind).
- Kod ve tanımlayıcılar İngilizce; site metinleri İngilizce. Koddaki yorumlar Türkçedir.
- Renkleri yalnızca `@theme` token'larıyla ver (`text-macchiato-*`); ham hex yazma. Bkz. [Tema-ve-Tokenlar](Tema-ve-Tokenlar).
- Animasyon ekliyorsan [Animasyon-Kurallari](Animasyon-Kurallari)'ndaki süre/easing aralığına uy; Framer Motion gerekiyorsa bileşen `'use client'` olmalı.
- İçe aktarmalarda `@/` takma adını kullan.

## Branch ve commit
- `main`'e doğrudan commit atılmaz; her iş için ayrı branch.
- Conventional Commits: `tip(kapsam): kısa açıklama` (`feat`, `fix`, `refactor`, `docs`, `chore`...). Başlık İngilizce, emir kipinde; trivial olmayan commit'lerde gövde açıklayıcı olmalı (ne ve neden).

## Bilinen tuzaklar
- `@theme`'de olmayan bir renk adı (ör. `macchiato-surface2`) sessizce stil üretmez.
- Tailwind sınıf adları kaynakta tam yazılmalı; string birleştirme ile üretilen sınıflar CSS'e girmez.
- `tech` yazımı `techIcons` anahtarlarıyla birebir eşleşmezse kartta genel `FaCode` ikonu çıkar.
- Projelerin sırası öne çıkanları belirler (`slice(0, 3)`).
- `app/projects/[id]/page.tsx`'te `params` bir Promise'tir; `await` edilmeden kullanılamaz.

## Yeni gelenler için iyi başlangıç noktaları
1. `data/projects.ts` — içerik modelini ve tüm sayfaların neyi tükettiğini görmek için.
2. `components/Navbar.tsx` — `usePathname` ile breadcrumb üretimi; küçük ve kendi içinde.
3. `app/projects/page.tsx` — istemci state'i ve Framer Motion layout animasyonu bir arada.
4. `app/globals.css` — tüm tema tek dosyada.
5. Küçük temizlik fırsatları: boş `components/PageTransition.tsx`, kullanılmayan `Project.link` alanı ve `mocha` token'ları, tanımsız `surface2` sınıfı.
