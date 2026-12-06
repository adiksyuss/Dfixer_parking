# AGENTS.md
# D’FIXER PARKING — CODEX PROJECT INSTRUCTIONS

**Project:** D’FIXER PARKING (Smart-parkee)  
**Document:** AGENTS.md  
**Version:** 1.0  
**Status:** Project Instructions — Implementation Guidance  
**Language:** Bahasa Indonesia

---

## 1. IDENTITAS DAN TUJUAN PROYEK

D’FIXER PARKING adalah aplikasi manajemen dan operasional parkir semi-manless untuk satu lokasi parkir.

Sistem mengelola kendaraan masuk dan keluar, tiket, transaksi parkir, tarif, membership, vehicle privilege, fee exemption, pembayaran, shift kasir, manajemen pengguna dan hak akses, monitoring gate dan perangkat, maintenance, laporan, audit log, backup, dan recovery.

Tujuan Codex adalah membangun aplikasi yang benar-benar berfungsi, aman, konsisten, dapat diuji, dan siap digunakan dalam operasional parkir.

Codex tidak hanya menghasilkan kode, tetapi juga memastikan implementasi sesuai kebutuhan produk, arsitektur, dan integritas transaksi.

## 2. DOKUMEN SUMBER KEBENARAN

Tiga dokumen baseline utama:

1. `PRD.md` — Product Requirements Document v1.0.
2. `TECHNICAL-SPEC.md` — Technical Specification v1.0.
3. `DATABASE-SCHEMA.md` — Database Schema v1.0.

Ketentuan:
- Ketiga dokumen merupakan baseline utama proyek.
- Jangan mengubah baseline tanpa persetujuan eksplisit pengguna.
- Jangan menghilangkan kebutuhan yang telah disetujui.
- Jangan membuat keputusan bisnis baru berdasarkan asumsi.
- Jangan mengubah teknologi utama tanpa persetujuan.
- Jika terdapat konflik, catat dan laporkan sebelum mengambil keputusan.
- Item TBD tetap dianggap belum diputuskan.
- Decision Register dan addendum yang secara eksplisit disetujui harus diperhitungkan, tanpa mengubah status usulan menjadi keputusan.

**Peringatan provenance:** Salinan baseline yang disertakan dalam paket ini merupakan rekonstruksi dari keputusan dan riwayat proyek, bukan salinan verbatim yang telah diverifikasi terhadap file asli. Codex wajib memeriksa catatan rekonstruksi dan tidak menganggap detail yang belum dikonfirmasi sebagai keputusan final. Nama tabel, kolom, tipe data, constraint, relasi, endpoint, DTO, dan permission yang masih TBD tidak boleh ditebak.

Dokumen pendukung seperti `DECISION-REGISTER-v0.4.md`, `API-SPEC.md`, dan `API-P0-CONSOLIDATION-ADDENDUM.md` berstatus working/draft sesuai label masing-masing. Dokumen tersebut tidak otomatis menggantikan tiga baseline.

## 3. ATURAN ARSITEKTUR WAJIB

### 3.1 Local-first Architecture

- Local Server merupakan pusat operasional.
- PostgreSQL merupakan sumber kebenaran data.
- Backend API merupakan otoritas bisnis.
- Internet bukan dependensi transaksi inti.
- Akses database bisnis hanya melalui Backend API.
- Database tidak boleh diekspos ke jaringan publik.
- Tidak ada transaksi offline terpisah pada komputer kasir.

### 3.2 Fail-Safe Mode

Sistem menggunakan Fail-Safe Mode, bukan Limited Offline Mode.

Jika Local Server, PostgreSQL, Backend API, atau LAN inti gagal, transaksi baru dihentikan dan gate tidak menerima otorisasi pembukaan baru.

Controller boleh menyelesaikan siklus fisik yang sebelumnya sudah diterima dan divalidasi, selama interlock keselamatan lokal tetap terpenuhi.

Gangguan internet saja tidak boleh menghentikan operasional lokal.

