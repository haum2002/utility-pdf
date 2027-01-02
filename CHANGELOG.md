# Catatan perubahan

## 3.0-alfa20.0.9 (2 Januari 2027)

### Model buang latar diganti
- Model: nova_vision2_v2a_penuh_k256.onnx (NOVA-Vision 2, input 512×512, 11.3 MB).

## 3.0-alfa20.0.8 (2 Januari 2027)

### Latihan NOVA-Vision 2 tahan terputus
- Kemajuan kini disimpan ke Google Drive setiap **10 minit** (sebelum ini 30 minit), bergilir dalam dua fail supaya sesi yang mati semasa menyimpan tidak merosakkan simpanan. Saiz setiap simpanan turun daripada ±90 MB kepada ±22 MB.
- Latihan yang terhenti kerana ralat turut disimpan. Fail `status_….txt` di Drive menunjukkan keadaan latihan dan boleh dibuka dari telefon.
- Di akhir, buku nota menunggu semua fail sampai ke Drive sebelum memberitahu bahawa tab boleh ditutup.
- Langkah yang menghasilkan nombor rosak (NaN) dilangkau tanpa merosakkan model, dan pemuat gambar yang tersangkut dimulakan semula.
- Latihan yang dimulakan dengan buku nota versi lama boleh disambung dengan versi baharu, dan sebaliknya.

**Ujian:** pada komputer tanpa GPU dengan data kecil: latihan dimatikan secara paksa di tengah jalan lalu disambung seperti pada mesin baharu; simpanan versi lama disambung; ralat, hentian, nombor rosak, kegagalan Drive dan pemuat tersangkut disengajakan. Belum diuji pada Colab sebenar dengan GPU.

## 3.0-alfa20.0.7 (1 Januari 2027)

### Sedia untuk NOVA-Vision 2
- Aplikasi kini menerima model buang latar generasi kedua (6 saluran). Model yang sedia ada kekal berfungsi sama seperti sebelum ini.
- Dengan model baharu, **Kemas dengan berus** mendapat butang **Ketik: simpan** dan **Ketik: buang**: ketik sekali pada benda, potongan dikira semula. **Buat asal** dan **Batal** turut berfungsi.
- Model baharu juga membetulkan warna latar yang melekat di tepi, dan memproses objek kecil sekali lagi dalam paparan zum.
- Robot **Pasang model** menerima model 6 saluran dan menolak model yang tidak dapat memotong bentuk mudah.

**Penting:** model yang dibenamkan masih NOVA-Vision 1 sehingga model generasi kedua siap dilatih.

**Ujian:** hasil model sedia ada sama tepat dengan 3.0-alfa20.0.6 pada 8 gambar dan editor berus; laluan model baharu diuji dengan model ujian yang mudah (petunjuk, buat asal, batal, dokumen, telefon) tanpa ralat, dan rangkaian sebenar (belum dilatih) dijalankan dalam aplikasi. Kualiti model sebenar akan disemak selepas latihan siap.

## 3.0-alfa20.0.6 (1 Januari 2027)

### Buku latihan NOVA-Vision 2
- Buku nota Colab baharu [`latihan/latih_nova_vision2.ipynb`](latihan/latih_nova_vision2.ipynb) untuk melatih model buang latar generasi kedua dari kosong di komputer awan Google.
- Seni bina sendiri dengan pemberat 256 keadaan. Selain memotong objek, model belajar mengenal bayang, pantulan, kaca, kekaburan, bentuk 3D dan jenis benda, serta menerima petunjuk "simpan" dan "buang" daripada pengguna.
- Model guru terbuka hanya digunakan semasa latihan; ia tidak masuk ke dalam aplikasi.
- Latihan boleh disambung jika terputus, dan menunjukkan perbandingan dengan model latihan pertama anda jika ada dalam Google Drive.

**Penting:** aplikasi masih menggunakan NOVA-Vision 1. Sokongan untuk model baharu akan datang dalam versi seterusnya.

**Ujian:** semua sel buku nota dijalankan dari mula hingga akhir pada data kecil, termasuk dengan nombor separuh ketepatan seperti di GPU; belum diuji pada GPU sebenar.

## 3.0-alfa20.0.5 (29 Disember 2026)

### Buang latar: tepi lebih kemas
- Penapis tepi kini mengikut **warna**, bukan terang dan gelap sahaja: sisa latar di tepi rambut, jari dan lengan berkurang.
- Apabila objek kecil dalam gambar, ia diproses sekali lagi dalam paparan zum supaya tepinya lebih tajam.
- Menggerakkan peluncur "longgar ke ketat" jauh lebih pantas (simulasi peranti perlahan: kira-kira 3 saat → 1.2 saat).

