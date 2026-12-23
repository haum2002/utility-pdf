# Catatan perubahan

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