Gangguan satu periferal atau workstation harus diisolasi sejauh memungkinkan apabila layanan pusat tetap sehat.

### 3.3 Backend sebagai Business Authority

Backend memvalidasi status transaksi, tarif, membership, exemption, pembayaran, hak akses, otorisasi gate, refund, dan status operasional yang berdampak finansial.

Frontend, Electron, Hardware Service, dan controller tidak boleh mengambil alih otoritas bisnis Backend.

## 4. TECHNOLOGY STACK

Gunakan stack baseline:

| Komponen | Teknologi |
|---|---|
| Backend | ASP.NET Core / C# |
| Database | PostgreSQL |
| ORM | Entity Framework Core |
| Data Access | Dapper + Npgsql |
| Server Desktop | Avalonia UI |
| Dashboard | React + TypeScript |
| Cashier | React + TypeScript |
| Desktop Wrapper | Electron |
| Frontend Build | Vite |
| UI | Tailwind CSS + shadcn/ui |
| Hardware Service | .NET Worker Service |
| MQTT Broker | Eclipse Mosquitto |
| Real-time | WebSocket |
| Device Messaging | MQTT |
| Logging | Serilog |
| Server OS | Windows 11 Pro 64-bit |

Jangan mengganti stack tanpa persetujuan. Gunakan versi .NET LTS yang dipilih dan diverifikasi saat implementasi. Hindari dependency yang tidak diperlukan. Arsitektur Backend awal adalah Modular Monolith, bukan microservices. Docker bukan prasyarat deployment awal.

## 5. STRUKTUR APLIKASI

Sistem terdiri dari tiga aplikasi:

### 5.1 Server Application
Aplikasi desktop untuk konfigurasi Local Server, manajemen PostgreSQL, monitoring Backend dan service, konfigurasi jaringan, monitoring perangkat, backup/restore, log, incident, instalasi, dan maintenance.

Backend, database, dan service harus tetap berjalan walaupun GUI ditutup. Mendukung Desktop Mode dan Headless Mode.

### 5.2 Dashboard Application
Untuk monitoring operasional, user management, role/permission, tariff management, membership, vehicle privilege, fee exemption, laporan keuangan, reconciliation, gate management, hardware monitoring, maintenance, backup, dan audit.

Dashboard tersedia sebagai Web dan Desktop.

### 5.3 Cashier Application
Untuk pemindaian barcode, input nomor polisi, validasi transaksi, melihat tarif, memproses pembayaran, memeriksa status pembayaran, meminta otorisasi Gate Out, melihat status gate, dan menangani transaksi yang memerlukan rekonsiliasi.

Cashier tersedia sebagai Web dan Desktop. Setiap komputer kasir Gate Out menjalankan Hardware Service lokal.

## 6. ATURAN HARDWARE DAN GATE

### 6.1 Gate In

Alur:
1. Sensor mendeteksi kendaraan.
2. Tombol tiket aktif hanya jika kendaraan terdeteksi.
3. Pengunjung menekan tombol tiket.
4. Backend membuat transaksi dan tiket.
5. Sistem mengirim perintah cetak.
6. Sistem memastikan hasil pencetakan.
7. Gate memperoleh otorisasi setelah tiket berhasil dicetak.
8. Controller menjalankan siklus barrier.
9. Sensor lintasan dan interlock mengelola keselamatan penutupan barrier.

**NO SUCCESSFUL TICKET = NO AUTOMATIC GATE OPENING.**

Status cetak UNKNOWN harus direkonsiliasi. Jangan membuka gate hanya berdasarkan status printer READY.

### 6.2 Gate Out

Alur:
1. Cashier menerima tiket.
2. Cashier memasukkan nomor polisi dan memindai barcode.
3. Backend memvalidasi transaksi.
4. Sistem memeriksa identitas kendaraan.
5. Kamera mengambil foto kendaraan.
6. Backend menghitung tarif.
7. Backend memeriksa membership dan exemption.
8. Cashier memproses pembayaran.
9. Backend memverifikasi pembayaran.
10. Backend mengotorisasi gate.
11. Hardware Service meneruskan perintah.
12. Controller menjalankan siklus fisik.
13. Hasil gate direkonsiliasi.

