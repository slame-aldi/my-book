# Proyek Ebook — Sabun Cuci Piring Cair

## Identitas proyek
- Judul: Peluang Bisnis Home Care: Meracik Produk Pembersih Rumah Tangga Laris — Sabun Cuci Piring Cair (Ekonomis & Kental)
- Subjudul: Panduan Lengkap dari Nol hingga Siap Jual: Rahasia Formula Kental, Kesat, & Hitungan Profit Usaha
- Penulis: Aldian Syahputra
- Penerbit: IdeBisnisPro
- Branch: main
- Target: 30 halaman editorial HTML, termasuk cover.
- Status: DRAFT PRODUKSI — naskah HTML 30 halaman, metadata, dan laporan IBES awal sudah tersimpan; aset gambar dan QA final belum selesai.

## Matriks pemetaan kerangka (30 halaman)
| Halaman | Isi wajib |
|---|---|
| 1 | Cover ebook |
| 2 | Hak cipta dan disclaimer keamanan |
| 3 | Kata pengantar dan daftar isi |
| 4 | Mengapa sabun cuci piring selalu dicari |
| 5 | Peta persaingan dan celah keuntungan |
| 6 | Segmen pasar |
| 7 | Peralatan produksi rumahan |
| 8 | K3 dan APD |
| 9 | Fungsi bahan baku: SLES, LABS/ABS, CAPB, NaCl, EDTA, BKC, asam sitrat, parfum, pewarna |
| 10 | Kualitas air |
| 11 | Belanja dan penyimpanan bahan |
| 12–14 | Formula ekonomis, takaran batch 5 L dan 20 L, prosedur, tips |
| 15–17 | Formula standar komersial, takaran batch 5 L dan 20 L, prosedur, tips |
| 18–19 | Formula premium, takaran batch 5 L dan 20 L, prosedur, tips |
| 20 | Kurva garam dan pengentalan |
| 21 | Troubleshooting |
| 22 | Quality control |
| 23 | Kemasan |
| 24 | Teknik pengemasan |
| 25 | Label |
| 26 | NIB, OSS, dan gambaran izin edar PKRT |
| 27 | Simulasi HPP tiga varian |
| 28 | Harga jual dan reseller |
| 29 | Pemasaran offline dan B2B |
| 30 | Pemasaran online dan rencana aksi 7 hari |

## Ketentuan teknis dan keselamatan yang dikunci
- BKC bersifat kationik dan tidak boleh diformulasikan sembarangan bersama surfaktan anionik seperti SLES/LAS; halaman bahan akan menjelaskan inkompatibilitas ini. BKC tidak dimasukkan ke formula anionik.
- LABSA/LABS bentuk asam memerlukan netralisasi terukur berdasarkan spesifikasi/acid value pemasok; tidak boleh memakai takaran alkali tebakan. Formula harus menyatakan grade bahan dan asumsi.
- pH 6–7 bukan bukti tunggal keamanan kulit. QC mencakup pH, penampilan, viskositas, daya bersih, stabilitas, dan pengujian lain yang relevan.
- Formula yang disajikan adalah prototipe pengembangan, bukan klaim telah tervalidasi, memiliki masa simpan, atau otomatis siap edar. Validasi laboratorium, stabilitas, kompatibilitas, mutu mikrobiologi/preservasi, dan kepatuhan regulasi tetap diperlukan.
- Takaran 5 L dan 20 L harus menjelaskan grade/kadar bahan, satuan, serta cara penyesuaian ke volume akhir; tidak menyamakan liter dengan kilogram tanpa data densitas.
- Klaim margin 60%–120% tidak akan disajikan sebagai jaminan. Angka bisnis diberi label simulasi dan dihitung dari asumsi yang transparan.

## Sumber awal yang telah ditelusuri
- OSS, KBLI 2025 20231 — Industri Bahan dan Produk Pembersih: https://oss.go.id/id/kbli/detail/bd87f1c4-a987-583e-9ca9-660a6f2a6d1b
- Permenkes 5 Tahun 2026 tentang Perbekalan Kesehatan (JDIH Kemenkes): https://jdih.kemkes.go.id/documents/peraturan-menteri-kesehatan-nomor-5-tahun-2026
- Lampiran Permenkes 5 Tahun 2026: https://jdih.kemkes.go.id/storage/documents/pdfs/2026permenkes005.pdf
- Novo Nordisk Pharmatech, BKC compatibility: https://novonordiskpharmatech.com/bkc-application/topical-formulations/
- Ashland dishwashing liquid formulation (technical formulation guidance; prototype, requires evaluation): https://pdfcoffee.com/home-care-brilliant-hand-dishwashing-liquid-formulation-z339-65g-901745-aug-18-vf-pdf-free.html
- Chem-On dishwash formulation guidance: https://www.chem-on.com.sg/dish-wash
- Harga pembanding pasar Desember 2026 akan diperlakukan sebagai snapshot, bukan harga tetap.

## Status output
- EBOOK.html: DRAFT TERBUAT — 30 section halaman; belum browser-QA final.
- COVER.webp: MENUNGGU PEMBUATAN GAMBAR.
- SAMPUL_PRODUK.webp: MENUNGGU PEMBUATAN GAMBAR.
- METADATA.txt: TERBUAT.
- LAPORAN_IBES.txt: TERBUAT — laporan audit awal; bukan kelulusan final.
- assets/: MENUNGGU GAMBAR ARTIKEL WEBP.

## Riwayat
- 2026-12-15: Audit pedoman repositori dan penguncian matriks 30 halaman.


## Pembaruan produksi 15 Desember 2026
- EBOOK.html dibuat dengan 30 section editorial mengikuti alokasi halaman pengguna.
- METADATA.txt dibuat.
- LAPORAN_IBES.txt dibuat sebagai laporan produksi dan audit awal.
- Perhitungan massa air pada batch formula dan HPP simulasi diperiksa ulang dan dikoreksi.
- Referensi resmi Permenkes 5/2026, OSS KBLI 2025, serta referensi teknis formulasi/kompatibilitas ditautkan di ebook.
- Gambar belum dibuat sesuai penundaan yang disepakati; tidak ada status Premium/Layak Jual.
- Browser QA, uji stabilitas, uji mikrobiologi/preservasi, uji kompatibilitas kemasan, dan verifikasi legalitas produk belum dilakukan.


## Revisi tata letak setelah pemeriksaan pengguna
- Footer seluruh halaman isi diperbaiki dengan layout flex kolom dan margin-top:auto agar terdorong ke dasar halaman, termasuk saat konten memanjang.
- Daftar sumber pustaka ditata ulang dengan kicker editorial, judul, garis aksen, pengantar, daftar referensi yang lebih mudah dibaca, dan tautan yang membungkus dengan aman.
- Profil penulis ditata ulang sebagai blok profil terpisah dengan hierarki judul dan aksen warna.
- Jumlah section halaman tetap 30; isi utama tidak diubah. Daftar pustaka dan profil penulis masih berada sebagai dua blok endmatter pada halaman terakhir, bukan dua halaman editorial tambahan.
- Struktur CSS dan HTML diperiksa ulang dari file yang tersimpan. Pemeriksaan render visual di browser desktop/mobile masih menunggu pemeriksaan pengguna.
