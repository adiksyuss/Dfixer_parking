# PENTING — STATUS DAN PROVENANCE PAKET DOKUMEN D’FIXER PARKING

Paket ini menggabungkan petunjuk Codex, tiga dokumen baseline yang tersedia di Library, dan dokumen pendukung yang relevan.

## Status file inti

- `AGENTS.md`: petunjuk Codex yang disusun dalam percakapan ini.
- `PRD.md`: naskah rekonstruksi PRD v1.0 dengan addendum CHANGE-001.
- `TECHNICAL-SPEC.md`: naskah rekonstruksi TECHNICAL-SPEC v1.0.
- `DATABASE-SCHEMA.md`: naskah rekonstruksi konsolidasi database (R4), bukan salinan verbatim baseline asli.

## Status dokumen pendukung

- `API-SPEC.md`: draft konsolidasi API v0.6, belum dikunci.
- `API-P0-CONSOLIDATION-ADDENDUM.md`: working addendum, bukan kontrak final.
- `DECISION-REGISTER-v0.4.md`: working register, bukan baseline baru.
- `README-CHANGE-001.md`: ringkasan perubahan yang disetujui untuk menghapus saldo/deposit member.

## Paket kandidat rebaseline

- `PRD-REBASELINE-CANDIDATE.md`, `TECHNICAL-SPEC-REBASELINE-CANDIDATE.md`, `DATABASE-SCHEMA-REBASELINE-CANDIDATE.md`, dan `API-SPEC-REBASELINE-CANDIDATE.md` membawa seluruh kebutuhan dari dokumen rekonstruksi yang tersedia dengan pembungkus status kandidat.
- `REBASELINE-CROSSWALK.md` memetakan heading sumber, keputusan P0/FIX/CHANGE-001/GO-R03, dan blocker provenance. ID `RBL-*` adalah ID kandidat baru, bukan pengganti ID baseline.
- Paket kandidat berstatus **KANDIDAT — BELUM DISETUJUI — BELUM DIKUNCI**. Persetujuan konseptual tidak berarti detail fisik, DTO, permission, protokol, OpenAPI, atau migration telah disetujui.
- Substansi PRD, Technical Specification, dan database dipertahankan; hard break Markdown dinormalisasi tanpa mengubah hasil tampilnya, dan heading berbahasa Inggris dilokalkan bila bukan pengenal teknis. Pada kandidat API, heading dan prosa audit naratif—termasuk §17.1, §40.9, §§47–57, serta addendum konsolidasi P0—dialihbahasakan atau dilokalkan. Nama file, route, field/enum, ID, istilah teknis, dan label status historis tertentu tetap mengikuti sumber agar identitas serta konteksnya tidak bergeser.
- Pembungkus kandidat, crosswalk, manifest, catatan provenance, desain, dan rencana kerja disusun dalam Bahasa Indonesia. Alih bahasa tidak mengubah cakupan persetujuan atau membuka keputusan yang masih TBD.
- Desain dan rencana kerja rebaseline tersimpan di `docs/superpowers/specs/` dan `docs/superpowers/plans/`; keduanya bukan baseline baru.

## Peringatan penting

Riwayat proyek menyatakan bahwa PRD v1.0, TECHNICAL-SPEC v1.0, dan DATABASE-SCHEMA v1.0 telah disetujui dan dikunci. Namun, file yang ditemukan di Library untuk ketiga baseline tersebut merupakan rekonstruksi dan tidak terbukti sebagai salinan verbatim file asli. Schema database asli dan rincian DB-01 sampai DB-89 juga belum tersedia untuk perbandingan terverifikasi.

Pada pemeriksaan rebaseline 8 Desember 2026, file baseline asli dan register DB-01–DB-89 tidak ditemukan pada snapshot repository, dan tidak ada sesi Codex Document Control yang terhubung untuk mengambil arsip pembanding.

Karena itu:

1. Jangan menganggap naskah rekonstruksi sebagai pengganti arsip baseline asli.
2. Lakukan rekonsiliasi desain sebelum implementasi.
3. Jangan perlakukan dokumen pendukung berstatus draft/working sebagai kontrak final.
4. Biarkan item TBD, konflik, dan detail yang belum disetujui tetap terbuka; jangan menebaknya.
5. Jangan melakukan migrasi database produksi atau deployment produksi hanya berdasarkan paket ini.

## Isi paket

Lihat `MANIFEST.txt` untuk daftar file dan statusnya.