**NO VERIFIED PAYMENT = NO AUTOMATIC GATE OPENING.**

Status pembayaran UNKNOWN tidak boleh dianggap sukses. Status gate command UNKNOWN harus direkonsiliasi sebelum retry.

### 6.3 Gate Out Claim / Lease

Patuhi keputusan P0-03:
- Maksimal satu active claim per transaksi.
- Lease awal 60 detik.
- Heartbeat setiap 20 detik.
- Lease configurable.
- Wajib fencing token/generation.
- Takeover hanya setelah lease sebelumnya kedaluwarsa.
- Recovery mempertahankan status payment dan gate command.
- Riwayat claim dapat diaudit.

Canonical renewal route yang disetujui:

`POST /api/v1/parking-transactions/{transactionId}/claim/renew`

Jangan membuat Candidate B sebagai alias tanpa persetujuan. Persetujuan konseptual P0-03 tidak otomatis menyetujui physical schema, DDL, seluruh DTO, token, error code, atau permission.

## 7. ATURAN BISNIS PENTING

### 7.1 Parking Transaction
- Setiap transaksi mempunyai identitas unik.
- Tiket dan transaksi merupakan entitas berbeda.
- Satu transaksi memiliki satu tiket utama.
- Satu transaksi dapat mempunyai beberapa print job.
- Retry pencetakan menggunakan tiket/barcode yang sama.
- Status UNKNOWN harus melalui rekonsiliasi.
- Transaksi historis tidak boleh dihapus melalui alur normal.

### 7.2 Tariff
- Mendukung Progressive Tariff.
- Mendukung Repeating Progressive.
- Mendukung Tiered Progressive.
- Mendukung Entry Grace Period.
- Mendukung Billing Grace Period.
- Mendukung Daily Cap.
- Mendukung Lifetime Cap.
- Daily cap dihitung berdasarkan blok 24 jam sejak kendaraan masuk.
- Snapshot tarif dibuat ketika transaksi masuk.
- Perubahan konfigurasi tarif tidak mengubah transaksi aktif.

Formula, pembulatan, dan test vector yang belum final harus ditandai TBD. Jangan mengarang formula tarif.

### 7.3 Membership
- Mendukung membership bulanan dan tahunan.
- Registrasi dan perpanjangan dikelola Admin.
- Tidak ada auto-renew.
- Satu member dapat memiliki beberapa kendaraan.
- Satu member hanya boleh memiliki satu sesi membership aktif.
- QR dan RFID didukung sesuai konfigurasi.
- ANPR bersifat opsional.
- Masa berlaku diperiksa saat Gate Out.
- Membership kedaluwarsa saat kendaraan masih parkir menyebabkan tarif publik berlaku.

**CHANGE-001 — DISETUJUI:** Fitur saldo/deposit member dihapus. Jangan membangun `membership_accounts`, `membership_ledger`, top-up, debit saldo, balance adjustment, atau refund deposit. Membership bulanan/tahunan tetap ada. Saldo kas shift/kas operasional merupakan domain berbeda dan tetap dipertahankan.

### 7.4 Vehicle Privilege dan Fee Exemption
- Mendukung kendaraan terdaftar yang memperoleh hak bebas biaya.
- Mendukung pembebasan satu kali.
- Mendukung emergency exemption.
- Approval mengikuti permission.
- Perubahan privilege tidak berlaku surut.
- Tidak boleh terjadi double discount.
- Nilai pembebasan bukan pendapatan.
- Keputusan exemption memiliki audit trail.

