# SIMDESA Bantarsari V2 — Portal Publik (Mode Simulasi)

## Modul
- Beranda portal publik dan akses cepat.
- Permohonan surat digital simulasi dengan kode pelacakan.
- Informasi APBDes ilustratif (jelas ditandai sebagai contoh).
- Jadwal ronda yang dapat ditambahkan dan dihapus.
- Informasi program bansos dengan prinsip perlindungan data pribadi.
- Pelacakan status permohonan pada browser yang sama.

## Menjalankan
Buka `index.html` di browser atau unggah file ke GitHub Pages.

## Publikasi melalui GitHub Pages
1. Buat repository baru di GitHub.
2. Unggah `index.html` dan `README.md` ke branch `main`.
3. Masuk ke **Settings → Pages**.
4. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
5. Tunggu proses publikasi dan buka URL GitHub Pages yang diberikan GitHub.

## Batasan simulasi
- Tidak ada server atau database pusat.
- Data surat dan ronda disimpan di localStorage browser/perangkat yang sama.
- Data tidak tersinkron antarwarga/perangkat.
- Permohonan tidak benar-benar dikirim ke kantor desa.
- APBDes yang tampil adalah angka ilustrasi, bukan APBDes resmi.
- Tidak ada daftar nama penerima bansos yang dipublikasikan.

## Sebelum dipakai operasional
Bangun backend privat dengan autentikasi, otorisasi berbasis peran, database aman, enkripsi, audit log, backup, validasi input, dan kebijakan retensi data. Data bansos dan dokumen kependudukan harus dibatasi hanya untuk petugas berwenang. Informasi anggaran publik harus menggunakan dokumen resmi yang telah diverifikasi dan disetujui.