### Menukar model sendiri
- Muat naik fail `.onnx` ke repository dan robot GitHub (workflow **Pasang model**) memasukkannya ke dalam `index.html`, memadam fail itu, menaikkan versi dan menerbitkannya. Aplikasi kekal satu fail.
- Fail bernama `cuba…onnx` hanya menghasilkan fail ujian; tiada yang diterbitkan.
- Nota `MODEL BUANG LATAR` dalam `index.html` menunjukkan di mana model berada.

**Ujian:** 8 gambar diproses 3 kali dengan hasil yang sama setiap kali; berbanding rujukan (IS-Net, model yang jauh lebih besar), padanan sama atau lebih baik pada setiap gambar yang ada rujukan (gambar orang: 96.6% → 97.8%); mod Dokumen, Warna latar rata, AI tanpa "buang halo" dan Tampal pada sijil 3 kali; kes pinggiran 2 kali; 55 alat dibuka tanpa ralat.

**Had:** pratonton pertama sedikit lebih lambat pada peranti perlahan (kira-kira 0.5–1.5 saat tambahan). Objek bukan utama masih boleh turut dibuang.

| Masalah | Pembaikan | Cari dalam index.html |
|---|---|---|
| Tepi masih berbulu atau kabur | Penapis berpandu berwarna | `guided` |
| Jari dan lengan kabur pada objek kecil | Larian kedua pada petak objek | `subjectBox`, `zoomRefine` |
| Peluncur lambat | Pekali penapis disimpan, purata petak dipercepat | `aiGf`, `boxMean` |
| Tukar model perlu bantuan | Robot memasukkan `.onnx` ke dalam aplikasi | `MODEL BUANG LATAR` |

## 3.0-alfa20.0.4 (28 Disember 2026)

### Buang latar dengan model NOVA-Vision
- Model AI baharu **NOVA-Vision** (dilatih dari kosong, pemberat 16 keadaan) menggantikan U²-Netp.
- Lengan, bahu dan objek utama lebih lengkap berbanding sebelum ini.
- Serpihan terapung, bayang halus dan lubang kecil dibersihkan secara automatik.
- "Buang halo warna latar pada tepi" kini juga berfungsi untuk mod AI.
- Penunjuk "Sedang memproses…" dalam kotak "Selepas" semasa AI bekerja.
- Aplikasi lebih kecil (15.1 MB → 11.9 MB) dan pratonton sedikit lebih laju (purata 2.2 → 1.8 saat pada mesin ujian).

### Lain-lain
- Kredit dalam aplikasi dan `THIRD-PARTY-NOTICES.md` dikemas kini (NOVA-Vision, ONNX Runtime Web).

**Ujian:** 8 gambar (orang, haiwan, kereta, makanan, pokok) diproses 3 kali dengan hasil yang sama setiap kali; kes pinggiran (PNG lut sinar, kelabu, 96×54, warna rata) 2 kali; mod Dokumen, Warna latar rata, AI tanpa "buang halo" dan Tampal pada sijil 3 kali; berus; 55 alat dibuka tanpa ralat.

**Had:** objek bukan utama (contohnya orang di sebelah kereta) boleh turut dibuang, dan objek kabur di latar depan mungkin tidak dikekalkan; pulihkan dengan "Kemas dengan berus". Gambar tanpa objek (satu warna) menjadi lut sinar sepenuhnya. Pada peranti perlahan (simulasi CPU 4x), pratonton mengambil kira-kira 6–8 saat.

| Masalah | Pembaikan | Cari dalam index.html |
|---|---|---|
| Latar tidak bersih, bahagian objek hilang | Model NOVA-Vision, dua larian (asal dan cermin) | `aiMask`, `aiRun` |
| Serpihan dan lubang kecil | Pembersihan topeng | `cleanMatte` |
| Tepi masih berwarna latar lama | Anggaran warna depan | `edgeColour`, `aiRemove` |
| Tiada tanda AI sedang bekerja | Penunjuk dalam kotak Selepas | `pv.busy`, `slow:` |

## 3.0-alfa20.0.3 (27 Disember 2026)