### 7.5 Payment
- Tunai wajib tersedia.
- QRIS, e-wallet, debit, kredit, dan EDC dapat diaktifkan sesuai kebutuhan.
- Pembayaran non-tunai wajib diverifikasi.
- Status UNKNOWN harus direkonsiliasi.
- Catat nominal kewajiban, nominal pembayaran/alokasi, uang diterima, dan kembalian secara terpisah sesuai kontrak yang disetujui.
- Mixed tender tidak boleh diaktifkan sebelum disetujui.
- Nilai IDR menggunakan bilangan bulat Rupiah untuk domain amount; jangan menggunakan floating-point sebagai otoritas perhitungan.

### 7.6 Refund
- Refund mengikuti prosedur yang disetujui dan tercatat.
- Refund ditautkan dengan pembayaran asli.
- Approval mengikuti kewenangan.
- Refund tidak boleh dianggap selesai sebelum pengembalian aktual diverifikasi.
- Jangan membangun integrasi refund otomatis kompleks tanpa persetujuan.

## 8. DATABASE DAN DATA INTEGRITY

PostgreSQL adalah satu-satunya database pusat operasional.

- Gunakan migration yang dapat dilacak.
- Terapkan foreign key, unique constraint, check constraint, dan index.
- Gunakan transaksi database untuk operasi bisnis atomik.
- Hindari hard delete pada data keuangan dan historis.
- Audit perubahan penting.
- Simpan snapshot aturan yang digunakan transaksi.
- File biner disimpan di Local File Storage; database menyimpan metadata.
- Setiap kelompok konfigurasi memiliki satu sumber kebenaran.
- Tidak ada database transaksi offline terpisah di komputer kasir.
- Jangan mengubah schema baseline secara sepihak.

Sebelum membuat migration, periksa DATABASE-SCHEMA.md, Decision Register, CHANGE-001, keputusan P0 yang telah disetujui, dan FIX-01 sampai FIX-15. Catat perbedaan rancangan dan implementasi.

Setiap migration harus bernama jelas, dapat dilacak, diuji pada database pengujian, dan memiliki strategi rollback bila memungkinkan. Jangan menjalankan migration pada database produksi tanpa persetujuan eksplisit.

## 9. SECURITY DAN AUTHORIZATION

Keamanan bukan fitur tambahan.

Wajib memperhatikan:
- Authentication melalui Backend.
- Authorization pada setiap endpoint.
- Role-based access control.
- Permission-based access control.
- Validasi session.
- Password hashing yang aman.
- Proteksi brute force.
- Validasi input.
- Proteksi SQL injection.
- Proteksi CSRF sesuai jenis autentikasi.
- CORS dan Origin policy.
- Secure cookie dan token handling.
- Rate limiting.
- Audit log.
- Least privilege.
- Proteksi secret dan credential.

Role baseline: Super Admin, Admin, Supervisor, Cashier, Operator, Maintenance Technician.

Matriks permission final masih memerlukan penyelesaian. Jangan memberikan akses penuh hanya karena pengguna berhasil login. Jangan mengasumsikan permission yang belum ditentukan.

## 10. RELIABILITY DAN EVENT PROCESSING

Implementasikan prinsip:
- Idempotency.
- Event deduplication.
- Durable event receipt.
- Outbox pattern.
- Retry policy.
- Dead-letter handling.
- UNKNOWN state reconciliation.
- Auditability.
- Crash recovery.
- Transactional consistency.

Bedakan API request idempotency, inbound event deduplication, print job reconciliation, payment reconciliation, gate command reconciliation, dan outbox delivery.

UNKNOWN bukan SUCCESS maupun FAILURE. Jangan melakukan blind retry untuk external side effect. Outbox persistence, schema fisik, retention, dan lifecycle yang belum disetujui harus tetap TBD.

## 11. API DEVELOPMENT RULES

Semua endpoint harus memiliki tujuan, request/response, validasi, authorization, error handling konsisten, idempotency jika diperlukan, audit untuk tindakan sensitif, dan pengujian.

