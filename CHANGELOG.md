# Catatan perubahan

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
