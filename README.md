# Demo SIAKAD STAI Al-Musdariyah Cimahi

Demo presentasi dengan tema kuning dan lambang kampus. Pengunjung dapat memilih peran dan mencoba alur akademik langsung dari browser. Semua data dan akun di demo ini fiktif.

## Coba sebelum publikasi

Ekstrak ZIP, lalu buka `index.html` dengan Chrome atau Edge. Klik **Masuk ke demo** setelah memilih peran. Untuk berganti akun, buka profil di kanan atas dan pilih **Ganti peran demo**. Memuat ulang halaman mengembalikan data awal.

## Publikasi melalui GitHub Pages

1. Masuk ke GitHub dan buat repositori baru berstatus **Public**, misalnya `siakad-stai-al-musdariyah-demo`.
2. Unggah `index.html` ke tingkat teratas repositori dan commit ke cabang `main`. Sertakan `README.md` serta `.nojekyll` jika memakai Git atau bisa memilih berkas tersebut dari perangkat Anda.
3. Di repositori buka **Settings > Pages**. Pada **Build and deployment**, pilih **Deploy from a branch**.
4. Pilih cabang `main` dan folder `/(root)`, lalu klik **Save**.
5. Setelah publikasi selesai, buka URL yang ditampilkan pada halaman pengaturan Pages. Uji dari jendela privat, lalu gunakan tautan itu saat presentasi. Format standar URL adalah `https://username.github.io/siakad-stai-al-musdariyah-demo/`.

Untuk proyek GitHub Pages, letakkan `index.html` tepat di tingkat teratas cabang yang dipilih. Paket ini sudah berisi portal lengkap dalam satu berkas HTML.

## Alur yang bisa ditampilkan

| Peran | Contoh alur |
|---|---|
| Super Admin | Ringkasan, Data Master, dan Ceklis Pengumpulan Soal |
| Ketua Prodi PAI atau HES | Dashboard dan Progres Input Nilai sesuai prodi |
| Dosen atau Dosen PA | Jadwal, BAP, presensi, dan tinjauan KRS |
| Mahasiswa PAI atau HES | KRS, KHS dan Transkrip, kartu UAS, dan EDOM |
| Peran lain | PMB, keuangan, praktikum, penjaminan mutu, alumni, dan pelaporan |

Demo mereset data ketika halaman dimuat ulang. Pengunjung lain memiliki sesi simulasi sendiri. Integrasi Google Workspace dan data kampus digunakan pada paket operasional terpisah. Gunakan berkas, nama, NIM, dan nilai fiktif untuk presentasi.

[Dokumentasi konfigurasi GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