### Editor yang lebih luas dan mesra
Untuk Tandatangan PDF, Tambah teks & lakaran, Tera air, Potong halaman dan Isi borang:
- Alat berada dalam satu baris; yang tidak muat masuk ke "Lagi", jadi tiada label terpotong.
- Pilihan untuk objek atau mod lukis hanya muncul apabila perlu, dengan butang "✓ Selesai".
- Butang zum kecil dan terapung (telefon: satu butang muat halaman). Pada skrin mendatar, alat dipindahkan ke bar atas.
- Mesej ringkas dalam editor muncul di bahagian atas, tidak lagi menutup butang di bawah.
- Ruang halaman pada telefon: tegak 571px → 623px, mendatar 191px → 305px (diukur pada Tandatangan PDF).
- Potong halaman: seluruh halaman dan semua pemegang kelihatan walaupun skrin mendatar.

### Serlah teks
- Serlahan kini melekat pada teks: leret sebaris, ketik satu perkataan, atau tarik kotak merentasi beberapa baris.
- Warna lebih terang dan teks di bawahnya kekal tajam.

### Dibaiki
- Leretan mendatar dengan Serlah atau Tutup putih menghasilkan kotak setinggi sifar yang tidak kelihatan.
- Butang "Isi" untuk bentuk (segi, bulat) tidak berfungsi apabila ditekan.

### Lain-lain
- `latihan/`: buku nota Colab untuk melatih model buang latar yang baharu (belum digunakan dalam aplikasi).

**Ujian:** 55 alat dibuka tanpa ralat; Tambah teks & lakaran 5 kali berturut-turut (pen, serlah baris, serlah ketik, serlah kotak, bentuk berisi, tutup putih, teks, termasuk halaman berputar); Tandatangan 3 kali; Tera air (teks, jubin, cop, imej) dan Potong (seret, automatik) pada PDF 3 halaman termasuk halaman berputar dan melintang; pengesanan borang 16/16; isi dan simpan borang 8/8.

**Had:** takuk diuji secara emulasi, belum pada telefon sebenar. Potong automatik pada halaman imbasan berlatar kelabu hanya memotong sedikit.

| Masalah | Pembaikan | Cari dalam index.html |
|---|---|---|
| Bar alat sesak, label terpotong | Satu baris + "Lagi", bar konteks | `VW.shell`, `S.context` |
| Halaman kecil pada skrin mendatar | Alat ke bar atas, zum terapung | `.vw-land`, `S.zoomPill` |
| Serlahan tidak kelihatan | Melekat pada baris teks, saiz minimum | `snapHl`, `minSize` |

## 3.0-alfa20.0.2 (25 Disember 2026)

### Nama dan logo baharu: SerbaKit
- Nama, logo, ikon tab dan ikon skrin utama baharu. Alamat laman kekal sama, dan data yang disimpan pada peranti (tandatangan, nota, kadar, tema, bahasa) tidak terjejas.
- Fail release kini bernama `SerbaKit.<versi>.beta.html`.

### Paparan lebih bersih
- Ayat promosi dan ulangan "tidak dihantar ke mana-mana" dibuang daripada muka depan, pengepala, kaki halaman, kotak pilih fail dan halaman alat.
- Nota teknikal yang panjang dilipat di bawah "Maklumat lanjut". Amaran penting (contoh: redaksi, tandatangan visual) kekal kelihatan.

### Semua saiz skrin
- Telefon bertakuk atau berlubang kamera, tegak dan mendatar: pengepala, bar atas editor, helaian pilihan, ruang lukis penuh, paparan besar dan dialog tidak lagi berada di bawah takuk.
- Telefon sempit (280–340px): butang tema tidak lagi terkeluar skrin.
- Penukar unit: jadual muat pada skrin kecil dan butang "Salin" tidak lagi patah dua.
- Isi borang pada komputer: lajur kanan tidak lagi tersembunyi di bawah pengepala semasa digulung.

### Isi borang PDF
- Huruf besar dalam tajuk (contoh O, D) tidak lagi dikesan sebagai petak semak.
- Baris tajuk jadual tidak lagi ditawarkan untuk diisi; pasangan garisan tulis dan ruang selepas ":" dikesan lebih tepat.

### Lain-lain
- Memilih fail baharu kini membuang keputusan lama.
- Terjemahan Indonesia dibaiki.

**Ujian:** 55 alat dibuka tanpa ralat; tiada kandungan terkeluar skrin pada 280px dan 320px dalam 4 bahasa; emulasi takuk tegak dan mendatar; 42 borang ujian × 3 pusingan: 42/42; isi dan simpan 9/9 borang; 10 borang ujian bebas: 8 tepat, 1 turut menawarkan 4 petak bernombor, 1 (kandungan halaman mengiring) belum disokong.

**Had:** takuk diuji secara emulasi, belum pada telefon sebenar. Editor Tandatangan PDF akan disusun semula dalam versi akan datang.

