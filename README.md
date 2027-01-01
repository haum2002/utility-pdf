# SerbaKit

*(dahulu Utility PDF; nama repository dan alamat laman kekal `utility-pdf`)*

**Status: Beta** — ciri, keserasian dan terjemahan masih boleh berubah. Prerelease terkini: **v3.0-alfa20.0.7** (lihat [CHANGELOG.md](CHANGELOG.md)).

Koleksi **54 alat PDF dan utiliti** dalam satu fail HTML, direka untuk digunakan terus melalui pelayar tanpa pemasangan aplikasi.

🌐 **Laman web:** https://haum2002.github.io/utility-pdf/ · [Semua release](https://github.com/haum2002/utility-pdf/releases)

## Tentang projek

SerbaKit menghimpunkan alat pemprosesan PDF dan utiliti umum dalam satu aplikasi HTML. Antara muka menyediakan pemilih bahasa; terjemahan dan kandungan mungkin berbeza mengikut versi.

Kumpulan alat merangkumi:

- Tukar dokumen, imej, hamparan, persembahan dan fail PDF.
- Susun, gabung, pecah, potong, mampat dan baiki PDF.
- Tera air, anotasi, tandatangan, redaksi dan borang PDF.
- Urus metadata, kata laluan, hash dan privasi dokumen.
- Edit, mampat, ubah saiz, pangkas dan tingkatkan imej.
- Urus fail ZIP, audio, JSON, Base64, warna, kod QR, unit, nota dan papan putih.

Ciri dan keserasian bergantung pada pelayar serta peranti. Semak maklumat dalam aplikasi untuk mengetahui cara setiap alat mengendalikan fail.

## Penggunaan dalam talian dan luar talian

