# D’FIXER PARKING — Desain Dokumen Kandidat Rebaseline

**Status:** Untuk ditinjau pengguna; belum disetujui untuk implementasi\
**Tanggal:** 7 Desember 2026

## Tujuan

Menyiapkan paket dokumen kandidat yang konsisten dan dapat ditelusuri sebagai acuan produk dan teknis untuk membangun D’FIXER PARKING. Dokumen rekonstruksi yang ada tetap disimpan sebagai bahan sumber. Setiap dokumen baru diberi status kandidat sampai pemilik proyek menyetujui dan menguncinya.

Riwayat proyek menyebut PRD v1.0, TECHNICAL-SPEC v1.0, dan DATABASE-SCHEMA v1.0 asli telah dikunci. Namun, file yang tersedia di repositori adalah rekonstruksi dan belum diverifikasi terhadap dokumen asli tersebut. Register DB-01–DB-89 asli juga belum tersedia. API-SPEC saat ini masih berupa draft dan belum siap sebagai OpenAPI. Paket baru harus memperlihatkan batas-batas ini, bukan memberi kesan bahwa isi sumber yang hilang telah dipulihkan.

## Tujuan pekerjaan

- Membuat dokumen kandidat terpisah untuk kebutuhan produk, arsitektur teknis, rancangan database, dan kontrak API.
- Mempertahankan dokumen rekonstruksi dan register keputusan yang ada sebagai bahan historis.
- Menelusuri kebutuhan dan keputusan kandidat ke sumber yang tersedia, atau menandainya sebagai usulan baru jika sumbernya tidak tersedia.
- Membawa CHANGE-001 dan P0-01 sampai P0-10 sesuai tingkat persetujuan yang tercatat.
- Membiarkan detail schema fisik, API, permission, protokol perangkat, retensi, dan operasi yang belum diputuskan tetap terbuka.
- Menyediakan paket yang dapat ditinjau pemilik proyek beserta kriteria penerimaan sebelum rencana implementasi dibuat.

## Di luar cakupan

- Tidak menyatakan bahwa dokumen asli, baseline terkunci, atau DB-01–DB-89 telah direkonstruksi secara verbatim.
- Tidak menganggap persetujuan konseptual sebagai persetujuan DDL, schema endpoint, permission, migration, atau protokol perangkat.
- Tidak membuat kode aplikasi, migration produksi, atau melakukan deployment.
- Tidak menambahkan aturan bisnis atau memilih keputusan terbuka berdasarkan asumsi.

## Pendekatan yang dipertimbangkan

1. **Dokumen kandidat terpisah — dipilih pengguna.** Pertahankan dokumen rekonstruksi dan buat empat spesifikasi kandidat beserta crosswalk. Setiap dokumen tetap fokus dan asal-usul informasinya terlihat, dengan konsekuensi beban peninjauan lebih besar.
2. **Mengganti dokumen saat ini.** Arsipkan file saat ini lalu tulis ulang menggunakan nama file yang sama. Jumlah file lebih sedikit, tetapi rekonstruksi dapat tertukar dengan baseline asli yang diklaim terkunci.
3. **Satu spesifikasi induk.** Satukan kebutuhan produk, arsitektur, data, dan API terlebih dahulu lalu pecah kemudian. Lebih cepat dibaca pada awalnya, tetapi kepemilikan, peninjauan perubahan, dan serah-terima implementasinya lebih sulit.

## Paket dokumen kandidat

Semua dokumen kandidat memakai status **KANDIDAT — BELUM DISETUJUI — BELUM DIKUNCI**. Jangan menetapkan nomor versi baseline baru sampai pemilik proyek memilih kebijakan versi saat persetujuan.

| File | Tanggung jawab |
|---|---|
| PRD-REBASELINE-CANDIDATE.md | Ruang lingkup produk, aktor, alur kerja, aturan bisnis, kebutuhan nonfungsional, kriteria penerimaan, dan keputusan tingkat produk yang masih terbuka. |
| TECHNICAL-SPEC-REBASELINE-CANDIDATE.md | Arsitektur sistem, batas komponen, deployment, keamanan, operasi, integrasi perangkat keras, ketahanan, dan keputusan teknis terbuka. |
| DATABASE-SCHEMA-REBASELINE-CANDIDATE.md | Model data logis, usulan pemetaan fisik, integritas dan concurrency, retensi, serta keputusan database yang masih perlu persetujuan. |
| API-SPEC-REBASELINE-CANDIDATE.md | Daftar route dan usulan kontrak untuk autentikasi, operasi domain, error, permission, idempotency, event, serta antarmuka perangkat/provider. |
| REBASELINE-CROSSWALK.md | ID kebutuhan/keputusan, file dan bagian sumber, tingkat keyakinan provenance, status penanganan, pertanyaan terbuka, dan pemilik peninjauan. |