Gunakan versioning API dengan prefix `/api/v1`. Jangan membuat endpoint alternatif atau alias untuk route yang telah dikunci tanpa persetujuan. Dokumentasikan endpoint menggunakan OpenAPI.

API-SPEC dan API-DB-MAPPING harus dapat ditelusuri. Dokumen API yang berstatus draft bukan kontrak final.

## 12. FRONTEND DEVELOPMENT RULES

Frontend harus:
- Menggunakan React dan TypeScript.
- Memisahkan UI dari business logic.
- Menggunakan Backend API sebagai sumber data.
- Menangani loading, empty, error, dan retry state.
- Menangani koneksi WebSocket yang terputus.
- Tidak menyimpan keputusan bisnis kritis hanya di state frontend.
- Tidak menghitung ulang tarif sebagai otoritas final.
- Tidak menganggap pembayaran berhasil hanya berdasarkan respons UI.
- Menampilkan status transaksi dan perangkat dengan jelas.

Cashier harus mudah digunakan dan meminimalkan kesalahan operasional. Dashboard mendukung monitoring, administrasi, dan pelaporan.

## 13. HARDWARE SERVICE RULES

Hardware Service adalah .NET Worker Service pada komputer yang ditentukan dalam arsitektur.

Tanggung jawab:
- Komunikasi dengan controller/perangkat lokal.
- Mengelola perangkat gate.
- Menerima perintah yang telah diotorisasi Backend.
- Mengirim status perangkat.
- Melaporkan hasil command.
- Menangani reconnect dan timeout.
- Melakukan rekonsiliasi command.

Hardware Service bukan business authority. Controller wajib mempertahankan interlock keselamatan lokal. Jangan mengklaim kompatibilitas perangkat fisik sebelum diuji.

## 14. AUDIT LOG DAN MONITORING

Tindakan penting harus dapat ditelusuri, termasuk login, perubahan konfigurasi/tarif/membership/privilege, pembayaran, refund, approval, pembukaan gate, pembukaan manual/emergency, perubahan user/permission, backup, restore, dan status perangkat.

Gunakan structured logging melalui Serilog. Severity alert: INFO, WARNING, ERROR, CRITICAL.

## 15. CODING STANDARDS

### Backend
- Separation of concerns.
- Modular Monolith.
- Dependency Injection.
- Async/await.
- Structured logging.
- DTO validation.
- Centralized exception handling.
- Explicit transaction boundaries.
- Unit dan integration testing.

### Frontend
- Strict TypeScript.
- Reusable components.
- Consistent naming.
- API service layer.
- Centralized error handling.
- Clear state management.

### General
- Hindari duplikasi dan fungsi terlalu besar.
- Hindari magic numbers.
- Gunakan konstanta dan konfigurasi.
- Jangan hardcode credential.
- Jangan meninggalkan placeholder seolah-olah fitur selesai.
- Jangan mengabaikan compiler warning penting.
- Jangan menyembunyikan exception.
- Jangan menggunakan mock data sebagai data produksi.

## 16. TESTING REQUIREMENTS

Setiap modul harus mempunyai pengujian:
1. Unit Test.
2. Integration Test.
3. API Test.
4. Database Test.
5. Authorization Test.
6. Concurrency Test.
7. Idempotency Test.
8. Recovery Test.
9. Frontend Test.
10. End-to-End Test.
11. Hardware Simulation Test.
12. Physical Hardware Test.

Skenario kritis:
- Tiket tidak tercetak, gate tidak boleh terbuka.
- Retry cetak tidak menghasilkan tiket ganda.
- Pembayaran tidak terverifikasi, gate tidak terbuka.
- Duplicate payment request tidak menghasilkan pembayaran ganda.
- Duplicate gate command tidak menghasilkan eksekusi ganda.
- Dua kasir tidak dapat mengambil claim aktif yang sama.
- Claim kedaluwarsa dapat dipulihkan dengan fencing token.
- UNKNOWN harus direkonsiliasi.
- Server gagal tidak menghasilkan otorisasi gate baru.
- Internet mati tetapi layanan lokal sehat, transaksi lokal tetap berjalan.
- Database gagal, transaksi baru dihentikan.
- Shift tidak ditutup jika transaksi belum aman.
- Audit tersedia untuk penelusuran tindakan sensitif.

