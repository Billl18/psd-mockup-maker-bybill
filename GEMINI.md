# PSD Mockup Maker Bybill — Agent Guide

Repository ini khusus untuk memproduksi file **`.psd` Mockup** headless yang kompatibel dengan **Adobe Photoshop & Photopea** menggunakan runtime **Patchy CLI**.

## 1. Aturan Eksekusi
- **DILARANG compile C++ (`cmake` / `ninja`)** di sesi tugas AI.
- Jalankan skrip `.js` hanya lewat:
  ```bash
  python3 scripts/run_patchy.py scratch/job.js
  ```
  *(Otomatis memasang `fonts/` dan mengunduh runtime Linux portable `linux-latest` jika belum ada.)*
- Hindari inline `python3 -c`, `bash -c`, `eval`, atau chaining shell (`&&` / `;`); gunakan utilitas statis di `scripts/`.

## 2. Skill & Utilitas
- **`Skill/mockup/SKILL.md`** — Panduan utama mockup 1 `.psd` murni, seleksi full-object, `4×4` Bezier warp, Multi-Surface, & QA coverage.
- `scripts/verify_mockup_coverage.py` — `--mask-check`, `--measure-mask`, `--make-grid`, QA overlay `--step qa_vN`, & `--build-progression`.
- `scripts/make_comparison.py` — Pembuat gambar perbandingan 1 frame.
- `scripts/pack_output.py` — Pengemas `.zip` *flat root* (`Mockup_<Judul>.psd` + `Mockup_<Judul>.jpg` sRGB `300 PPI`, `>= 1.5 MB`).

## 3. Catatan Lisensi
Runtime Patchy berlisensi MIT (Seth A. Robinson); `Skill/` & `scripts/` khusus pemakaian pembeli (lihat `LICENSE`).