**Dalam talian:** buka [laman projek](https://haum2002.github.io/utility-pdf/) dan pilih alat. Sambungan diperlukan untuk melawati atau memuat turun laman.

**Luar talian:** muat turun fail HTML lengkap daripada [halaman Releases](https://github.com/haum2002/utility-pdf/releases), simpan pada peranti, kemudian buka dengan pelayar web. Aplikasi membenamkan kod dan pustaka yang diperlukan; alat yang tidak memerlukan perkhidmatan luaran boleh digunakan tanpa internet selepas dimuat turun.

Tidak semua alat atau ciri semestinya berfungsi dalam setiap persekitaran luar talian. Kamera, perkongsian fail, pekerja latar dan pembukaan fail setempat berbeza mengikut sistem operasi serta pelayar. Pratonton dalam aplikasi sembang/e-mel atau aplikasi fail mungkin menyekat skrip; buka fail terus dalam pelayar yang disokong. Penggunaan luar talian atau pemprosesan setempat bukan jaminan keselamatan mutlak.

## Penerbitan ke GitHub Pages

Laman web ialah fail `index.html` pada branch `main`. Setiap kali `index.html` dikemas kini (commit atau muat naik ke `main`), workflow **Terbitkan ke GitHub Pages** menerbitkannya secara automatik dalam lebih kurang satu minit. Semak status di tab **Actions**; workflow ini juga boleh dijalankan sendiri melalui **Actions → Terbitkan ke GitHub Pages → Run workflow**.

Workflow **Semakan laman** berjalan setiap Isnin: ia membuka laman yang diterbitkan dan memastikan fail masih lengkap serta tidak memuat skrip dari luar. Jika semakan gagal, GitHub menghantar e-mel kepada pemilik repository.

Release di GitHub digunakan untuk fail muat turun luar talian. Workflow **Buat release** berjalan sendiri apabila `APP_VERSION` dalam `index.html` berubah: ia membuat tag dan release baharu dengan catatan versi itu daripada CHANGELOG.md, serta melampirkan `index.html`. Release lama tidak ditimpa.

## Menukar model buang latar

Model berada **di dalam** `index.html`, jadi aplikasi kekal satu fail. Dalam kod, cari `MODEL BUANG LATAR`: teks panjang di bawah nota itu ialah fail `.onnx` yang dimampatkan (gzip) dan ditulis sebagai base64.

Untuk menukarnya tanpa menulis kod:

1. Buka [halaman muat naik](https://github.com/haum2002/utility-pdf/upload/main), pilih fail `.onnx` anda, kemudian tekan **Commit changes**.
2. Robot (workflow **Pasang model**) menyemak model, memasukkannya ke dalam `index.html`, memadam fail `.onnx` itu, menaikkan versi dan menerbitkannya. Lihat tab **Actions**: ✅ berjaya, ❌ ditolak bersama sebabnya (aplikasi tidak berubah).

**Cuba dahulu:** namakan fail bermula dengan `cuba` (contoh `cuba_model.onnx`). Tiada apa-apa diterbitkan; muat turun `SerbaKit-cuba.html` di bahagian **Artifacts** pada larian itu dan buka dalam pelayar.

**Kembali ke model lama:** muat naik semula fail `.onnx` lama.

Syarat: satu fail `.onnx` sahaja setiap kali (maksimum 25 MB melalui laman GitHub), input `[1, 3, N, N]` (generasi pertama) atau `[1, 6, N, N]` (NOVA-Vision 2), output pertama alfa `[1, 1, N, N]`. Robot turut menguji model pada bentuk mudah; model yang tidak memotong dengan betul ditolak. Kredit dalam aplikasi menyebut NOVA-Vision; jika menggunakan model orang lain, semak lesennya dan kemas kini kredit.

## Melatih model sendiri

Model buang latar dilatih daripada kosong menggunakan buku nota Google Colab. NOVA-Vision 2 (generasi kedua) berada di [`latihan/latih_nova_vision2.ipynb`](latihan/latih_nova_vision2.ipynb): [buka di Colab](https://colab.research.google.com/github/haum2002/utility-pdf/blob/main/latihan/latih_nova_vision2.ipynb) dan ikut arahan di bahagian atasnya. Selepas latihan, muat naik fail `nova_vision2_….onnx` seperti di bahagian **Menukar model buang latar** di atas. Editor **Kemas dengan berus** kemudian memaparkan butang **Ketik: simpan** dan **Ketik: buang**.

## Mendapatkan kod sumber

Pilih **Code → Download ZIP**, atau klon repository:

```bash
git clone https://github.com/haum2002/utility-pdf.git
```

Fail `index.html` dalam branch `main` ialah versi yang sama dengan laman web yang diterbitkan. Versi lama boleh didapati daripada [halaman Releases](https://github.com/haum2002/utility-pdf/releases).

## Privasi

Alat yang melaksanakan pemprosesan setempat mengendalikan fail pada peranti dan tidak menghantarnya ke pelayan sebagai sebahagian daripada proses itu. Perkara ini tidak semestinya terpakai kepada setiap alat atau perkhidmatan luaran. Semak maklumat dalam aplikasi dan jangan masukkan maklumat sulit sehingga anda memahami cara alat berkenaan berfungsi.

Alat ini di bangun sepenuhnya menggunakan **agent** dari cloude. Privasi dan keselamatan maklumat sulit sepenuhnya di tangan anda. Saya tidak akan bertanggung jawab atas semua kerosakkan dan kebocoran maklumat.

## Nota pembangun

Projek ini masih **beta**. Kandungan serta tingkah laku alat mungkin belum lengkap atau konsisten pada semua peranti dan pelayar.

Menurut maklumat yang diberikan oleh pemilik repository, kod sumber aplikasi ini dihasilkan sepenuhnya oleh AI agent tanpa penulisan kod oleh manusia. Kenyataan ini ialah atribusi projek; ia bukan pengesahan bebas terhadap sejarah setiap fail atau pustaka pihak ketiga yang dibenamkan.

## Hak cipta dan penggunaan

Copyright © 2026 haum2002. Hak cipta terpelihara.

Kecuali jika dinyatakan sebaliknya dalam fail atau notis tertentu, kandungan dan kod dalam repository ini dimiliki oleh pemilik repository. Repository ini tidak memberikan lesen terbuka atau kebenaran untuk menyalin, mengubah suai, mengedarkan semula, menerbitkan semula atau menggunakan kod bagi tujuan lain. Dapatkan kebenaran bertulis daripada pemilik sebelum penggunaan sedemikian. Notis ini tidak mengubah hak yang mungkin diberikan oleh lesen pihak ketiga yang disertakan dalam projek.

Aplikasi ini membenamkan komponen sumber terbuka (pdf.js, pdf-lib, SheetJS, mammoth.js, jsQR, QR Code Generator for JavaScript, lamejs, ONNX Runtime Web, fon Source Sans 3 dan ikon Lucide) serta model buang latar NOVA-Vision milik projek ini. Komponen itu kekal di bawah lesen masing-masing. Senarai lengkap dan teks lesen ada dalam [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md), dan dipaparkan ringkas di bahagian bawah aplikasi (**Kredit dan lesen**).

Jangan buang atau ubah notis hak cipta dan atribusi sedia ada apabila mendapat kebenaran menggunakan atau mengedarkan bahan projek.

## Sumbangan

Cadangan penambahbaikan dan laporan masalah boleh dihantar melalui [Issues](https://github.com/haum2002/utility-pdf/issues) atau [Pull Requests](https://github.com/haum2002/utility-pdf/pulls). Bincangkan syarat sumbangan dengan pemilik sebelum menghantar perubahan yang ingin dilesenkan secara berbeza.