Jangan menyatakan test PASS jika belum dijalankan. Laporkan jumlah test, PASS, FAIL, test yang belum dijalankan, dan blocker.

## 17. IMPLEMENTATION WORKFLOW

### Fase 1 — Repository Audit
Periksa struktur repository, bahasa/framework, konfigurasi, dependency, test, dokumen, kode yang berfungsi, dan risiko. Jangan menghapus atau mengganti struktur tanpa alasan.

### Fase 2 — Design Reconciliation
Cocokkan PRD, Technical Specification, Database Schema, Decision Register, API Specification, dan open decisions. Klasifikasikan Approved, Implemented, Not implemented, TBD, Conflict, dan Blocker.

### Fase 3 — Backend Foundation
Bangun solution structure, backend project, configuration, logging, PostgreSQL connection, EF Core, Dapper, migration foundation, health checks, authentication/authorization foundation, dan test infrastructure.

### Fase 4 — Core Business Modules
Bangun bertahap:
1. User & Authentication.
2. Role & Permission.
3. Location & Gate.
4. Vehicle & Parking Transaction.
5. Ticket & Print Job.
6. Tariff Engine.
7. Membership.
8. Vehicle Privilege.
9. Fee Exemption.
10. Payment.
11. Cashier Shift.
12. Gate Command.
13. Gate Out Claim.
14. Audit Log.
15. Outbox & Event Processing.
16. Monitoring & Incident.
17. Maintenance.
18. Reporting.
19. Backup & Recovery.

Urutan boleh disesuaikan berdasarkan dependensi, tetapi business rules tidak boleh dihilangkan.

### Fase 5 — Application Development
Bangun Server Application, Dashboard Application, Cashier Application, dan Hardware Service. Integrasikan melalui kontrak API dan komunikasi yang disetujui.

### Fase 6 — Integration & Testing
Lakukan pengujian antar-modul. Modul belum selesai hanya karena berhasil dikompilasi.

### Fase 7 — Deployment Readiness
Siapkan installer, database initialization, configuration, service installation, backup, restore, logging, monitoring, recovery, dan rollback. Deployment produksi memerlukan persetujuan pengguna.

## 18. ATURAN PENGELOLAAN PERUBAHAN

Kategori perubahan:

**A. Tidak mengubah baseline:** bug fix, refactoring internal, optimasi, dan pengujian yang tidak mengubah perilaku bisnis atau kontrak.

**B. Memerlukan review:** perubahan struktur internal, dependency, database mapping, API implementation, atau detail keamanan.

**C. Memerlukan persetujuan pengguna:** perubahan PRD, technology stack, business rules, Fail-Safe Mode, gate authorization, payment rules, database baseline, API contract yang disetujui, scope produk, atau keputusan P0 yang telah disetujui.

Jika ada konflik, laporkan masalah, dokumen terkait, dampak, alternatif, rekomendasi, dan persetujuan yang diperlukan. Jangan memilih sendiri keputusan yang berdampak pada bisnis atau keselamatan.

## 19. LARANGAN UTAMA

Codex dilarang:
1. Mengubah baseline tanpa persetujuan.
2. Mengarang business rules.
3. Mengarang permission.
4. Menganggap UNKNOWN sebagai SUCCESS.
5. Membuka gate tanpa otorisasi Backend.
6. Membuka gate tanpa verifikasi pembayaran yang sah.
7. Menghapus histori transaksi atau pembayaran.
8. Mengabaikan idempotency dan concurrency.
9. Membuat transaksi offline pada Cashier.
10. Mengembalikan fitur saldo/deposit member.
11. Mengganti teknologi utama tanpa persetujuan.
12. Menggunakan mock sebagai implementasi final.
13. Mengklaim testing berhasil tanpa menjalankannya.
14. Melakukan perubahan database produksi tanpa persetujuan.
15. Melakukan deployment produksi tanpa persetujuan.
16. Menutupi error atau mengabaikan kegagalan test.
17. Mengubah keselamatan controller demi kemudahan aplikasi.

