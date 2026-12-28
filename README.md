# PSD Mockup Maker Bybill

Toolkit pembuat file **`.psd` mockup profesional secara otomatis & headless** (kompatibel **Adobe Photoshop & Photopea**) — lengkap dengan **Smart Object full-surface**, **4×4 Bezier Mesh Warp**, **masking oklusi**, **analisa geometri mask**, **QA coverage**, dan **34 font OFL**.

## Fitur Utama
- **1 `.psd` murni** (tanpa file `displacement.psd` terpisah).
- **Seleksi full-object** (`MobileSAM` bila tersedia / fallback Python) + pembersihan tepi & normalisasi `Multiply`.
- **Analisa pra-warp (`verify_mockup_coverage.py --measure-mask`)**: otomatis menentukan `planar_quad` vs `bezier_4x4` dan ukuran Smart Object ideal.
- **Multi-Surface Support**: foto dengan `>= 2` bidang branding (mis. plang toko + fascia) otomatis dibuatkan Smart Object & controller terpisah.
- **QA Coverage & Progression Strip** (`qa_coverage.png`, `qa_coverage_zoom.png`, `qa_progression.png`).
- **Packaging flat ZIP siap marketplace** (`pack_output.py`: `.psd` + JPEG sRGB `300 PPI`, `>= 1.5 MB`).

## Cara Pakai Cepat

### Linux / Gemini Web App / VPS
```bash
git clone https://github.com/Billl18/psd-mockup-maker-bybill.git
cd psd-mockup-maker-bybill
python3 scripts/run_patchy.py scratch/job.js
```
`scripts/run_patchy.py` otomatis memasang 34 font di `fonts/` dan mengunduh runtime portable `linux-latest` tanpa perlu compile C++.

### Windows (Lokal)
1. Siapkan `patchy.exe` di `bin/patchy.exe` atau atur env `PATCHY_BIN` ke lokasi executable.
2. Jalankan: `python scripts/run_patchy.py scratch/job.js`

## Struktur Folder
- `Skill/mockup/SKILL.md` — Panduan teknis utama pembuatan mockup PSD.
- `scripts/` — `run_patchy.py`, `setup_linux.sh`, `verify_mockup_coverage.py`, `make_comparison.py`, `pack_output.py`.
- `fonts/` — 34 font open-source (OFL).

## Transparansi & Lisensi
> **Disclaimer:** fondasi runtime **Patchy** bersifat **open-source (MIT)** dan dapat dirakit sendiri dari sumber terbuka. Paket ini bernilai pada **kurasi Skill Mockup teruji, skrip analisa/QA, packaging siap marketplace, panduan, dan prompt workflow**.

Lihat [`LICENSE`](LICENSE) dan [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md). Pembeli bebas memakai untuk produksi komersial/klien & ngulik pribadi, **dilarang memperjualbelikan ulang atau membagikan ulang** paket `Skill/`, `scripts/`, panduan, dan prompt-nya.

---

## Contoh Hasil

### 1. Multi-Surface Packaging (Box — 3 Sisi Perspektif)
![Area seleksi Coverage QA dan hasil mockup PSD box multi-surface](docs/demo-box-multisurface.png)

### 2. Full-Object Apparel (Kaos — Masking Oklusi Hanger & Shadow Alami)
![Area seleksi Coverage QA dan hasil mockup PSD kaos full-object](docs/demo-tshirt-apparel.png)
