## 1. Mengapa deretan card perlu h-100, dan apa fungsi mt-auto pada tombol card?

h-100 membuat setiap card mengisi tinggi kolomnya (100%). Dalam satu baris grid, semua card dengan h-100 akan sama tinggi walaupun isinya berbeda panjang. Tanpa h-100, card hanya setinggi isinya, sehingga deretan card terlihat tidak rata.

mt-auto memberi margin atas otomatis, yang mendorong elemen ke bagian bawah. Agar ini berfungsi, elemen induknya harus berupa flex container. .card sudah flex dengan arah kolom, jadi tombol yang langsung berada di dalam .card akan menempel di bawah. Jika tombol berada di dalam .card-body, mt-auto tidak bekerja kecuali .card-body diberi d-flex flex-column. Di file Anda, card statistik tidak memakai tombol, jadi keduanya tidak berlaku di sana, tetapi tombol Detail atau Hapus di card lain akan memerlukan aturan ini.

## 2. Sebutkan empat cara modal Bootstrap dapat ditutup dan opsi yang mencegah dua di antaranya.

Ada empat cara umum. Pertama, tombol X dengan data-bs-dismiss="modal". Kedua, tombol apa pun dengan data-bs-dismiss="modal", seperti tombol Batal. Ketiga, klik pada backdrop (area gelap di luar modal). Keempat, tombol Esc. Selain itu, modal bisa ditutup lewat JavaScript dengan bootstrap.Modal.getInstance(el).hide().

Dua opsi yang mencegah penutupan lewat backdrop dan Esc adalah data-bs-backdrop="static" dan data-bs-keyboard="false". Modal Tambah di file Anda memakai keduanya agar data yang sedang diisi tidak hilang karena klik yang tidak disengaja. Tombol X dan Batal tetap berfungsi di modal seperti ini.

## 3. Jelaskan manfaat event.relatedTarget pada event show.bs.modal.

Pada show.bs.modal, relatedTarget adalah elemen yang memicu modal, yaitu tombol yang diklik. Dengan itu, satu modal bisa dipakai untuk banyak baris. Modal Hapus di file Anda memakai e.relatedTarget.dataset.nama untuk menampilkan nama yang dipilih, dan e.relatedTarget.closest('tr') untuk mengetahui baris mana yang harus dihapus. Modal Detail juga memakai cara yang sama untuk mengisi NIM dan nama. Perlu diingat bahwa relatedTarget hanya ada jika modal dibuka lewat klik pada elemen dengan data-bs-toggle. Jika modal dibuka dengan modal.show() dari JavaScript, nilainya undefined, sehingga akses dataset akan error.

## 4. Apa perbedaan perilaku offcanvas dan offcanvas-lg di layar 375 px dan 1280 px?

offcanvas selalu berupa panel geser yang tersembunyi di semua lebar layar, sehingga perlu tombol untuk membukanya. offcanvas-lg hanya berperilaku seperti itu di bawah breakpoint lg (992 px). Di atas 992 px, ia kembali menjadi elemen biasa yang selalu terlihat dalam tata letak.

Di layar 375 px, sidebar tersembunyi dan dibuka lewat tombol Menu (yang hanya tampil di bawah lg berkat d-lg-none). Sidebar muncul sebagai panel dari kiri dengan latar gelap. Di layar 1280 px, sidebar selalu terlihat sebagai kolom kiri, tombol Menu disembunyikan, dan sticky-lg-top membuatnya tetap di tempat saat halaman digulir.

## 5. Mengapa sidebar dashboard sebaiknya hanya berisi navigasi?

Sidebar berfungsi sebagai menu global yang sama di setiap halaman, sehingga pengguna selalu tahu di mana mereka berada. Jika statistik, form, atau tabel dimasukkan ke sidebar, akan terjadi beberapa masalah. Di layar kecil, konten itu tersembunyi di dalam menu dan sulit dijangkau. Halaman juga menjadi membingungkan karena konten utama dan konten pendukung bercampur. Selain itu, pembaca layar mengenali <nav> dengan aria-label sebagai landmark navigasi, dan landmark itu akan kehilangan maknanya jika berisi hal lain. Statistik, tabel, dan form sebaiknya tetap berada di <main>.

## 6. Apa perbedaan event input dan change pada kotak pencarian?

Event input terpicu setiap kali nilai berubah, termasuk saat mengetik, menempel, memotong, menghapus, dan saat input suara. Itu sebabnya cari.addEventListener('input', saring) membuat pencarian berjalan secara real-time.

Event change pada <input type="text"> atau type="search" hanya terpicu saat nilai sudah dikonfirmasi, yaitu ketika kursor keluar dari kolom atau pengguna menekan Enter. Untuk pencarian, change terlalu lambat. Untuk <select> seperti filter status, change terpicu tepat saat pilihan berubah, sehingga itulah yang dipakai di file Anda.

## 7. Kapan memakai toast, alert, dan modal? Beri contoh SIAKAD untuk masing-masing.

Toast dipakai untuk notifikasi singkat setelah suatu aksi selesai. Ia tidak menghalangi pekerjaan dan hilang sendiri. Contoh di SIAKAD adalah "Rina Aulia berhasil ditambahkan." atau "Data Fajar Nugroho dihapus."

Alert dipakai untuk pesan yang tetap terlihat selama kondisinya berlaku, biasanya berada dekat konteks yang relevan. Contoh di SIAKAD adalah banner "Batas pembaruan status mahasiswa: 30 November." di bagian atas halaman, dan pesan "NIM 2310010001 sudah terdaftar" di dalam form Tambah Mahasiswa.

Modal dipakai ketika pengguna harus memutuskan sesuatu atau mengisi data sebelum melanjutkan. Contoh di SIAKAD adalah konfirmasi hapus, form Tambah Mahasiswa, dan detail mahasiswa. Modal sebaiknya tidak dipakai untuk pesan informasi biasa, karena ia memblokir layar dan mengganggu alur kerja.