# Design System

Visual & editorial guidelines for human and AI. **Version 1.0-draft.**

Buka `design-system.html` langsung di browser untuk membaca buku panduan. Untuk AI agent, mulai dari `AGENTS.md` dan `manifest.json`.

## Struktur
```text
design-system/
├── tokens/ (visual, brand-voice)
├── layouts/ (instagram, powerpoint)
├── components/
├── patterns/
├── assets/
├── integrations/
├── schemas/
├── rules/
├── examples/
├── AGENTS.md
├── DESIGN_SYSTEM.md
├── manifest.json
└── design-system.html
```

## Penggunaan
1. Beri AI akses ke repository dan instruksikan membaca AGENTS.md.
2. Berikan berita/data serta format output.
3. AI menyusun content JSON dan design JSON sesuai schema.
4. AI menggunakan master Canva yang telah disetujui melalui integrasi yang tersedia.
5. Review desain editable sebelum publikasi.

## Status
Paket ini tidak membutuhkan runtime atau framework. Schema dan contoh telah diperiksa secara struktural saat paket dibuat; validasi visual, fakta, hak aset, dan pemetaan Canva belum otomatis. Master permanen, logo, font aktual Canva, persetujuan editorial dan PowerPoint masih pending. Lihat manifest.json.

## GitHub
Repository disarankan private karena berisi aturan brand dan referensi desain Canva. Jangan mempublikasikan file sebelum memeriksa izin dan hak aset.
