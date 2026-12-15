# STANDAR DESAIN DAN OUTPUT
## Berdasarkan contoh yang diunggah ke folder CONTOH LULUS

**Status:** Draf standar hasil observasi contoh.  
**Sumber:** EbookHTML.html, CoverHalaman.webp, SampulProduk.webp, dan METADATA.txt.

## 1. Identitas penerbit
- Nama: **IdeBisnisPro**
- Tagline: **ECOSYSTEM & EDUKASI**
- Pertahankan logo roket biru dan wordmark resmi sesuai aset pengguna.
- Identitas penerbit konsisten; warna aksen boleh menyesuaikan topik.

## 2. Karakter desain halaman isi
Contoh HTML memperlihatkan:
- Latar halaman putih, area kerja bersih, dan batas halaman editorial jelas.
- Judul halaman navy dengan sans-serif tebal.
- Teks isi serif (Georgia/Times New Roman) dengan paragraf rata kiri-kanan.
- Kicker/label bagian kecil dengan huruf kapital dan tracking renggang.
- Garis aksen pendek sebagai pemisah judul dan isi.
- Kotak catatan berlatar lembut dengan aksen garis di sisi kiri.
- Tabel sederhana dengan border tipis, header berwarna lembut, dan label jelas.
- Daftar isi menggunakan tautan internal.
- Footer memuat identitas IdeBisnisPro dan nomor halaman.

Nilai CSS yang teramati (referensi, bukan angka wajib):
- Navy #1d3551; biru #315b83; teks #293847; muted #617181.
- Aksen mawar #a85f75 adalah aksen khusus contoh ini, bukan warna wajib semua ebook.
- Body contoh menggunakan Georgia/Times New Roman 16px/1.58 pada layar.
- Heading halaman menggunakan Arial tebal sekitar 28px pada layar.
- Paragraf isi sekitar 15px dengan line-height sekitar 1.55 pada layar.
Gunakan nilai setara yang nyaman dibaca; jangan menyalin angka secara buta.

## 3. Struktur dan pagination
- HTML menggunakan main, section, heading, paragraf, daftar, tautan, tabel, dan gambar.
- Satu halaman editorial dibungkus dalam section dengan kelas page.
- Hierarki heading dan pemisahan halaman konsisten.
- Daftar isi menaut ke bagian yang sesuai.
- Contoh memiliki 27 elemen section.page; metadata menyebut 27 halaman editorial, yaitu 25 halaman kerangka awal + 2 halaman tambahan (pustaka dan biografi).
- Jumlah section HTML bukan bukti jumlah halaman PDF.

## 4. Worksheet dan tabel
- Worksheet diberi judul dan konteks penggunaan.
- Kolom/label jelas dan ruang pengisian proporsional.
- Tabel tidak boleh terlalu padat, terpotong, atau bertumpuk.
- Periksa pada layar desktop dan ponsel.
- Contoh hanya menunjukkan tabel/formulir sederhana; standar worksheet kompleks atau interaktif belum dapat disimpulkan.

## 5. Cover halaman buku
File: CoverHalaman.webp.
- Format vertikal dengan komposisi minimalis/editorial.
- Identitas IdeBisnisPro dan tagline di area atas.
- Ilustrasi utama relevan dengan topik.
- Judul besar dan hierarkis; subjudul berada di bawahnya.
- Ruang kosong digunakan untuk menjaga fokus dan keterbacaan.
- Palet warna mengikuti tema produk.
- Periksa judul/subjudul agar tidak terpotong, bertumpuk, atau melewati batas.

## 6. Sampul etalase/marketplace
File: SampulProduk.webp.
- Format vertikal dan lebih promosi daripada cover halaman buku.
- Logo dan tagline di area atas.
- Judul utama sangat menonjol; subjudul menjelaskan produk.
- Manfaat/fitur utama tampil sebagai poin visual ringkas.
- Visual produk/mockup menjadi fokus.
- Bagian bawah memuat identitas penerbit/tim dan slogan.
- Pastikan teks tetap terbaca pada ukuran thumbnail; hindari terlalu banyak teks.