| Masalah | Pembaikan | Cari dalam index.html |
|---|---|---|
| Kandungan di bawah takuk | Jarak selamat (safe area) | `safe-area-inset` |
| Butang terkeluar pada telefon sempit | Pilihan bahasa mengecil | `.langsel` |
| Nota terlalu panjang | Dilipat | `function tnote` |
| Huruf dikesan sebagai petak semak | Ujian bentuk huruf | `letterRuns`, `stem`, `squareOuter` |

## 3.0-alfa20.0.1 (24 Disember 2026)

### Isi borang PDF: ruang kosong dikesan dengan jauh lebih tepat
- Pengesan ditulis semula (`PdfX.detect.page`): garisan pudar, kotak bulat, petak aksara, petak semak kecil, bulatan pilihan, "( )" dan "[ ]", garisan titik, sel jadual, ruang selepas ":" serta imbasan senget dan berbintik.
- Huruf label tidak lagi dikira sebagai garisan.
- Teks isian kini duduk rapat di atas garisan (sebelum ini terapung 6–8 titik) dan mengikut kecondongan imbasan; petak aksara turut mengikut kecondongan.
- Tanda semak memenuhi petak kecil; petak semak lebih mudah diketik pada telefon.

**Ujian:** 42 fail borang ujian (vektor, Word, HTML dan imbasan senget hingga 1.4° dengan bintik), 3 pusingan berturut-turut: 42/42 lulus, 984/984 ruang dikesan tanpa ruang palsu (3.0-alfa20: 1/42 lulus, 260 ruang dan 3114 palsu). Isi dan simpan PDF diuji pada 20 borang dengan menyemak kedudukan dakwat pada PDF yang disimpan.

**Had:** borang ujian dijana sendiri, jadi borang sebenar mungkin berbeza. Imbasan yang sangat kabur, sangat senget atau bertulisan tangan boleh terlepas. Belum diuji pada telefon sebenar atau Safari.

### Lain-lain
- Footer dan mesej "alat belum dapat dimulakan" kini menunjukkan versi dan saiz fail yang betul.
- Aliran keluaran: setiap versi baharu mendapat tag dan release sendiri; release lama tidak ditimpa atau dipindahkan.

| Masalah | Pembaikan | Cari dalam index.html |
|---|---|---|
| Ruang tidak dikesan atau palsu | Pengesan ditulis semula | `PdfX.detect`, `wordMask`, `findLines` |
| Teks terapung, tidak ikut imbasan senget | Garis asas dan sudut kecondongan | `layoutOf`, `b.ang` |
| Petak semak sukar diketik | Kawasan ketik dibesarkan | `.fz-s.chk::after` |

## 3.0-alfa20 (22 Disember 2026)

### Buang latar imej dibina semula
- Punca hasil buruk: alat lama hanya memadam warna yang sama dengan sudut gambar (`bgRemove`).
- Cara AI (`aiRemove`): model U²-Net kecil dan ONNX Runtime ditanam dalam index.html (`ai-js`, `ai-mjs`, `ai-wasm`, `ai-model`). Fail membesar kira-kira 4 MB ke 15 MB.
- Cara Dokumen (`inkRemove`) untuk kertas berbayang; cara warna lama dikekalkan.
- Berus padam/pulih (`openTouchUp`) dan tampal pada sijil gambar atau PDF, termasuk berbilang halaman (`openPaste`, `savePdf`).
- CSP ditambah `'wasm-unsafe-eval'` sahaja; tiada akses rangkaian baharu.
- Had: model kecil kurang tepat pada rambut halus dan latar berselerak.


| Masalah | Punca | Pembaikan | Cari dalam index.html |
|---|---|---|---|
| Garis merah berkumpul pada jubin | Kelas `.just` tidak dibuang daripada jubin lama, jadi animasi bermain semula serentak | Dibuang daripada semua jubin dan selepas animasi tamat | `homeAfterShow` |
| Tiada ruang besar untuk tandatangan | Pad lukis kecil sahaja | Ruang lukis skrin penuh; butang Back hanya menutup ruang itu | `openFullPad`, `fullPadOpen` |
| Kolaj: imej rapat, sudut tidak sekata | Jarak lalai kecil; mod "muat penuh" membulatkan bingkai, bukan imej | Lalai jarak/jidar 48, sudut 24; bulatkan kawasan imej | `collageCell` |
| Kolaj: kedudukan tidak boleh dilaras | Tiada kawalan | Seret, zum dan tukar tempat | `Laraskan gambar`, `swap` |

Diuji dalam Chromium (lebar 390 px dan 1280 px), tanpa internet; sentuhan secara simulasi. Belum diuji pada telefon sebenar atau Safari.
