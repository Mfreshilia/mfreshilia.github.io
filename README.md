# mfreshilia.github.io

Website pribadi Michelle, dibangun dengan [Astro](https://astro.build) dan tayang di https://mfreshilia.github.io.

## Mengubah isi

- **Teks beranda** (nama, perkenalan, tentang, proyek, tautan): `src/data/site.ts`
- **Tulisan blog**: tambah file `.md` di `src/content/blog/`
- **Warna & font**: `src/styles/global.css`

Setiap push ke branch `main` otomatis di-build dan di-deploy oleh GitHub Actions (`.github/workflows/deploy.yml`).

## Menjalankan di komputer sendiri

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # hasil di folder dist/
```