## 7. Output dan batas bukti
Kebijakan produksi tetap mengikuti Master Prompt:
1. EBOOK.html — digital murni, semantik, responsif, ramah pembaca layar/Text-to-Audio.
2. Tidak membuat EBOOK_PRINT.html; output HTML hanya satu file digital.
3. COVER.webp — cover halaman buku terpisah; format WEBP wajib.
4. SAMPUL_PRODUK.webp — aset etalase terpisah jika diminta/dibuat; format WEBP wajib.
5. METADATA.txt, LAPORAN_IBES.txt, dan README.md.

**Batas bukti:** folder contoh tidak memuat EBOOK_PRINT.html meskipun metadata menyebut format tersebut. Karena itu contoh ini tidak membuktikan tampilan/fitur HTML cetak. Kebijakan satu HTML digital ditetapkan oleh Master Prompt yang telah diperbarui; contoh hanya menjadi bukti untuk HTML yang tersedia.

## 8. Struktur folder produksi
```
YYYY-MM-DD_Judul-Ebook/
├── EBOOK.html
├── COVER.webp
├── SAMPUL_PRODUK.webp (jika ada)
├── METADATA.txt
├── LAPORAN_IBES.txt
├── README.md
└── assets/ (jika diperlukan)
```

## 9. Pemeriksaan akhir
- Logo/tagline benar.
- Judul/subjudul tidak terpotong.
- Tipografi, hierarki, dan footer konsisten.
- Isi nyaman dibaca.
- Worksheet/tabel mudah digunakan dan tidak terpotong.
- Daftar isi/tautan internal berfungsi.
- Cover halaman dan sampul etalase tidak tertukar.
- Path aset gambar valid.
- EBOOK.html tersedia dan diuji untuk pembacaan digital.
- Metadata/laporan sesuai file aktual.
- Hal yang tidak dapat diuji diberi status BELUM TERVERIFIKASI.

**Catatan:** Ini baseline dari satu contoh. Revisi standar hanya dilakukan berdasarkan contoh tambahan atau instruksi eksplisit pengguna.


## 10. Standar produksi gambar ebook (aturan terbaru)

### 10.1 Jenis aset dan rasio
| Jenis aset | Gaya | Rasio aspek |
|---|---|---:|
| Cover halaman buku | 2D berwarna | 3:4 |
| Mockup sampul buku | 3D mockup | 4:3 |
| Gambar artikel di dalam ebook | Ilustrasi 3D | 4:3 |

Rasio di atas adalah lebar:tinggi. Jangan menukar rasio antarjenis gambar.

### 10.2 Format file wajib
- Semua gambar final wajib WEBP: cover, mockup buku, gambar artikel, dan ilustrasi tambahan.
- PNG, JPG/JPEG, dan SVG tidak digunakan sebagai format file gambar final.
- Jika gambar dibuat dalam format lain, konversikan ke WEBP sebelum dimasukkan ke repositori.
- Verifikasi format file sebenarnya; jangan sekadar mengganti ekstensi nama file.
- Pastikan ukuran file efisien dan kualitas visual tetap baik.

### 10.3 Gambar artikel
- Tambahkan gambar baru pada artikel/bab bila gambar membantu pembaca memahami konsep, proses, objek, contoh, atau studi kasus.
- Gambar artikel memakai gaya 3D dengan rasio 4:3 dan format WEBP.
- Letakkan dekat dengan materi yang dijelaskan, bukan dikumpulkan tanpa konteks.
- Setiap gambar harus relevan dan memiliki fungsi edukatif.
- Beri alt text yang menjelaskan isi visual.
- Jangan menggantikan uraian penting dengan gambar saja.
- Catat file dan lokasi penempatan gambar di daftar aset/README proyek.

### 10.4 Pemeriksaan aset visual
Periksa kesesuaian jenis, gaya, rasio, format WEBP, komposisi, keterbacaan teks, relevansi, kualitas, ukuran file, alt text, dan path pada EBOOK.html. Tandai BELUM TERVERIFIKASI jika belum benar-benar diperiksa.
