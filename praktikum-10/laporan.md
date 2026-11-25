# Laporan Praktikum Pertemuan 10 — Pemrograman Web 1

Nama  : Andika Ega
NIM   : 2510010117
Kelas : REG B PAGI

## Percobaan 1 — Navbar Lab

| No | Eksperimen | Pengamatan |
|----|-----------|------------|
| 1 | Class `#menuLab` dan nilai `aria-expanded` saat menu terbuka | Saat terbuka, `#menuLab` memiliki class `collapse show` dan tombol `aria-expanded="true"`; saat ditutup kembali `collapse` dan `false`. |
| 2 | Hamburger di 1000 px dengan `navbar-expand-lg` | Tidak tampil; menu berderet horizontal karena 1000 px ≥ 992 px. |
| 3 | Perilaku di 800 px: `-md` / tanpa sufiks / tanpa class expand | `-md`: di 800 px menu berderet. `navbar-expand`: selalu berderet, hamburger tidak pernah muncul. Tanpa class expand: selalu terlipat. |
| 4 | `data-bs-target` salah ketik | Tombol tidak membuka apa pun karena tidak ada elemen ber-`id="menu"`. |
| 5 | Tanpa JS bundle | Hamburger dan dropdown tidak bereaksi sama sekali: tampilan (CSS) tetap ada, tetapi perilaku (JavaScript) hilang. |
| 6 | `bg-dark` tanpa dan dengan `data-bs-theme="dark"` | `bg-dark` saja: latar gelap tetapi teks menu gelap sehingga hampir tidak terbaca. Dengan `data-bs-theme="dark"`, teks dan ikon hamburger berubah terang. |
| 7 | `sticky-top` vs `fixed-top` | `sticky-top`: navbar menempel saat digulir, judul tidak tertutup. `fixed-top`: judul tertutup navbar karena navbar keluar dari aliran dokumen. |

## Percobaan 2 — Buttons & Badges

| No | Eksperimen | Pengamatan |
|----|-----------|------------|
| 1 | Kelompok Batal–Simpan di 375 px dan 1000 px | Di 375 px kedua tombol bertumpuk selebar penuh (`d-grid`); di 1000 px sebaris dan rata kanan (`d-md-flex justify-content-md-end`). |
| 2 | Elemen nonaktif yang masih bisa difokus dengan Tab | `<button disabled>` dilewati Tab. Tautan dengan class `disabled` yang masih punya `href` tetap bisa difokus dan diaktifkan dengan Enter. Tautan tanpa `href` dengan `aria-disabled="true"` tidak menerima fokus. |
| 3 | Kontras `text-bg-warning` vs `bg-warning` | `text-bg-warning` menghasilkan teks gelap di atas kuning (kontras AA). `bg-warning` saja mewarisi warna teks putih sehingga kontrasnya rendah. |
| 4 | Nama tombol Notifikasi dengan dan tanpa `visually-hidden` | Dengan `visually-hidden`: "Notifikasi 3 notifikasi belum dibaca". Tanpa: hanya "Notifikasi 3". |

## Percobaan 3 — Tipografi

| Class lama | Utilitas pengganti | Tampilan sama? |
|------------|-------------------|----------------|
| `.judul-besar` | `display-5 text-center` | Ya |
| `.pembuka` | `lead text-body-secondary text-center` | Ya |
| `.label` | `text-uppercase fw-bold small` | Ya (letter-spacing sedikit berbeda) |
| `.catatan` | `small fst-italic` | Ya |
| `.nim` | `font-monospace` | Ya |

**Temuan Lighthouse untuk `<h4>`:** Elemen heading tidak berurutan menurun (h1 langsung ke h4). Solusi: tetap `<h2>`, ukuran tampilan diatur dengan `class="h4"`.

![Sebelum](p3-tipografi/sebelum.png) ![Sesudah](p3-tipografi/sesudah.png)

## Percobaan 4 — Dashboard

![Mobile, menu terbuka](p4-dashboard/mobile-menu-terbuka.png)
![Desktop](p4-dashboard/desktop.png)

Skor Lighthouse Accessibility: ___

### Verifikasi:
- [x] Navbar terlipat di bawah 992 px dan toggler membuka/menutup menu.
- [x] `data-bs-target` sama dengan `id` area collapse; toggler memiliki `aria-label`, `aria-controls`, `aria-expanded`.
- [x] Dropdown Admin Prodi terbuka dan rata kanan.
- [x] Badge notifikasi memiliki teks `visually-hidden`.
- [x] Hanya satu `btn-primary` dalam kelompok tombol aksi.
- [x] Tidak ada CSS tipografi manual; Lighthouse Accessibility dicatat di laporan.
- [ ] Tangkapan layar mobile-menu-terbuka.png (375 px) dan desktop.png (1280 px) disimpan.

## Jawaban Pertanyaan Analisis

1. **Apa yang dilakukan JavaScript Bootstrap terhadap DOM saat hamburger diklik?**
   JavaScript Bootstrap menambahkan class `show` pada elemen `#menuLab` (dari `collapse` menjadi `collapse show`) dan mengubah atribut `aria-expanded` pada tombol toggler dari `"false"` menjadi `"true"`. Ini merupakan manipulasi DOM seperti yang dipelajari pada pertemuan 6, di mana JavaScript mengubah atribut dan class elemen secara dinamis.

2. **Mengapa pada langkah 5 tampilan navbar tetap ada tetapi interaksinya hilang?**
   Karena CSS Bootstrap tetap termuat sehingga tampilan visual (styling) navbar masih ada. Namun perilaku interaktif seperti toggle hamburger dan dropdown memerlukan JavaScript (`bootstrap.bundle.min.js`). Tanpa JS, event listener tidak terpasang sehingga klik tidak menghasilkan perubahan DOM apapun.

3. **Mengapa tautan dengan class `disabled` yang masih memiliki `href` dianggap tidak aman?**
   Karena class `disabled` hanya mengubah tampilan visual (opacity, pointer-events di CSS). Namun pengguna masih bisa mengakses tautan tersebut melalui keyboard (Tab + Enter) atau assistive technology. Ini menciptakan ketidakkonsistenan antara tampilan dan perilaku sebenarnya, yang bisa membingungkan dan berpotensi membuka akses ke halaman yang seharusnya diblokir.

4. **Dua alasan `<h2 class="h5">` lebih baik daripada `<h5>` untuk judul panel dashboard:**
   - Menjaga hierarki heading yang benar (h1 → h2) untuk aksesibilitas dan SEO; Lighthouse akan melaporkan error jika heading melompat dari h1 ke h5.
   - Memisahkan semantik (level heading) dari presentasi (ukuran visual), sehingga tampilan bisa diatur tanpa merusak struktur dokumen.

5. **Skor Lighthouse Accessibility:** ___ (isi setelah menjalankan Lighthouse)

## Kesimpulan

Pada praktikum pertemuan 10 ini, saya mempelajari cara membangun navbar responsif dengan Bootstrap 5 yang dapat terlipat pada breakpoint tertentu menggunakan class `navbar-expand-lg` dan komponen collapse. Saya juga memahami pentingnya tiga syarat agar collapse berfungsi: JS bundle termuat, `data-bs-target` cocok dengan `id`, dan struktur HTML yang benar. Selain itu, penggunaan utilitas tipografi Bootstrap menggantikan CSS manual membuat kode lebih konsisten dan mudah dipelihara. Badge dengan `visually-hidden` dan penggunaan `text-bg-*` memastikan aksesibilitas yang baik bagi semua pengguna.
