# Data Anggota Ilaikum

Repositori ini berisi aplikasi website untuk melakukan **backup data anggota ke dalam bentuk digital**. Sistem ini bertujuan membantu penyimpanan, pencarian, pengelolaan, dan dokumentasi data anggota agar tidak bergantung pada catatan fisik atau hanya tersimpan di satu perangkat.

## Informasi proyek

- **Nama proyek:** Data
- **Jenis aplikasi:** Website
- **Tujuan utama:** Backup dan pengelolaan data anggota secara digital
- **Status:** Dokumentasi awal; struktur dan teknologi dapat dikembangkan sesuai kebutuhan

## Tujuan proyek

- Membuat cadangan data anggota dalam format digital.
- Memudahkan pencarian dan pengecekan data anggota.
- Mengurangi risiko kehilangan data akibat kerusakan catatan fisik.
- Menyediakan dasar pengembangan sistem pengelolaan anggota yang terstruktur.
- Meningkatkan keamanan dan ketersediaan data melalui backup berkala.

## Struktur folder yang direkomendasikan

``` 
data/
├── README.md            # Dokumentasi proyek
├── index.html           # Halaman utama website
├── css-styling/         # File CSS
│  └─ styling.css
├── js-machine/          # File Javascript
│   └─ machine.js
├── foto-anggota/       # Tempat menyimpan seluruh foto
├── assets/
```

## Bahasa dan teknologi

Teknologi yang digunakan disesuaikan dengan implementasi aplikasi yang tersedia. Bahasa pemrogrman yang digunakan adalah:

- **HTML** — struktur halaman dan konten.
- **CSS** — tampilan dan tata letak.
- **JavaScript** — interaksi, pencarian, validasi, dan link menuju database anggota.

Apabila proyek dikembangkan menjadi aplikasi server-side, teknologi backend dan basis data dapat ditambahkan kemudian dan wajib dicantumkan dalam dokumen ini beserta cara penempatannya.

## Cara penggunaan

Untuk menjalankan website statis, buka `index.html` melalui browser. Penggunaan server lokal juga disarankan pada pengembangan lanjutan.

## CRUD database

- Website terhubung dengan spreadsheets data anggota pada drive Ilakum.
- Pengisian kolom Nama Anggota tidak boleh terdapat karakter ` ' `.
  Contoh:
  Sa'ad     # Tidak
  Saad      # Ya

## Pengelolaan data dan keamanan

- Gunakan identitas yang jelas untuk membedakan setiap anggota.
- Hindari menyimpan kata sandi, nomor identitas sensitif, atau informasi rahasia pada data yang dapat diakses publik.
- Batasi akses ke folder atau website yang berisi data pribadi.
- Sesuaikan pengelolaan data dengan kebijakan privasi dan peraturan yang berlaku.

## Hak cipta

Hak cipta atas proyek ini tetap berada pada Ilaikum Magazine. Seluruh kode, dokumentasi, dan desain yang dibuat secara khusus untuk proyek ini dilindungi sesuai ketentuan yang berlaku.

Penggunaan, penyalinan, perubahan, distribusi, atau publikasi proyek harus memperoleh izin dari pemilik hak cipta, kecuali jika lisensi penggunaan berbeda kemudian dinyatakan secara eksplisit.

© 2026 Ilaikum Magazine. All rights reserved.
