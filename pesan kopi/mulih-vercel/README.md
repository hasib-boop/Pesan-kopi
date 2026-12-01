# Mulih — Rumah Kopi Diskusi (Temanggung)

Situs statis, siap deploy ke Vercel (tanpa build).

## Isi folder
- `index.html` — seluruh situs
- `kustom.js` — hasil Mode Edit (awalnya kosong)
- `vercel.json` — pengaturan Vercel

## Deploy
**Lewat GitHub (disarankan)**
1. Upload folder ini ke repo GitHub baru.
2. Di vercel.com klik *Add New → Project*, pilih repo.
3. Framework Preset: **Other**. Build Command & Output Directory dikosongkan. Klik *Deploy*.

**Lewat CLI**
```
npm i -g vercel
cd mulih-vercel
vercel --prod
```

## Cara mengedit
1. Buka `https://domainmu.vercel.app/?edit` (atau tekan Ctrl+Shift+E).
2. Ubah teks, gambar, ikon, produk, warna, kontak, peta, atau bagian lewat toolbar.
3. Perubahan tersimpan di browser Anda. Agar terlihat semua pengunjung: klik **Ekspor**, unduh `kustom.js`, timpa file `kustom.js` di repo, commit/deploy ulang.

Catatan: ini bukan sistem login. Orang lain yang membuka `?edit` hanya mengubah tampilan di browsernya sendiri.

## Data toko
- WhatsApp: 6285861583219
- Maps: https://maps.app.goo.gl/FNHiZ6psGFk5VzVz7
