# Ujian Buang Latar — T1

Build diuji: laman terbitan v3.0-alfa20.0.1, Chromium pada komputer meja, 24 Disember 2026.
Semua imej ialah ilustrasi vektor sintetik yang saya lukis sendiri dan render sebagai PNG 1024 × 768. Tiada foto manusia sebenar, maklumat peribadi atau imej berlesen digunakan.

## Tetapan dan cara uji

Pilih satu imej, pilih mod yang disenaraikan di bawah, kekalkan tetapan lalai yang lain, kemudian tekan Proses & simpan. Saya periksa setiap PNG hasil dengan latar lutsinar pada viewer. Tiada sapuan berus dibuat. Untuk produk, editor berus dibuka dan ditutup tanpa perubahan kerana terdapat beberapa kawasan latar besar yang tertinggal.

Masa ialah anggaran dari klik proses sehingga status Siap!, termasuk sedikit latensi automasi. Kes pertama selesai sebelum had 30 saat, tetapi masa tepatnya tidak direkod kerana saya menunggu label status yang salah.

## Keputusan

| # | Fixture | Mod | Subjek dikenal | Masa | Saiz asal → hasil | Sapuan pembaikan | Pemerhatian pada hasil awal |
|---:|---|---|---|---:|---:|---:|---|
| 1 | Person, wall | AI | Ya | <30 s, tepat tidak direkod | 28.3 → 47.5 KB | 0 | Orang kekal. Sedikit halo di tepi dan bayang lantai tertinggal. |
| 2 | Person, busy background | AI | Separa | 5.3 s | 20.9 → 69.8 KB | 0 | Bentuk orang kekal, tetapi cebisan latar dan halo hijau kelihatan di sisi serta lengan. |
| 3 | Portrait, fine hair | AI | Tidak memadai | 5.2 s | 197.2 → 99.8 KB | 0 | Sebahagian besar badan hilang, satu tompok daun latar kekal, dan helai rambut bertepi kasar. |
| 4 | Dark subject, dark background | AI | Ya | 5.0 s | 173.7 → 122.9 KB | 0 | Kucing kekal. Bayang lantai tertinggal dan ada celah kecil di tepi telinga. |
| 5 | Product on table | AI | Separa | 4.6 s | 41.4 → 167.0 KB | 0 | Botol kekal, tetapi bingkai tingkap dan panel kabinet latar masih kelihatan bersama artifak merah. |
| 6 | Cat on grass | AI | Ya | 7.5 s | 48.5 → 105.4 KB | 0 | Kucing kekal. Matahari dan bayang tanah turut kekal; ada pinggir hijau nipis. |
| 7 | Motorcycle in garage | AI | Separa | 16.7 s | 57.4 → 129.2 KB | 0 | Motosikal kekal. Bayang lantai besar masih ada dan sebahagian kawasan roda mengandungi latar. |
| 8 | Blue ink signature on ruled paper | Dokumen | Separa | 8.2 s | 25.2 → 47.2 KB | 0 | Tandatangan kekal, tetapi garisan kertas dan kawasan meja masih kelihatan. |
| 9 | Red stamp on shaded document | Dokumen | Separa | 9.0 s | 367.7 → 423.2 KB | 0 | Cop kekal. Meja, bayang halaman dan beberapa garisan dokumen turut kekal. |
| 10 | Flat color abstract logo | Warna latar rata | Ya | 6.1 s | 23.9 → 41.9 KB | 0 | Latar putih dibuang dengan kemas dan bentuk logo kekal. |
| 11 | Skewed document photo | Dokumen | Tidak memadai | 16.4 s | 325.0 → 480.0 KB | 0 | Kawasan kertas menjadi lutsinar, tetapi meja di luar halaman kekal. Garisan dokumen juga kekal. |
| 12 | Multiple subjects | AI | Ya, tiga-tiganya | 9.6 s | 42.2 → 115.7 KB | 0 | Ketiga-tiga subjek kekal. Ada cebisan kecil dan halo warna di tepi. |

## Dapatan yang boleh diulang

- Mod Dokumen pada gambar helaian di atas meja: ruang kertas putih dibuang, tetapi meja di luar halaman kekal. Garisan kertas dan teks berwarna turut dikekalkan bersama tandatangan atau cop.
- Mod AI pada lukisan yang rumit: beberapa artifak latar kekal. Pada potret rambut, sebahagian badan hilang walaupun wajah dan rambut dipelihara.
- Mod Warna latar rata: logo geometri dengan latar putih rata keluar bersih pada tetapan lalai.
- Semua PNG hasil lebih besar daripada asal dalam sampel ini, walaupun sesetengah kawasan telah menjadi lutsinar. Ini hanya pemerhatian saiz fail pada ilustrasi vektor.

Had penilaian: ini set sintetik berilustrasi, bukan foto sebenar. Semakan kualiti dibuat secara visual tanpa perbandingan piksel kepada mask rujukan. Hasil ini tidak mengukur ketepatan pada foto dunia sebenar.
