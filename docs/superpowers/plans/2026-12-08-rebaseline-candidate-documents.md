# Rencana Kerja Dokumen Kandidat Rebaseline D’FIXER PARKING

> **Untuk pelaksana agent:** Gunakan subskill superpowers:subagent-driven-development (disarankan) atau superpowers:executing-plans untuk menjalankan rencana ini tahap demi tahap. Setiap tahap memakai daftar centang.

**Tujuan:** Menyusun paket dokumen kandidat berbahasa Indonesia yang membawa seluruh kebutuhan dari dokumen rekonstruksi, mempertahankan provenance, dan membedakan keputusan yang disetujui dari usulan atau detail yang masih terbuka.

**Arsitektur kerja:** Buat crosswalk sebagai indeks sumber dan status terlebih dahulu. Susun PRD, spesifikasi teknis, schema database, dan spesifikasi API sebagai dokumen terpisah yang semuanya merujuk ke crosswalk. Akhiri dengan rekonsiliasi lintas dokumen dan pembaruan inventaris/provenance.

**Teknologi:** Markdown dan Git. Tidak ada kode aplikasi atau dependency baru.

**Desain:** `docs/superpowers/specs/2026-12-07-rebaseline-candidate-documents-design.md`

## Batas global

- Semua dokumen kandidat memakai status **KANDIDAT — BELUM DISETUJUI — BELUM DIKUNCI**.
- Bawa seluruh kebutuhan dari PRD.md, TECHNICAL-SPEC.md, DATABASE-SCHEMA.md, API-SPEC.md, dan dokumen pendukung yang relevan; cantumkan sumber dan status verifikasinya.
- Kebutuhan yang tidak terverifikasi atau bertentangan tetap dicatat sebagai terbuka dan tidak dianggap disetujui.
- P0-01 sampai P0-10 hanya disetujui secara konseptual sesuai DECISION-REGISTER-v0.4.md. Persetujuan konseptual bukan persetujuan schema fisik, DDL, DTO, permission, protokol perangkat, atau migration.
- CHANGE-001 tetap menghapus saldo/deposit member.
- Jangan mengarang isi DB-01–DB-89 yang tidak tersedia. ID RBL-* adalah ID kandidat baru dan tidak menggantikan register asli.
- Pertahankan keputusan dan stack yang sudah tercatat pada tingkat bukti yang tersedia; tandai rekonstruksi dan sumber yang belum diverifikasi.
- Jangan membuat OpenAPI final, migration produksi, kode aplikasi, atau deployment sebagai bagian dari rencana ini.
- Seluruh teks isi dokumen kandidat ditulis dalam Bahasa Indonesia; nama file dan istilah teknis dapat dipertahankan untuk konsistensi repositori.
- Jangan commit atau push tanpa instruksi terpisah.

## Fokus pemeriksaan

- **Provenance:** setiap kebutuhan dapat ditelusuri ke file/bagian atau ditandai sumbernya tidak tersedia. Diperiksa pada Task 1 dan seluruh task dokumen.
- **Cakupan sumber:** semua kebutuhan yang ada pada dokumen rekonstruksi dibawa ke kandidat; kebutuhan yang sama boleh dirujuk bersama tetapi tidak hilang. Diperiksa pada Task 1 dan Task 6.
- **Tingkat persetujuan:** keputusan konseptual tidak berubah menjadi persetujuan implementasi fisik. Diperiksa pada Task 2–5 dan Task 6.
- **Konsistensi domain:** CHANGE-001, alur Gate In/Gate Out, pembayaran, state, dan fail-safe konsisten lintas dokumen. Diperiksa pada Task 2–6.
- **Klaim kesiapan:** kandidat tetap belum dikunci; API dan schema tidak disebut siap implementasi jika blocker masih terbuka. Diperiksa pada Task 3–6.

## Peta file

- Buat `REBASELINE-CROSSWALK.md` untuk katalog kebutuhan/keputusan, sumber, provenance, status, dan pertanyaan terbuka.
- Buat `PRD-REBASELINE-CANDIDATE.md` untuk ruang lingkup produk, aktor, alur, aturan bisnis, kebutuhan nonfungsional, acceptance criteria, dan TBD produk.
- Buat `TECHNICAL-SPEC-REBASELINE-CANDIDATE.md` untuk arsitektur, komponen, integrasi, deployment, keamanan, operasi, dan TBD teknis.
- Buat `DATABASE-SCHEMA-REBASELINE-CANDIDATE.md` untuk model data kandidat, batas integritas/concurrency, pemetaan fisik yang masih diusulkan, dan TBD database.
- Buat `API-SPEC-REBASELINE-CANDIDATE.md` untuk inventaris route, kontrak kandidat, otorisasi, error, event, idempotency, dan TBD API.
- Perbarui `MANIFEST.txt` agar mencantumkan paket kandidat.
- Perbarui `PROVENANCE-AND-STATUS.md` agar menjelaskan dokumen kandidat dan keterbatasan sumbernya.
- Pertahankan dokumen rekonstruksi saat ini sebagai bahan historis; jangan menulis ulang isinya dalam rencana ini.

