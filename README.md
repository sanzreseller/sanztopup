# Sanmon: website top up game (frontend)

React, TypeScript, Tailwind CSS v4, Framer Motion, Lucide. Tanpa backend; semua transaksi simulasi.

```bash
npm install
npm run dev
npm run build   # typecheck + hasil satu berkas di dist/index.html
```

## Halaman
`/` beranda, `/pulsa`, `/games`, `/game/:id`, `/promo`, `/pembayaran`, `/cek`, `/akun`, `/bantuan`, `/terms`, `/privacy`

## Gambar game
Ada di `src/assets/games/`. Logo dan gambar tersebut milik penerbit masing-masing:
pastikan Anda punya izin sebelum situs ini dipublikasikan untuk umum.

## Sebelum produksi
Ganti harga dan teks legal, buat backend dan autentikasi, dan pindahkan ke SSR/SSG bila butuh SEO per halaman game.
