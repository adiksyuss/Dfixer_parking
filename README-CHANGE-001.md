# D’FIXER PARKING — Paket Revisi CHANGE-001

**Tanggal:** 29 November 2026  
**Keputusan:** Penghapusan fitur saldo/deposit member, dengan membership bulanan/tahunan tetap dipertahankan.

## Isi paket

| File | Versi/status | Tujuan |
|---|---|---|
| `CHANGE-001-MEMBERSHIP-BALANCE-REMOVAL.md` | Approved change record | Catatan keputusan dan batas perubahan |
| `DATABASE-SCHEMA-R2.md` | Draft rekonstruksi revisi | Target schema tanpa akun/ledger saldo member |
| `API-SPEC-v0.3.md` | Draft revisi | Kontrak API tanpa balance/top-up/debit/adjustment |
| `API-DB-MAPPING-v0.3.md` | Draft revisi | Mapping tanpa domain saldo/ledger member; REV-15 superseded |
| `API-DB-P0-DECISION-REGISTER-v0.2.md` | Draft revisi | Change log; P0-01..P0-10 lain tidak ikut disetujui |

## Aturan penting

- PRD v1.0, TECHNICAL-SPEC v1.0, dan DATABASE-SCHEMA v1.0 yang telah dikunci tidak ditimpa.
- File schema yang tersedia adalah rekonstruksi, bukan salinan verbatim baseline asli.
- Versi revisi ini merupakan working draft; belum dikunci sebagai baseline teknis/database/API.
- Tidak boleh menjalankan DROP TABLE pada database operasional hanya berdasarkan revisi ini. Jika data saldo/ledger pernah ada, lakukan backup, ekspor, rekonsiliasi, retensi, dan persetujuan migrasi tersendiri.
- P0-01 sampai P0-10 tetap usulan teknis kecuali ada persetujuan terpisah; CHANGE-001 hanya menyetujui penghapusan fitur saldo/deposit member.
