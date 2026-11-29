# Droply 💧

> Ekstrak URL, apapun & dimanapun.

Downloader video berbasis web — strip watermark, grab thumbnail, extract audio. TikTok, Instagram, YouTube, Twitter & more.

---

## Features

- **Remove Watermark** — Download video bersih tanpa logo
- **Remove WM (HD)** — Download video 1080p tanpa watermark  
- **Download Thumbnail** — Ambil gambar/cover dari video
- **Download Sound** — Extract audio jadi MP3

## Supported Platforms

| Platform | Status |
|----------|--------|
| TikTok | ✅ Full support |
| Instagram | ✅ Via Cobalt |
| YouTube | ✅ Via Cobalt |
| Twitter/X | ✅ Via Cobalt |
| Facebook | ✅ Via Cobalt |

## Tech Stack

- Pure HTML / CSS / JS — no framework
- [tikwm.com](https://tikwm.com) API — TikTok
- [cobalt.tools](https://cobalt.tools) API — platform lain

## Deploy

### Vercel (Recommended)
1. Fork / upload repo ini ke GitHub
2. Buka [vercel.com](https://vercel.com) → New Project
3. Connect repo ini
4. Deploy — selesai

### Manual
Cukup buka `index.html` di browser. Tidak butuh server.

## Notes

- API third-party bisa berubah sewaktu-waktu
- Download via blob fetch, fallback ke tab baru jika CORS
- No data disimpan, no tracking

---

Built by `/Cvold` · Powered by [Droply](https://github.com)
