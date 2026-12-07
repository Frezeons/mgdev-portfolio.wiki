> **English:** [Getting-Started](Getting-Started)

# Kurulum

## Önkoşullar
- Node.js ve npm (paket yöneticisi npm; depoda `package-lock.json` var). Gerekli Node sürümü depoda sabitlenmemiş (`engines` alanı yok); Next.js 16'nın kendi asgari sürümü geçerlidir.

## Kurulum ve çalıştırma
```bash
git clone <depo-url>
cd mgdev-portfolio
npm install
npm run dev        # next dev -p 3004
```
Tarayıcıda `http://localhost:3004`.

| Script | Komut | Amaç |
|---|---|---|
| `dev` | `next dev -p 3004` | Geliştirme sunucusu |
| `build` | `next build` | Üretim derlemesi |
| `start` | `next start -p 3004` | Derlenmiş uygulamayı sunar |
| `lint` | `eslint` | `eslint.config.mjs` (Next core-web-vitals + TypeScript kuralları) |

## Port
Port `3004`, `package.json` içinde `-p` ile sabittir; `PORT` ortam değişkeni bunu ezmez.

## Ortam değişkenleri
Yok. Kodda `process.env` okuması bulunmuyor ve `.env.example` dosyası yok. Site hiçbir anahtar gerektirmez.
