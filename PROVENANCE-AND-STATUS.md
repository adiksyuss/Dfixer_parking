# PENTING — STATUS DAN PROVENANCE PAKET DOKUMEN D’FIXER PARKING

Paket ini menggabungkan instruksi Codex, tiga dokumen baseline yang tersedia di Library, dan dokumen pendukung yang relevan.

## Status file inti

- `AGENTS.md`: instruksi Codex yang disusun dalam percakapan ini.
- `PRD.md`: naskah rekonstruksi PRD v1.0 dengan addendum CHANGE-001.
- `TECHNICAL-SPEC.md`: naskah rekonstruksi TECHNICAL-SPEC v1.0.
- `DATABASE-SCHEMA.md`: naskah rekonstruksi konsolidasi database (R4), bukan salinan verbatim baseline asli.

## Status dokumen pendukung

- `API-SPEC.md`: draft konsolidasi API v0.6, belum dikunci.
- `API-P0-CONSOLIDATION-ADDENDUM.md`: working addendum, bukan final contract.
- `DECISION-REGISTER-v0.4.md`: working register, bukan baseline baru.
- `README-CHANGE-001.md`: ringkasan perubahan yang disetujui untuk menghapus saldo/deposit member.

## Peringatan penting

Riwayat proyek menyatakan bahwa PRD v1.0, TECHNICAL-SPEC v1.0, dan DATABASE-SCHEMA v1.0 telah disetujui dan dikunci. Namun, file yang ditemukan di Library untuk ketiga baseline tersebut merupakan rekonstruksi dan tidak terbukti sebagai salinan verbatim file asli. Database schema asli dan rincian DB-01 sampai DB-89 juga belum tersedia untuk perbandingan terverifikasi.

Karena itu:
1. Jangan menganggap naskah rekonstruksi sebagai pengganti arsip baseline asli.
2. Codex harus membaca catatan rekonstruksi dalam dokumen dan melakukan design reconciliation sebelum implementasi.
3. Dokumen pendukung berstatus draft/working tidak boleh diperlakukan sebagai kontrak final.
4. Item TBD, konflik, dan detail yang belum disetujui harus tetap terbuka; jangan ditebak.
5. Jangan melakukan migrasi database produksi atau deployment produksi berdasarkan paket ini saja.

## Isi paket

Lihat `MANIFEST.txt` untuk daftar file dan statusnya.
