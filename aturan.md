# Panduan Teknis Workspace PSD Mockup Maker Bybill

> Dokumen ini menjelaskan struktur folder, utilitas skrip, dan kemampuan API mesin **Patchy CLI**. Semua aturan workflow, penamaan file, atau integrasi penyimpanan ditentukan sepenuhnya oleh prompt pengguna.

## 1. Struktur Folder
- `bin/` — Tempat binary Linux prebuilt (`bin/patchy/AppRun`, otomatis diunduh oleh `scripts/setup_linux.sh` dari GitHub Releases `linux-latest` repo ini).
- `fonts/` — Bundel 34 font OFL (`Montserrat`, `Orbitron`, `Caveat Brush`, `Faster One`, `Fruktur`, `Knewave`, `Leckerli One`, `Oi`, `Permanent Marker`, `Press Start 2P`, `Rubik Glitch`). Otomatis dipasang ke fontconfig Linux lewat `scripts/run_patchy.py`.
- `scripts/` — Runner & helper statis:
  - `run_patchy.py` — Runner headless lintas-platform (`Windows` & `Linux`).
  - `verify_mockup_coverage.py` — Inspeksi visual coverage siluet & oklusi Mockup.
  - `make_comparison.py` — Penggabung gambar perbandingan 1 frame (opsional).
  - `pack_output.py` — Pengemas `.zip` *flat root* (`<stem>.psd` + JPEG preview siap marketplace) + cek integritas Smart Object PSD.
- `Skill/mockup/SKILL.md` — Skill teknis utama Mockup PSD.
- `assets/`, `scratch/`, `output/` — Folder kerja lokal bawaan.

## 2. Kapabilitas Engine & Kompatibilitas
- **Target Utama**: **Adobe Photoshop** & **Photopea**.
- Mendukung `TySh` editable text, `PlLd`/`SoLd` Smart Object + `duplicate()`, `linkGroup`, `layer.transform({ quad })`, `layer.warp` (`4×4` Bezier 16 titik), `layer.setLayerStyle` (`lfx2`), `fillOpacity`, blend modes lengkap, Layer Mask, Vector Shape, & Fill Layer.
- *Catatan Affinity Designer V3*: Saat mengimpor Smart Object PSD, Affinity merender ulang menggunakan transformasi affine (`Trnf`) dan mengabaikan mesh `4×4` `warpCustom` — pertahankan `4×4` Bezier Warp bila target utama Photoshop/Photopea membutuhkan lengkungan presisi.
- Disarankan menamai layer/group secara deskriptif (Bahasa Inggris direkomendasikan untuk kompatibilitas lintas software) dan selalu merender preview `.png` untuk verifikasi visual sebelum menyerahkan `.psd` final.