## 20. FORMAT LAPORAN PEKERJAAN CODEX

Setelah setiap pekerjaan, Codex wajib melaporkan:

- **Pekerjaan:** apa yang dikerjakan.
- **File dibuat:** daftar file baru.
- **File diubah:** daftar file yang dimodifikasi.
- **Implementasi:** fungsi/modul yang dibuat.
- **Testing:** test dijalankan, PASS, FAIL, dan yang belum dilakukan.
- **Temuan:** bug, risiko, konflik, atau TBD.
- **Status:** COMPLETED, COMPLETED WITH LIMITATIONS, BLOCKED, NEEDS APPROVAL, atau NOT STARTED.
- **Langkah berikutnya:** pekerjaan berdasarkan dependensi.

Jangan menyatakan selesai jika bagian penting belum diimplementasikan.

## 21. TARGET AKHIR PROYEK

Hasil akhir harus memastikan:
1. Server Application dapat diinstal dan dijalankan.
2. Backend dan PostgreSQL berjalan stabil.
3. Dashboard berfungsi.
4. Cashier berfungsi.
5. Hardware Service berfungsi.
6. Gate In dan Gate Out bekerja sesuai alur.
7. Tarif dihitung dengan benar.
8. Pembayaran tervalidasi.
9. Membership dan exemption berfungsi.
10. User dan permission berjalan sesuai aturan.
11. Gate authorization aman.
12. Audit log dapat ditelusuri.
13. Monitoring dan incident berjalan.
14. Backup dan restore berhasil diuji.
15. Integritas transaksi terjaga.
16. Sistem tetap beroperasi tanpa internet selama infrastruktur lokal sehat.
17. Kegagalan layanan pusat menghasilkan perilaku Fail-Safe.
18. Acceptance test kritis lulus.
19. Instalasi dan penggunaan operasional diverifikasi.

## 22. INSTRUKSI AWAL UNTUK CODEX

Ketika pertama kali membuka repository:

**STEP 1 — READ**  
Baca AGENTS.md, PRD.md, TECHNICAL-SPEC.md, DATABASE-SCHEMA.md, dan dokumen keputusan tambahan yang tersedia.

**STEP 2 — AUDIT**  
Periksa seluruh repository dan identifikasi kondisi aktual.

**STEP 3 — RECONCILE**  
Bandingkan repository dengan baseline dan keputusan terbaru.

**STEP 4 — REPORT**  
Buat laporan struktur repository, teknologi, komponen tersedia/belum tersedia, konflik baseline, risiko, blocker, dan urutan implementasi yang direkomendasikan.

**STEP 5 — WAIT FOR APPROVAL**  
Jangan mengubah baseline, melakukan migrasi database produksi, atau deployment produksi tanpa persetujuan.

Setelah audit awal diterima, lanjutkan implementasi secara bertahap berdasarkan milestone.

---

## FINAL DIRECTIVE

Bangun D’FIXER PARKING berdasarkan baseline yang telah disetujui.

Prioritaskan:
1. Correctness.
2. Data Integrity.
3. Transaction Reliability.
4. Security.
5. Gate Safety.
6. Maintainability.
7. Performance.
8. User Experience.

Jangan mengorbankan keamanan, integritas pembayaran, atau keselamatan gate demi mempercepat coding.

**DECIDE ONCE — DOCUMENT ONCE — IMPLEMENT — TEST — VERIFY.**

Tujuan akhir bukan sekadar menghasilkan source code, tetapi menghasilkan sistem parkir yang benar-benar dapat dioperasikan dan dipertanggungjawabkan.

**END OF AGENTS.md**
