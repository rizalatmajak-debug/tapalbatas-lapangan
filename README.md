# TapalBatas Lapangan

TapalBatas Lapangan adalah aplikasi web untuk petugas pendamping pemasangan patok tanda batas. Fungsinya:

- memotret tiap patok;
- mencatat koordinatnya;
- mengekspor semuanya menjadi **PDF Lampiran Dokumentasi Pemasangan Tanda Batas**.

Seluruh aplikasi ada dalam satu berkas HTML. Tidak perlu server. Setelah dibuka sekali, aplikasi tetap bisa dipakai tanpa sinyal.

## Fitur

- Satu pekerjaan untuk satu bidang. Isinya data pemohon, lokasi, petugas, dan pemilik tanah di keempat sisi.
- Titik T1…Tn, masing-masing dengan keterangan, jenis patok (Pasal 22 PMNA 3/1997), dan foto dari kamera HP.
- Koordinat bisa didapat dengan beberapa cara:
  - GPS ponsel;
  - otomatis dari lokasi yang tersimpan di foto (EXIF);
  - ditempel dari Google Maps (desimal atau DMS);
  - diketik manual.
- Stempel di foto berisi nomor titik, koordinat, akurasi, waktu, lokasi, dan "TapalBatas".
- Sketsa bidang beserta perkiraan luas dan keliling. Hasilnya **perkiraan, bukan hasil ukur resmi**.
- Isi PDF A4:
  - data pemohon;
  - tabel titik;
  - sketsa dengan jarak antartitik;
  - foto berstempel;
  - halaman pernyataan dan tanda tangan.
- Data tersimpan di browser perangkat (IndexedDB). Ada cadangan dan pemulihan lewat berkas JSON.

## Memasang di GitHub Pages

1. Buat repositori baru di GitHub, misalnya `tapalbatas-lapangan`. Pilih **Public** (GitHub Pages gratis hanya untuk repositori publik).
2. Unggah semua berkas di folder ini: `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `icon-192.png`, `icon-512.png`, `.nojekyll`, `README.md`. Caranya **Add file → Upload files**, lalu **Commit**.
3. Buka **Settings → Pages**. Di bagian Source pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu 1–2 menit. Aplikasi bisa dibuka di `https://<username>.github.io/tapalbatas-lapangan/`.
5. Di HP, buka alamat itu dengan Chrome, lalu pilih menu **⋮ → Tambahkan ke layar utama**. Aplikasi akan muncul seperti aplikasi biasa.

Saat pertama menekan **Ambil GPS**, izinkan akses lokasi. GPS hanya berfungsi lewat alamat `https://`.

## Penting

- Data **hanya ada di HP tempat data dimasukkan**. Tekan **Cadangkan** setelah setiap pekerjaan. Kalau cache browser dihapus, data ikut hilang.
- Akurasi GPS ponsel umumnya 3–10 m, jadi sketsa dan luas di aplikasi ini hanya perkiraan.
- PDF ini adalah dokumentasi pendampingan dari usaha swasta, **bukan dokumen resmi Kementerian ATR/BPN**. Surat Pernyataan Pemasangan Tanda Batas tetap dibuat dengan format Lampiran I Permen ATR/BPN 16/2021. Pengukuran resmi dilakukan oleh Kantor Pertanahan.

Kontak: WA 0858-7991-9910
