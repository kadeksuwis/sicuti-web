# SICUTI Web — Sistem Informasi Cuti Pegawai

Aplikasi web statis untuk pengelolaan administrasi cuti pegawai, pemantauan kuota cuti tahunan, dan pencetakan formulir surat izin cuti resmi tanpa memerlukan server backend (menggunakan `localStorage` browser).

## Fitur Utama
- **Dashboard Ringkasan**: Statistik pegawai, total pengajuan, status menunggu/disetujui, dan indikator sisa kuota cuti tahunan.
- **Manajemen Pengajuan Cuti**: Perhitungan hari kerja otomatis (Senin–Jumat), validasi sisa kuota cuti tahunan, serta aksi persetujuan/penolakan.
- **Manajemen Data Pegawai**: Tambah, edit, cari, dan hapus data pegawai beserta kuota cuti.
- **Pratinjau & Cetak Surat Cuti**: Format surat dinas siap cetak atau simpan ke PDF melalui fitur print browser.
- **Pengaturan Instansi**: Kustomisasi kop surat, kode klasifikasi nomor surat, dan pejabat penandatangan.

## Cara Menjalankan Lokal
Cukup buka file `index.html` langsung di browser (Google Chrome/Edge/Firefox) atau jalankan melalui ekstensi *Live Server* di Visual Studio Code.

## Deploy ke GitHub Pages
1. Buat repository baru bernama `sicuti-web` di GitHub (`https://github.com/kadeksuwis/sicuti-web`).
2. Unggah seluruh isi folder ini ke branch `main`.
3. Buka **Settings > Pages**, pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
4. Akses website di `https://kadeksuwis.github.io/sicuti-web/`.