---

### Task 1: Buat crosswalk kebutuhan dan keputusan

**File:**
- Buat: `REBASELINE-CROSSWALK.md`

- [x] Inventarisasi kebutuhan dan keputusan dari PRD.md, TECHNICAL-SPEC.md, DATABASE-SCHEMA.md, API-SPEC.md, API-P0-CONSOLIDATION-ADDENDUM.md, DECISION-REGISTER-v0.4.md, README-CHANGE-001.md, PROVENANCE-AND-STATUS.md, AGENTS.md, dan MANIFEST.txt.
- [x] Buat ID kandidat terpisah per domain, seperti RBL-PRD-001, RBL-TECH-001, RBL-DB-001, RBL-API-001, dan RBL-DEC-001; jelaskan bahwa ID tersebut bukan ID baseline lama.
- [x] Untuk setiap entri, catat ID, ringkasan kebutuhan/keputusan, file dan bagian sumber, kelas provenance, status persetujuan, disposisi kandidat, pertanyaan terbuka, serta pemilik peninjauan jika diketahui.
- [x] Gunakan kelas provenance yang konsisten: rekonstruksi repository, keputusan/addendum tercatat, persetujuan eksplisit yang tercatat, klaim historis belum terverifikasi, atau sumber asli tidak tersedia. Gunakan disposisi kandidat: dibawa sebagai kandidat, terbuka, konflik, atau sumber hilang.
- [x] Masukkan seluruh kebutuhan dari rekonstruksi. Tandai kebutuhan yang bertentangan, tanpa sumber, atau belum dapat diverifikasi; jangan menghapusnya diam-diam.
- [x] Catat DB-01–DB-89 sebagai register asli yang tidak tersedia; jangan membuat ulang isi atau urutan ID-nya.
- [x] Periksa cakupan dengan menelusuri setiap bagian kebutuhan dan keputusan sumber sampai ada ID crosswalk atau catatan eksplisit bahwa sumbernya tidak lengkap.

**Hasil yang dapat ditinjau:** crosswalk memiliki ID kandidat stabil, provenance, disposisi, serta daftar blocker dan keputusan terbuka.

### Task 2: Susun PRD kandidat

**File:**
- Buat: `PRD-REBASELINE-CANDIDATE.md`
- Baca: `REBASELINE-CROSSWALK.md`, `PRD.md`, `DECISION-REGISTER-v0.4.md`, `README-CHANGE-001.md`

- [x] Tetapkan status kandidat, tujuan, ruang lingkup, pengguna/aktor, batas sistem, dan catatan provenance di bagian awal.
- [x] Bawa semua kebutuhan produk dari PRD rekonstruksi dan tautkan tiap kebutuhan ke ID crosswalk.
- [x] Pertahankan CHANGE-001 serta persetujuan P0 pada cakupan yang tercatat; beri label pada kebutuhan yang hanya berasal dari rekonstruksi.
- [x] Susun alur produk utama, kebutuhan nonfungsional, acceptance criteria, dan keputusan produk terbuka tanpa mengisi nilai yang tidak tersedia.
- [x] Periksa bahwa tidak ada fitur saldo/deposit member yang muncul sebagai kebutuhan aktif dan bahwa TBD tetap ditandai.

**Hasil yang dapat ditinjau:** PRD kandidat lengkap pada tingkat produk, dengan setiap kebutuhan terlacak dan statusnya jelas.

### Task 3: Susun spesifikasi teknis kandidat

**File:**
- Buat: `TECHNICAL-SPEC-REBASELINE-CANDIDATE.md`
- Baca: `REBASELINE-CROSSWALK.md`, `TECHNICAL-SPEC.md`, `PRD-REBASELINE-CANDIDATE.md`, `AGENTS.md`

- [x] Tetapkan status kandidat, provenance, batas sistem, dan dependensi terhadap PRD kandidat.
- [x] Bawa seluruh kebutuhan teknis dari spesifikasi rekonstruksi, termasuk local-first, fail-safe, otoritas backend, stack tercatat, perangkat, keamanan, operasi, backup, recovery, dan deployment.
- [x] Tautkan kebutuhan ke ID crosswalk dan bedakan keputusan tercatat dari detail yang belum diverifikasi.
- [x] Catat batas komponen, failure mode, integrasi perangkat/provider, serta kebutuhan operasional pada tingkat yang didukung sumber.
- [x] Biarkan pilihan teknologi/versi, protokol perangkat, retensi, kapasitas, dan detail deployment tetap terbuka bila sumber tidak menetapkannya.
- [x] Periksa kesesuaian ruang lingkup dan alur utama terhadap PRD kandidat.

