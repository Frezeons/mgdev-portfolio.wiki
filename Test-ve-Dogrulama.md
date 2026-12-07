> **English:** [Testing](Testing)

# Test ve Doğrulama

Projede otomatik test (birim, e2e) ve test script'i yoktur. Doğrulama şunlardan oluşur:

1. `npm run lint` — ESLint, `eslint-config-next` core-web-vitals ve TypeScript kural setleriyle (`eslint.config.mjs`).
2. `npm run build` — TypeScript tip hatalarını ve rota derlemesini yakalar.
3. Tarayıcıda golden path (`npm run dev`, `http://localhost:3004`):
   - `/` → Hero ve 3 öne çıkan kart görünür; "view all projects" `/projects`'e gider.
   - `/projects` → filtre aç, bir teknoloji seç, ızgara daralır; "All" hepsini geri getirir.
   - Bir karta tıkla → `/projects/<id>`, breadcrumb proje başlığını gösterir; olmayan bir id satır içi 404 metni verir.
   - `/about` → yetenek ve deneyim kartları kaydırınca belirir.
   - `/contact` → kartlar doğru dış bağlantılara gider.

**"Bitti" demek:** lint ve build temiz, yukarıdaki yol tarayıcıda hatasız (konsolda hata yok).