PRD.md, TECHNICAL-SPEC.md, DATABASE-SCHEMA.md, API-SPEC.md, DECISION-REGISTER-v0.4.md, dan catatan provenance yang ada tetap menjadi bahan historis. Perubahan pada file tersebut dibatasi pada tautan atau pembaruan inventaris yang disetujui sebagai bagian pekerjaan ini.

## Aturan rekonsiliasi

- Perlakukan PRD dan materi teknis yang tersedia sebagai masukan rekonstruksi, bukan teks asli yang sudah diverifikasi.
- Pertahankan CHANGE-001: fitur saldo/deposit member tetap dihapus.
- Bawa P0-01 sampai P0-10 sebagai keputusan yang disetujui secara konseptual menurut Decision Register v0.4. Detail fisik dan operasional tetap terbuka sebagaimana dinyatakan register tersebut.
- Bawa P0-02 dan P0-03 pada tingkat persetujuan yang tercatat; jangan mengembangkannya menjadi schema fisik atau kontrak route lengkap yang belum ditinjau.
- Pertahankan keputusan metode/path GO-R03 yang disetujui hanya dalam batas yang tercatat di register.
- Jangan mengarang isi DB-01–DB-89 yang tidak tersedia. Jika perlu ID untuk penelusuran, gunakan ID kandidat baru yang jelas, misalnya RBL-DB-001, dan nyatakan bahwa ID tersebut tidak menggantikan register asli.
- Jika sumber bertentangan atau kebutuhan tidak memiliki sumber yang dapat diverifikasi, catat konflik atau kekosongannya di crosswalk dan biarkan keputusannya terbuka.
- Pertahankan arsitektur local-first, fail-safe, dan teknologi yang tercatat sebagai kebutuhan kandidat turunan; cantumkan sumber serta status verifikasinya.

## Gerbang peninjauan dan penerimaan

Paket kandidat siap ditinjau pemilik proyek jika:

1. Setiap dokumen kandidat menjelaskan status, dasar sumber, ruang lingkup, dan keputusan yang masih terbuka.
2. Setiap kebutuhan kandidat memiliki entri crosswalk atau alasan eksplisit mengapa tidak dapat ditelusuri.
3. Tidak ada klaim sumber yang disebut verbatim atau disetujui kecuali didukung bukti di repositori.
4. Ruang lingkup produk, arsitektur, istilah model data, dan API konsisten di keempat dokumen.
5. Persetujuan konseptual P0 dibedakan dari keputusan implementasi fisik.
6. Penghambat implementasi dikelompokkan menurut pemilik dan keputusan yang diperlukan.
7. Paket tetap berstatus BELUM DISETUJUI dan BELUM DIKUNCI sampai pemilik proyek menyetujuinya secara eksplisit.

Rencana implementasi dibuat setelah peninjauan kandidat. Rancangan migration database, pembuatan OpenAPI, dan kode aplikasi menunggu persetujuan atas kontrak masing-masing.

## Keputusan pendekatan yang sudah dibuat

- Pertahankan file saat ini sebagai bahan historis, bukan menggantinya.
- Gunakan nama file yang mengandung REBASELINE-CANDIDATE dan jangan menetapkan nomor versi sebelum persetujuan.
- Buat crosswalk dengan ID kandidat baru; jangan mereproduksi register DB asli yang tidak tersedia.
- Bawa seluruh kebutuhan dari dokumen rekonstruksi ke dokumen kandidat, dengan sumber dan status verifikasi yang jelas. Kebutuhan tanpa bukti atau yang bertentangan ditandai terbuka dan tidak dianggap disetujui.
- Pertahankan persetujuan yang tercatat pada cakupan asalnya dan biarkan detail yang belum diputuskan tetap terbuka.

## Hal yang masih perlu diputuskan pemilik proyek

- Konfirmasi bahwa paket kandidat mencerminkan maksud bisnis saat ini.
- Pilih kebijakan versi resmi dan tanggal persetujuan saat baseline siap dikunci.
- Tetapkan pemilik untuk keputusan bisnis, operasi, integrasi perangkat, keamanan, dan database yang masih terbuka di crosswalk.
- Sediakan dokumen asli yang terkunci jika kelak ditemukan; paket kandidat dapat direkonsiliasi dengannya tanpa kehilangan jejak perubahan.
