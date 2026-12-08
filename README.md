# Redesain Website Interaktif — Dinas Pendidikan (Dispendik)

Proyek perancangan ulang (*redesign*) antarmuka web untuk situs web **Dinas Pendidikan (Dispendik)** dengan pendekatan antarmuka modern, tata letak yang lebih terstruktur, serta pengalaman pengguna yang lebih interaktif.

> **Sumber Desain:** Diadaptasi dari proyek [**Desain Website Interaktif**](https://www.figma.com/design/LXEeFGHRchkipTvKyajW45/Desain-Website-Interaktif) di Figma (`figma/repo-template`).

---

## Ringkasan Proyek

Repositori ini berisi implementasi kode antarmuka berbasis **TypeScript**, **CSS**, dan **HTML** dengan konfigurasi [**Vite**](https://github.com/Liandani/RedesainWebsiteDispendik/blob/main/vite.config.ts) untuk menerjemahkan konsep desain interaktif menjadi aplikasi web yang responsif dan mudah dinavigasi.

### Fokus Utama
* **Keterbacaan Informasi:** Penyajian informasi layanan pendidikan dan pengumuman agar lebih mudah dipindai pengguna.
* **Navigasi & Interaktivitas:** Alur navigasi antarmuka yang lebih jelas dan interaktif dibandingkan tampilan konvensional.
* **Konsistensi Visual:** Penerapan komponen antarmuka dan gaya visual yang selaras dengan desain Figma.

---

## Teknologi yang Digunakan

| Komponen | Teknologi / Proporsi |
| :--- | :--- |
| **Bahasa Utama** | TypeScript (**85,4%**), CSS (**14,5%**), HTML (**0,1%**) |
| **Build & Dev Server** | [Vite](https://github.com/Liandani/RedesainWebsiteDispendik/blob/main/vite.config.ts) (`vite.config.ts`) |
| **Referensi Desain** | Figma (`Desain Website Interaktif`) |

---

## Struktur Proyek

```text
RedesainWebsiteDispendik/
├── src/             # Kode sumber komponen & logika antarmuka
├── index.html       # Titik masuk utama aplikasi web
├── package.json     # Daftar dependensi & skrip NPM
├── vite.config.ts   # Konfigurasi build dan server pengembangan Vite
└── README.md        # Dokumentasi proyek