**Hasil yang dapat ditinjau:** spesifikasi teknis kandidat mencakup sistem dan operasinya tanpa mengubah usulan menjadi keputusan final.

### Task 4: Susun schema database kandidat

**File:**
- Buat: `DATABASE-SCHEMA-REBASELINE-CANDIDATE.md`
- Baca: `REBASELINE-CROSSWALK.md`, `DATABASE-SCHEMA.md`, `DECISION-REGISTER-v0.4.md`, `PRD-REBASELINE-CANDIDATE.md`, `TECHNICAL-SPEC-REBASELINE-CANDIDATE.md`

- [x] Tetapkan status kandidat, provenance, cakupan, dan peringatan bahwa dokumen bukan baseline fisik atau migration.
- [x] Bawa seluruh kebutuhan data dari schema rekonstruksi dan tautkan ke ID crosswalk.
- [x] Bedakan model konseptual, usulan tabel/kolom, dan keputusan fisik yang sudah disetujui; jangan mengklaim nama, tipe, constraint, index, locking, atau retensi sebagai final tanpa bukti.
- [x] Masukkan keputusan konseptual P0-01..P0-10 dan pertahankan detail fisik yang masih terbuka.
- [x] Catat DB-01–DB-89 sebagai blocker provenance; jangan membuat DDL produksi atau migration.
- [x] Periksa konsistensi entitas dan alur transaksi dengan PRD dan spesifikasi teknis kandidat.

**Hasil yang dapat ditinjau:** model data kandidat dan daftar keputusan database terbuka, tanpa klaim siap migrasi.

### Task 5: Susun spesifikasi API kandidat

**File:**
- Buat: `API-SPEC-REBASELINE-CANDIDATE.md`
- Baca: `REBASELINE-CROSSWALK.md`, `API-SPEC.md`, `API-P0-CONSOLIDATION-ADDENDUM.md`, `DECISION-REGISTER-v0.4.md`, serta tiga dokumen kandidat lain

- [x] Tetapkan status kandidat, provenance, ruang lingkup, dan batas readiness di bagian awal.
- [x] Bawa seluruh kebutuhan API dan integrasi dari draft yang tersedia; setiap route/resource ditautkan ke ID crosswalk atau ditandai belum memiliki kontrak.
- [x] Catat authorization, error, idempotency, event, request/response, retry, reconciliation, dan device/provider contract hanya pada tingkat yang didukung sumber.
- [x] Pertahankan P0 konseptual tanpa menganggap DTO, permission, persistence, OpenAPI, atau protokol sebagai final.
- [x] Catat route, mapping pembayaran, Gate Out, dan integrasi yang belum lengkap sebagai blocker spesifik.
- [x] Jangan menghasilkan klaim OPENAPI-READY atau kontrak final selama blocker masih terbuka.
- [x] Periksa kesesuaian istilah, state, dan pemetaan data terhadap kandidat PRD, teknis, dan database.

**Hasil yang dapat ditinjau:** inventaris dan kontrak API kandidat yang transparan tentang bagian lengkap dan belum siap.

### Task 6: Rekonsiliasi paket dan perbarui inventaris

**File:**
- Ubah: `MANIFEST.txt`
- Ubah: `PROVENANCE-AND-STATUS.md`
- Baca: keempat dokumen kandidat dan `REBASELINE-CROSSWALK.md`

- [x] Bandingkan terminologi, ruang lingkup, status persetujuan, ID crosswalk, dan TBD di seluruh kandidat.
- [x] Pastikan setiap kebutuhan lintas-domain terlacak dan tidak ada keputusan konseptual yang berubah status menjadi keputusan implementasi.
- [x] Pastikan status kandidat konsisten: KANDIDAT — BELUM DISETUJUI — BELUM DIKUNCI.
- [x] Perbarui manifest dan provenance agar paket kandidat tercantum sebagai draft baru dan sumber rekonstruksi tetap dijelaskan.
- [x] Jalankan `git diff --check` untuk file tracked dan `rg -n '[[:blank:]]+$'` pada file kandidat baru; keduanya tidak boleh menunjukkan whitespace bermasalah. Periksa `git status --short` dan dokumentasikan hasil pemeriksaan format. Jangan menjalankan tes aplikasi.
- [x] Minta review dokumen akhir dan laporkan sisa blocker; jangan mengunci baseline tanpa persetujuan pemilik proyek.

**Hasil yang dapat ditinjau:** paket kandidat lintas dokumen yang konsisten, terinventaris, dan siap ditinjau pemilik proyek tetapi tetap belum disetujui/dikunci.
