> **English:** [Getting-Started](Getting-Started)

# Kurulum

## Önkoşullar
- Node.js ve npm (paket yöneticisi npm; depoda `package-lock.json` var). Gerekli Node sürümü depoda sabitlenmemiş (`engines` alanı yok); Next.js 16'nın kendi asgari sürümü geçerlidir.

## Kurulum ve çalıştırma
```bash
git clone <depo-url>
cd mgdev-portfolio
npm install
npm run dev        # next dev
```
Tarayıcıda `http://localhost:3000`.

| Script | Komut | Amaç |
|---|---|---|
| `dev` | `next dev` | Geliştirme sunucusu |
| `build` | `next build` | Üretim derlemesi |
| `start` | `next start` | Derlenmiş uygulamayı sunar |
| `lint` | `eslint` | `eslint.config.mjs` (Next core-web-vitals + TypeScript kuralları) |

## Port
Script'ler port belirtmez, bu yüzden Next.js varsayılanı `3000` kullanılır. Başka bir port için Next.js CLI'nin `-p` bayrağı verilebilir (ör. `npm run dev -- -p 3001`).

## Ortam değişkenleri
Yok. Kodda `process.env` okuması bulunmuyor ve `.env.example` dosyası yok. Site hiçbir anahtar gerektirmez.
