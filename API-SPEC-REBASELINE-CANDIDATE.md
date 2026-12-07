# D’FIXER PARKING — SPESIFIKASI API KANDIDAT REBASELINE

**Status:** KANDIDAT — BELUM DISETUJUI — BELUM DIKUNCI\
**Sumber:** API-SPEC.md (draft rekonstruksi) dan API-P0-CONSOLIDATION-ADDENDUM.md (working addendum)\
**Cakupan crosswalk:** RBL-API-001 sampai RBL-API-106 dan RBL-API-ADD-001 sampai RBL-API-ADD-015

> Dokumen ini membawa seluruh kebutuhan dari draft API dan addendum yang tersedia agar tidak ada kebutuhan atau kesenjangan yang hilang. API-SPEC sumber belum siap untuk OpenAPI. Label persetujuan di dalam sumber hanya berlaku pada cakupan yang dicatat di REBASELINE-CROSSWALK.md; DTO, permission, penyimpanan, kontrak perangkat/provider, dan OpenAPI tetap berstatus kandidat atau terbuka sesuai sumber. Dokumen ini bukan kontrak API final.

---

# D’FIXER PARKING — KONTRAK API DAN INTEGRASI
## Spesifikasi API dan Pemetaan API–Database — Draft Konsolidasi v0.1

> **STATUS DOKUMEN KONSOLIDASI: DRAFT UNTUK AUDIT — BELUM DIKUNCI.**
> Paket ini merupakan penyusunan ulang dari artefak Library dan keputusan yang tercatat dalam history percakapan. Ini bukan salinan verbatim dokumen asli yang pernah disetujui. Baseline PRD v1.0, TECHNICAL-SPEC v1.0, dan DATABASE-SCHEMA v1.0 tetap menjadi acuan keputusan sampai rekonsiliasi dan persetujuan konsolidasi selesai.
> Keputusan berstatus DISETUJUI tetap dipertahankan; usulan dan TBD tidak dinaikkan statusnya. Paket dokumentasi ini tidak mencakup migrasi database, perubahan kode, atau deployment.

# D'FIXER PARKING — SPESIFIKASI API

**File:** `API-SPEC.md`\
**Versi:** 0.6 — Addendum Kontrak API Claim Gate Out P0-03 (draft)\
**Tanggal:** 30 November 2026\
**Status:** DRAFT — P0-01..P0-10 disetujui secara konseptual menurut Decision Register v0.4 (2 Desember 2026); dokumen belum dikunci dan pemeriksaan baseline tetap diperlukan.

> Dokumen ini mengonsolidasikan rancangan API dan memperbaiki temuan audit
> API-AUD-01 sampai API-AUD-08. Dokumen ini bukan salinan verbatim seluruh percakapan dan
> tidak otomatis menggantikan PRD v1.0, TECHNICAL-SPEC v1.0, atau
> DATABASE-SCHEMA v1.0 yang telah dikunci. Jika terdapat konflik,
> dokumen baseline yang telah disetujui tetap menjadi acuan. Keputusan
> yang belum ditetapkan ditandai TBD.

> **CHANGE-001 (disetujui 29 November 2026):** Semua fitur saldo/deposit member dan endpoint saldo/top-up/debit/penyesuaian dihapus. Membership bulanan/tahunan, pendaftaran/perpanjangan oleh Admin, QR/RFID, beberapa kendaraan per member, satu sesi aktif lintas kendaraan, dan pemeriksaan masa berlaku di Gate Out tetap dipertahankan.

> **Status P0 terkini:** Decision Register v0.4 (2 Desember 2026) menyatakan P0-01 sampai P0-10 disetujui secara konseptual; label DIUSULKAN/BELUM DISETUJUI pada bagian yang lebih lama merekam status saat draft tersebut dibuat. Persetujuan ini tidak mengesahkan DDL, DTO/OpenAPI, permission, protokol perangkat, atau migration.

## 1. Tujuan dan prinsip arsitektur

D'FIXER PARKING adalah sistem parkir semi-manless untuk satu lokasi
fisik dengan pendekatan local-first/offline-first. Local Server dan
PostgreSQL merupakan sumber kebenaran utama. Internet bukan dependensi
operasi inti selama Local Server, Backend, database, dan LAN lokal
sehat.

Prinsip: - Backend merupakan otoritas tunggal untuk aturan bisnis,
transaksi, tarif, pembayaran, otorisasi, dan status resmi. - Dashboard,
Cashier, Server Application, Hardware Service, dan controller tidak
boleh membuat keputusan bisnis di luar kewenangannya. - Tidak ada
Limited Offline Mode atau antrean transaksi offline per kasir. - Jika
komponen inti (Local Server, Backend API, PostgreSQL, atau LAN inti)
gagal, seluruh gate menghentikan transaksi baru. - Jika
perangkat/peripheral/workstation tertentu gagal sementara layanan pusat
sehat, isolasi hanya gate terkait. - Controller menyelesaikan siklus
keselamatan yang telah diterima sesuai desain interlock fisik. - Histori
transaksi, pembayaran, refund, audit, perangkat, dan command harus dapat
ditelusuri.

## 2. Komponen sistem dan protokol

Komponen: 1. Server Application --- GUI administrasi server, database,
service, perangkat, backup, log, dan jaringan. 2. Backend API ---
ASP.NET Core/C#; otoritas aturan bisnis. 3. PostgreSQL --- database
pusat. 4. Dashboard --- Web dan Desktop. 5. Cashier Application --- Web
dan Desktop berbasis Electron, React, TypeScript. 6. Gate In Controller
--- controller Gate In berkomunikasi langsung dengan Local Server dan
tidak memerlukan Cashier PC atau Hardware Service per Gate In. 7. Gate
Out Hardware Service --- .NET Worker Service pada setiap Cashier PC
untuk menjembatani Backend dengan perangkat/controller Gate Out. 8.
Eclipse Mosquitto --- MQTT broker untuk perangkat/service yang
mendukungnya. 9. Local File Storage --- foto dan lampiran; database
menyimpan metadata/path.

REST digunakan untuk transaksi, pembayaran, tarif, konfigurasi, laporan,
dan query. WebSocket untuk pembaruan UI real-time. MQTT untuk
telemetri/event/command perangkat yang mendukungnya. Perangkat dapat
memakai USB, Serial, Ethernet, driver, atau SDK melalui HAL dan Hardware
Service. Tidak semua perangkat wajib memakai MQTT.

## 3. Standar API umum

Prefix REST: `/api/v1`. Payload JSON UTF-8. Waktu menggunakan ISO 8601
dengan zona waktu eksplisit. Setiap request/response yang relevan
membawa correlation ID. Resource memakai ID unik.

Kontrak umum versi 0.2:
- JSON UTF-8; properti menggunakan `camelCase`; ID memakai UUID/opaque ID.
- Timestamp RFC 3339/ISO 8601 dengan offset eksplisit; penyimpanan waktu
  server menggunakan UTC dan zona tampilan mengikuti konfigurasi lokasi.
- Nilai uang memakai integer satuan Rupiah (IDR), bukan floating point;
  field nominal tidak boleh menggunakan pecahan biner.
- Collection memakai `page`, `pageSize`, `sort`, `filter` sesuai endpoint;
  default `pageSize=25`, maksimum awal 100 (dapat dikonfigurasi).
- Respons list mengembalikan `items` dan `pagination`.
- Mutasi mengembalikan resource/result yang telah dipersist, bukan hanya
  echo request.
- Batas payload, upload, timeout, dan retention rate limit ditetapkan
  melalui konfigurasi operasional sebelum production.

HTTP status: - 200 berhasil; 201 resource dibuat; 202 diterima/asinkron;
204 berhasil tanpa body. - 400 request tidak valid; 401 belum
terautentikasi; 403 tidak berizin; 404 tidak ditemukan. - 409 konflik
state/duplikasi/concurrency; 412 version/precondition tidak cocok; 422
aturan domain tidak terpenuhi. - 429 rate limit; 500 kesalahan internal;
503 layanan/dependensi tidak tersedia.

Error response tidak boleh membocorkan stack trace, secret, token, query
sensitif, atau detail internal.

## 4. Autentikasi, sesi, dan otorisasi

Gunakan pendekatan ASP.NET Core Identity Hybrid: cookie untuk Web dan
token untuk Desktop/service sesuai kebutuhan. Password hash menggunakan
BCrypt sesuai keputusan teknis terdahulu.

Role awal: Super Admin, Admin, Supervisor, Cashier, Operator,
Maintenance Technician. Permission diperiksa di Backend pada setiap
request, termasuk resource scope dan state. Matriks final berada pada
`API-AUTHORIZATION-MATRIX.md` (TBD).

Sesi pengguna: - Satu sesi aktif per pengguna per komputer. - Idle
timeout 10 menit; peringatan pada menit ke-9 dengan tindakan "Tetap
Login". - Timeout tidak diberlakukan selama transaksi aktif sesuai
kebijakan. - Sesi dicabut di Backend dan dicatat di audit.

Device/service identity terpisah dari user identity. Device Token
dan/atau mTLS dipilih sesuai desain final. Identitas unik, scope
terbatas, dapat dirotasi/dicabut. MQTT anonymous access dilarang; ACL
per identitas. Secret tidak pernah ditulis ke log. Algoritma, key
storage, sertifikat, dan rotasi: TBD.

## 5. API transaksi parkir dan tiket

Entitas utama: Parking Transaction, Ticket, Vehicle, Entry Gate, Exit
Gate, Payment, Refund, Operator/Cashier, Evidence, Audit Event.
Transaksi menyimpan Entry Gate ID dan Exit Gate ID. Gate yang
disabled/retired tetap muncul di histori.

### 5.1 Gate In

1.  Sensor 1 mendeteksi kendaraan.
2.  Tombol tiket aktif hanya saat kendaraan terdeteksi.
3.  Pengunjung menekan tombol.
4.  Backend memvalidasi gate dan membuat transaksi serta tiket unik.
5.  Printer thermal 80 mm mencetak tiket/barcode.
6.  Camera Service mengambil foto; ANPR opsional.
7.  Gate hanya mendapat otorisasi buka setelah tiket berhasil dibuat dan
    hasil cetak dapat dipastikan sesuai mekanisme verifikasi yang
    disepakati.
8.  Sensor 2 merupakan modul keselamatan mandiri untuk deteksi
    kendaraan/penutupan.

**No Successful Ticket = No Automatic Gate Opening.**

Printer READY bukan bukti fisik tiket tercetak. Jika hasil cetak tidak
diketahui, rekonsiliasi dulu; jangan membuat tiket baru secara membabi
buta. Kamera/ANPR gagal tidak otomatis memblokir Gate In. Printer,
Sensor 1, controller, atau komponen wajib yang gagal mengisolasi gate
terkait.

Jika tiket tercetak tetapi kendaraan tidak masuk, Operator berwenang
dapat membatalkan dengan alasan; barcode dinonaktifkan dan seluruh
histori dipertahankan.

### 5.2 Gate Out

Kasir memasukkan plat dan scan barcode. Backend memvalidasi tiket dan
menghitung biaya dari snapshot tarif. Kamera mengambil foto keluar
(kebijakan saat kamera gagal masih TBD). Pengunjung membayar. Backend
memverifikasi pembayaran atau exception resmi, lalu mengirim otorisasi
pembukaan ke controller. Setelah siklus keluar terverifikasi, transaksi
diselesaikan dan tiket tidak dapat dipakai ulang.

**No Verified Payment = No Automatic Gate Opening**, kecuali exception
resmi yang diotorisasi dan diaudit.

ANPR opsional. Plat tidak cocok memberi peringatan, bukan otomatis
membatalkan tiket. Jika ANPR gagal, input manual diperbolehkan sesuai
kebijakan. Barcode duplikat setelah exit dilarang.

### 5.3 State konseptual

`CREATED`, `PRINT_PENDING`, `ISSUED`, `ACTIVE`, `EXIT_PROCESSING`,
`COMPLETED`, `CANCELLED`, `RECOVERY_REVIEW`. State final dan transisi legal harus diselaraskan dengan database dan
state machine final.

Endpoint rancangan (status per keputusan 30 November 2026):

- `POST /api/v1/parking-transactions`
- `GET /api/v1/parking-transactions/{transactionId}`
- `GET /api/v1/parking-transactions`
- `POST /api/v1/parking-transactions/{transactionId}/issue-ticket`
- `POST /api/v1/parking-transactions/{transactionId}/cancel`
- `POST /api/v1/parking-transactions/{transactionId}/claim` — GO-R01 acquire
- `GET /api/v1/parking-transactions/{transactionId}/claim` — GO-R02 status
- `POST /api/v1/parking-transactions/{transactionId}/claim/renew` — renew GO-R03 (**DISETUJUI — hanya method/path**)
- `POST /api/v1/parking-transactions/{transactionId}/release-claim` — GO-R04 release
- `POST /api/v1/parking-transactions/{transactionId}/complete` — kandidat transisi internal Backend setelah trusted passage evidence; bukan public cashier endpoint
- `POST /api/v1/tickets/validate`
- `GET /api/v1/tickets/{ticketId}`

Kandidat B `POST /api/v1/gate-out-claims/{claimId}/heartbeat` tidak dipilih dan tidak boleh dipublikasikan sebagai alias. Persetujuan GO-R03 hanya mencakup method/path; DTO, header/token, response/error, permission, rate limit, OpenAPI, dan pemetaan DB fisik tetap TERBUKA. Seluruh route lain tetap draft sampai kontrak dan otorisasi disetujui.

## 6. Tarif dan penetapan harga

Dukungan: tarif progresif/bertingkat dan berulang; kategori kendaraan;
dua grace period terpisah (entry dan billing); konfigurasi grace period
aktif/nonaktif, durasi, penerapan awal atau setiap 24 jam; daily cap
dalam jendela 24 jam sejak masuk (bukan hari kalender); lifetime cap;
perilaku setelah 24 jam (reset/continue); partial block aktual atau
dibulatkan penuh; snapshot tarif saat masuk.

Backend menghitung biaya. Formula, urutan aturan, rounding, timezone,
dan test vector: TBD. Perubahan tarif tidak mengubah snapshot transaksi
lama.

Endpoint: - `GET /api/v1/tariffs` - `POST /api/v1/tariffs` -
`GET /api/v1/tariffs/{tariffId}` - `PUT /api/v1/tariffs/{tariffId}` -
`POST /api/v1/tariffs/{tariffId}/activate` -
`POST /api/v1/tariffs/{tariffId}/deactivate` -
`POST /api/v1/pricing/quote`

## 7. Membership dan identifikasi anggota

Jenis paket membership yang didukung: bulanan dan tahunan. Pendaftaran
serta perpanjangan hanya dilakukan Admin; auto-renew tidak termasuk
baseline. Tidak ada akun saldo/deposit member, top-up, debit saldo,
pembayaran parkir menggunakan saldo member, atau balance adjustment.
Pembayaran biaya pendaftaran/perpanjangan dicatat sebagai pembayaran
perusahaan melalui alur payment yang berlaku dan bukan sebagai saldo
tersimpan milik member.

Seorang member dapat memiliki banyak kendaraan, tetapi hanya satu sesi
parkir membership aktif lintas seluruh kendaraannya pada satu waktu.
Identifikasi: QR statis/dinamis, RFID, ANPR opsional, dan plat manual.
Tanpa QR/RFID, gunakan tiket biasa dan lookup manual sesuai izin. QR
dikelola Admin; reissue dinamis manual dan QR lama dicabut.
Auto-rotation tidak termasuk keputusan awal. QR di level member atau
kendaraan masih TBD.

Jika membership kedaluwarsa saat kendaraan masih parkir, membership
tidak memberi hak bebas biaya pada Gate Out; tarif publik berlaku sesuai
aturan tarif. Masa berlaku subscription dan status membership diverifikasi
oleh Backend saat Gate Out. Membership dan fee exemption tidak boleh
menghasilkan double discount.

Endpoint: `GET/POST /api/v1/members`,
`GET/PUT /api/v1/members/{memberId}`,
`POST /api/v1/members/{memberId}/renew`,
`POST /api/v1/members/{memberId}/vehicles`,
`POST /api/v1/members/{memberId}/identifiers`,
`POST /api/v1/membership-sessions/validate`.
Tidak ada endpoint balance, top-up, debit, atau balance-adjustment.


#### Skenario penerimaan membership

1. Subscription bulanan/tahunan aktif: member yang teridentifikasi dan kendaraannya terhubung dapat divalidasi sebagai member saat Gate In.
2. Subscription tidak aktif atau telah kedaluwarsa sebelum Gate In: Backend tidak menerbitkan hak membership; kendaraan mengikuti alur parkir umum/tiket biasa.
3. Subscription kedaluwarsa saat kendaraan masih parkir: Gate Out menggunakan tarif publik; tidak ada saldo member yang diperiksa atau didebit.
4. Dua kendaraan milik member yang sama mencoba membuka sesi membership bersamaan: hanya satu reservasi/sesi yang berhasil; request kedua ditolak secara konsisten oleh Backend/database.
5. Kendaraan dari dua member berbeda dapat memiliki sesi aktif masing-masing sesuai aturan kapasitas/gate.
6. Renewal hanya dapat dilakukan Admin; renewal tidak aktif/dianggap lunas sebelum payment pendaftaran/perpanjangan memenuhi status verifikasi yang diwajibkan.
7. Retry renewal dengan idempotency key dan payload sama tidak membuat subscription atau payment ganda; key sama dengan payload berbeda ditolak.
8. Tidak ada route, DTO, permission, event, atau laporan yang menyediakan member balance, top-up, debit, atau balance adjustment.

## 8. Hak khusus dan pembebasan biaya

Jenis: privilege terdaftar dan one-time waiver. Cashier mengajukan
dengan alasan; Supervisor menyetujui; Admin memiliki kewenangan sesuai
matriks. Emergency role/limit dan post-event review harus ditetapkan.

Jika membership dan exemption sama-sama berlaku, Admin menentukan
prioritas; tidak ada double discount. Riwayat plat lama/baru
dipertahankan. Snapshot menyimpan tarif normal dan nilai waiver sebagai
informasi; waived amount bukan revenue. Pendapatan transaksi yang
sepenuhnya dibebaskan adalah Rp0.

Endpoint: - `GET/POST /api/v1/privileges` -
`PUT /api/v1/privileges/{privilegeId}` - `POST /api/v1/waivers` -
`POST /api/v1/waivers/{waiverId}/approve` -
`POST /api/v1/waivers/{waiverId}/reject` -
`GET /api/v1/vehicles/{vehicleId}/plate-history`

## 9. Pembayaran dan pengembalian dana

Cash wajib. QRIS/e-wallet/debit/kredit/EDC opsional sesuai integrasi
yang tersedia. Pembayaran non-cash dianggap berhasil hanya setelah
diverifikasi dari sumber terpercaya. Pembayaran UNKNOWN bukan sukses dan
gate tetap tertutup. Cash mencatat jumlah diterima dan kembalian;
pembayaran kurang tidak dapat diselesaikan. Retry tidak boleh
menghasilkan pembayaran ganda.

Lifecycle payment (terpisah dari refund): `PENDING`, `PROCESSING`,
`SUCCEEDED`, `FAILED`, `UNKNOWN`, `CANCELLED`, `REVERSED`.
Siklus hidup refund terpisah: `REQUESTED`, `PENDING_APPROVAL`, `APPROVED`,
`REJECTED`, `EXECUTION_PENDING`, `EXECUTING`, `SETTLEMENT_UNKNOWN`,
`SETTLED`, `FAILED`, `CANCELLED`, `RECONCILIATION_REQUIRED`.
Ringkasan refund agregat (mis. partially refunded/refunded) adalah hasil
perhitungan atas refund yang terverifikasi, bukan state payment yang
menimpa status pembayaran asli.

Refund method policy dapat dikonfigurasi Admin: metode asal wajib atau
metode lain yang disetujui. Refund mencatat payment asal, metode asal,
metode aktual, jumlah, alasan, requester, approver, waktu, status
eksekusi, dan bukti settlement. Refund belum selesai sebelum settlement
aktual diverifikasi. Pending/failed tetap terlihat untuk rekonsiliasi.

Endpoint: - `POST /api/v1/payments` -
`GET /api/v1/payments/{paymentId}` -
`POST /api/v1/payments/{paymentId}/verify` -
`POST /api/v1/payments/{paymentId}/cancel` -
`POST /api/v1/payments/{paymentId}/reconcile` - `POST /api/v1/refunds` -
`POST /api/v1/refunds/{refundId}/approve` -
`POST /api/v1/refunds/{refundId}/execute` -
`POST /api/v1/refunds/{refundId}/verify-settlement`

## 10. Shift kasir dan rekonsiliasi keuangan

Shift mencatat opening float, expected/actual cash, selisih, transaksi,
pembayaran, pengeluaran, review Supervisor, dan approval Admin sesuai
izin. Pengeluaran dapat berasal dari Kas Shift (mengurangi saldo shift)
atau Kas Operasional Perusahaan (terpisah).

Endpoint: - `POST /api/v1/cashier-shifts/open` -
`GET /api/v1/cashier-shifts/{shiftId}` -
`POST /api/v1/cashier-shifts/{shiftId}/close` -
`POST /api/v1/cashier-shifts/{shiftId}/count` -
`POST /api/v1/cashier-shifts/{shiftId}/submit-review` -
`POST /api/v1/cashier-shifts/{shiftId}/approve` -
`POST /api/v1/cashier-shifts/{shiftId}/reject` -
`POST /api/v1/operational-expenses`

Koreksi keuangan dibuat sebagai event baru yang tertaut, bukan mengubah
histori secara diam-diam.

## 11. Dashboard, pelaporan, dan pemantauan

Delapan kelompok laporan: revenue, payment methods, cashier shifts,
operational cash, membership, expenses, reconciliation, audit. Periode
harian/mingguan/bulanan/tahunan/custom. Format Dashboard/PDF/XLSX/CSV.
Akses berdasarkan role.

Status review: `PENDING`, `UNDER_REVIEW`, `WAITING_APPROVAL`,
`APPROVED`, `REJECTED`, `RESOLVED`.

Endpoint: - `GET /api/v1/dashboard/summary` -
`GET /api/v1/dashboard/operations` - `POST /api/v1/reports` -
`GET /api/v1/reports/{reportId}` -
`GET /api/v1/reports/{reportId}/download` -
`GET /api/v1/reconciliation` -
`POST /api/v1/reconciliation/{id}/review` -
`POST /api/v1/reconciliation/{id}/approve`

Laporan berat dapat berjalan asinkron. Batas ekspor dan retensi hasil:
TBD.

## 12. Peringatan, insiden, dan notifikasi

Tingkat keparahan `INFO`, `WARNING`, `ERROR`, `CRITICAL`; status `NEW`,
`ACKNOWLEDGED`, `RESOLVED`. Status ACKNOWLEDGED bukan RESOLVED. ERROR/CRITICAL
aktif sampai diperbaiki dan diverifikasi sesuai kebijakan. Deduplikasi
berlaku untuk insiden aktif yang sama; kejadian setelah resolve dibuat
baru dan ditautkan.

Notifikasi kritis harus memiliki penerima berwenang. Telegram/WhatsApp
opsional jika internet/provider tersedia. Pengiriman, gagal, retry, dan
acknowledgment dicatat. Mute/acknowledge tidak menghapus alert.

Endpoint: - `GET /api/v1/alerts` - `GET /api/v1/alerts/{alertId}` -
`POST /api/v1/alerts/{alertId}/acknowledge` -
`POST /api/v1/alerts/{alertId}/resolve` - `GET/POST /api/v1/incidents` -
`POST /api/v1/incidents/{incidentId}/assign` -
`POST /api/v1/notifications/test`

## 13. Pemeliharaan, work order, dan aset

Dukungan preventive schedule, checklist, reminder, work order,
assignment teknisi, planned downtime, work log, komponen diganti,
kalender, dan usage. Teknisi menutup inspeksi rutin sesuai kewenangan.
Perbaikan/penggantian komponen dapat memerlukan verifikasi Supervisor.
Gate kembali aktif hanya setelah tes fungsi dan keselamatan.

Asset registry menyimpan brand/model/serial, acquisition/installation
date, warranty, expected lifespan, vendor, movement, replacement.
Lampiran bukti work order diperbolehkan.

Endpoint: - `GET/POST /api/v1/assets` -
`GET/PUT /api/v1/assets/{assetId}` -
`POST /api/v1/maintenance-schedules` - `POST /api/v1/work-orders` -
`POST /api/v1/work-orders/{workOrderId}/assign` -
`POST /api/v1/work-orders/{workOrderId}/start` -
`POST /api/v1/work-orders/{workOrderId}/complete` -
`POST /api/v1/work-orders/{workOrderId}/verify`

## 14. Backup, pemulihan, dan pemulihan data

Strategi hybrid: logical backup `pg_dump`/`pg_restore`; physical backup
tool TBD; salinan lokal dan media eksternal HDD/SSD atau NAS; cloud
opsional. Retensi rancangan: harian 30 hari, bulanan 12 bulan, backup
penting dapat permanen. Restore memerlukan preflight, authorization,
backup validation, target, result, dan post-restore verification. Uji
restore wajib; file backup saja bukan bukti dapat dipulihkan.

Endpoint: - `POST /api/v1/backups` - `GET /api/v1/backups` -
`GET /api/v1/backups/{backupId}` -
`POST /api/v1/backups/{backupId}/verify` -
`POST /api/v1/restores/preflight` - `POST /api/v1/restores` -
`GET /api/v1/restores/{restoreId}`

Target pemulihan baseline: **RPO maksimum 15 menit** dan **RTO maksimum
24 jam**. Target wajib dibuktikan melalui uji backup/restore dan simulasi
pemulihan. Physical backup tool, WAL/PITR final, encryption, serta
mekanisme off-site tetap TBD pada desain teknis/operasional; TBD tersebut
tidak membatalkan target RPO/RTO.

## 15. Konfigurasi dan pengaturan sistem

Konfigurasi mencakup sistem, gate, tarif, device, service, notifikasi,
dan policy. Setiap perubahan memerlukan permission, revision/version,
concurrency check, before/after aman, actor, alasan, waktu, correlation
ID, dan rollback bila aman. Secret tidak dikembalikan ke klien.
Perubahan yang memengaruhi transaksi aktif harus memiliki aturan
efektif.

Endpoint: - `GET /api/v1/settings` - `GET /api/v1/settings/{key}` -
`PUT /api/v1/settings/{key}` - `GET /api/v1/configuration-versions` -
`POST /api/v1/configuration-versions/{versionId}/rollback`

## 16. Pembaruan aplikasi dan deployment

Kompatibilitas diperiksa lintas Server/Backend, Dashboard, Cashier,
Hardware Service, firmware/controller, MQTT schema, dan database schema.

Alur: notifikasi rilis → preflight → pastikan transaksi aman →
backup/verify → Admin approval → update sesuai dependensi → health/smoke
test → rollback jika gagal → audit.

Endpoint: - `GET /api/v1/system/versions` - `GET /api/v1/releases` -
`POST /api/v1/deployments/preflight` -
`POST /api/v1/deployments/{deploymentId}/approve` -
`POST /api/v1/deployments/{deploymentId}/execute` -
`POST /api/v1/deployments/{deploymentId}/rollback` -
`GET /api/v1/deployments/{deploymentId}`

Menutup Server GUI tidak boleh menghentikan Backend/database/service OS.

## 17. Jejak audit dan kepatuhan

Audit memuat actor/service, action, jenis/ID resource, before/after yang aman,
alasan, sumber aplikasi/perangkat, timestamp, hasil, correlation ID, dan approver.
Audit mencakup transaksi, payment/refund, waiver, membership,
konfigurasi, gate/device/credential, session, backup/restore, update,
recovery. Audit tidak dapat diubah/dihapus melalui operasi normal.
Secret/password/token tidak boleh dicatat.

Endpoint: - `GET /api/v1/audit-events` -
`GET /api/v1/audit-events/{eventId}` - `POST /api/v1/audit-events/export`

### 17.1 Kontrak audit event — P0-01 (usulan)

Audit merupakan resource hanya-baca dari sisi API. Backend menulis record melalui audit writer internal; client tidak boleh membuat, mengubah, atau menghapus record audit.

**Endpoint baca:**
- `GET /api/v1/audit-events` — daftar dengan filter `from`, `to`, `actorType`, `actorId`, `actionCode`, `resourceType`, `resourceId`, `resultStatus`, `correlationId`, `requestId`, `pageSize`, dan cursor.
- `GET /api/v1/audit-events/{eventId}` — detail satu event.
- `POST /api/v1/audit-events/export` — membuat export asynchronous yang terotorisasi; hasil export memiliki operation ID, audit trail tersendiri, expiry/access policy, dan tidak mengembalikan file publik permanen.

**Permission:**
- `audit.read`: melihat event sesuai cakupan yang ditetapkan.
- `audit.export`: membuat/mengunduh export.
- `audit.investigate.sensitive`: melihat field before/after yang lebih rinci bila diizinkan kebijakan.
Tidak ada permission `audit.create`, `audit.update`, atau `audit.delete` untuk aplikasi operasional.

**DTO ringkas (representatif):**
```json
{
  "eventId": "uuid",
  "occurredAt": "2026-11-29T10:15:00Z",
  "recordedAt": "2026-11-29T10:15:00Z",
  "actor": {
    "type": "USER",
    "id": "uuid",
    "workstationId": "uuid"
  },
  "actionCode": "payment.verify",
  "resource": {
    "type": "payment",
    "id": "uuid"
  },
  "resultStatus": "SUCCEEDED",
  "reasonCode": null,
  "reason": null,
  "sourceApp": "cashier",
  "correlationId": "uuid",
  "causationEventId": null,
  "before": null,
  "after": {
    "status": "VERIFIED"
  },
  "metadata": {
    "schemaVersion": 1
  }
}
```

DTO tersebut hanya contoh kontrak logis; field before/after disaring berdasarkan allowlist dan permission. Secret, token, password, PIN, credential, data kartu, dan payload mentah tidak boleh dikembalikan.

**Perilaku:**
- Hasil daftar memakai cursor pagination stabil dengan urutan `recordedAt DESC, id DESC`; batas page size default 50 dan maksimum 200 (final angka dapat disesuaikan setelah uji).
- Waktu filter wajib offset-aware; Backend normalisasi ke UTC.
- Filter resource/action harus exact atau prefix yang dibatasi, bukan arbitrary SQL/JSON path.
- Export harus asynchronous bila hasil besar; akses export dan download diaudit.
- Endpoint detail/list tidak pernah mengubah record. Tidak ada `PUT`, `PATCH`, atau `DELETE` untuk audit event.
- Jika audit insert gagal pada mutasi sensitif, perubahan domain rollback. Kegagalan audit untuk aktivitas denied/failed dicatat melalui fallback operasional dan memicu alert; tidak boleh menghilangkan kegagalan secara diam-diam.
- Audit read/export harus mencatat actor, filter/cakupan, result, dan correlation ID tanpa mencatat data sensitif berlebihan.

**Status:** Kontrak konseptual P0-01; role matrix rinci, batas retensi fisik, dan response error final masih perlu ditetapkan sebelum OpenAPI.

## 18. Integrasi eksternal

Integrasi potensial: payment gateway, QRIS/e-wallet/EDC, notification,
ANPR, camera, printer, scanner, controller. Setiap integrasi mempunyai
identity/configuration, protocol/version, health, timeout/retry,
idempotency/correlation, audit, disconnect/recovery procedure. Provider
eksternal tidak boleh mengubah state transaksi tanpa verifikasi Backend.
Internet bukan dependensi operasi inti lokal.

## 19. Keamanan API dan perlindungan data

Kontrol minimum: Backend authentication/authorization, CSRF untuk cookie
auth, CORS allowlist, rate limit, schema/input validation,
SQLi/XSS/command injection/path traversal/parameter tampering/mass
assignment/deserialization protection, TLS sesuai konfigurasi, MQTT
auth+ACL, replay protection, file upload/download validation, safe error
responses, secret management, security audit.

Replay protection menggunakan message/command ID, sender/target,
timestamp, expiry, dan processing status. Rate limit, algoritma
kriptografi, key management, TLS policy, certificate lifecycle: TBD.

Keselamatan bisnis tidak dapat dilewati: tiket sukses sebelum Gate In
open; pembayaran terverifikasi sebelum Gate Out open kecuali exception
resmi; command UNKNOWN tidak blind retry.

## 20. Strategi pengujian dan penerimaan

Jenis test: unit, API integration, contract/OpenAPI, E2E, hardware
simulation/test bench, physical hardware, security, database integrity,
concurrency/idempotency, load/stress/spike/endurance, failure
injection/recovery, regression.

Skenario wajib: Gate In normal; printer gagal/hasil tidak pasti; Sensor
1/Sensor 2; kamera/ANPR gagal; Gate Out scan/tarif/cash/noncash; payment
UNKNOWN/duplikat; refund tertunda/gagal/selesai; debit saldo membership
secara bersamaan; persetujuan waiver; shift/rekonsiliasi;
Backend/PostgreSQL/MQTT/LAN/Hardware Service/controller/Cashier PC
failure; restart/crash; authorization/audit/replay/rate limit.
Defect KRITIS/TINGGI harus diselesaikan sebelum produksi, kecuali risiko
diterima secara formal. Target kinerja dan tool: TBD.

## 21. Pemberian versi dan pengelolaan perubahan

REST major version memakai `/api/v{major}`. Klasifikasi non-breaking,
breaking, dan behavioral change. Compatibility matrix mencakup seluruh
aplikasi, service, firmware, MQTT/WebSocket schema, database.
MQTT/WebSocket envelope mempunyai `schemaVersion`. DB migration
menggunakan expand-and-contract bila sesuai. Deprecation memerlukan
notice dan sunset policy. Change Request mencakup impact, approval,
test, deployment, rollback, audit.

## 22. Dokumentasi dan serah terima untuk pengembang

Dokumen pendukung: - `API-OPENAPI.yaml` - `API-ERROR-CATALOG.md` -
`API-AUTHORIZATION-MATRIX.md` - `API-EVENT-CATALOG.md` -
`MQTT-PROTOCOL.md` - `WEBSOCKET-EVENTS.md` - `API-CHANGELOG.md` -
`API-TEST-PLAN.md` - `API-INTEGRATION-GUIDE.md`

Setiap endpoint wajib memiliki method/path, auth, permission, headers,
params, request/response schema, status/error, business rules,
validation, side effects, idempotency, audit, dependencies, tests.
OpenAPI final belum dibuat karena schema, envelope, permission, state
machine masih perlu konsolidasi.

## 23. Kesiapan operasional dan kesehatan sistem

Lingkungan: development, integration, hardware simulation/test bench,
staging, production. Deployment memerlukan preflight, backup,
compatibility check, Admin approval, post-deployment health check,
rollback.

Health endpoint konseptual: `/health/live`, `/health/ready`,
`/health/dependencies`, `/health/database`, `/health/mqtt`. Health
state: `HEALTHY`, `DEGRADED`, `RECOVERY_MODE`, `CRITICAL`. Monitor
aplikasi, DB, hardware, infrastructure, logs, pending command
reconciliation. Interval dan threshold: TBD.

## 24. Kinerja, skalabilitas, dan kapasitas

Kelompok: Transaksi Kritis, Operasional, Administratif,
Latar Belakang/Pelaporan. Ukur latensi, throughput, error rate, query DB,
CPU/RAM/disk/network, queue depth, hardware command duration. Gunakan
index, pagination, short DB transaction, connection pooling, rate limit,
isolasi background job, reconnect MQTT/WebSocket dengan backoff. Jangan
menahan DB lock saat menunggu hardware/manusia. Laporan berat dapat
asinkron. Target numerik ditentukan setelah uji hardware target; jangan
mengarang SLA.

## 25. Siklus hidup data, retensi, arsip, dan penghapusan

Kategori: financial, transaction, audit, identity, membership,
operational, evidence, reporting, temporary, configuration. Lifecycle
konseptual `CREATED`, `ACTIVE`, `COMPLETED`, `RETAINED`, `ARCHIVED`,
`PENDING_PURGE`, `PURGED`.

Transaksi/financial tidak dihapus normal; koreksi berupa event baru.
Refund tertaut payment asal. Audit dilindungi. Membership expired tidak
otomatis menghapus histori. Device disabled tidak dihapus. Evidence
berada di Local File Storage dan metadata/path di PostgreSQL. Legal hold
menghalangi purge. Archive berbeda dari backup. Purge perlu retention
expiry, dependency check, no legal hold/reconciliation/incident,
backup/archive bila diwajibkan, approval. Retensi legal: TBD.

## 26. Concurrency, konsistensi, dan penguncian

PostgreSQL adalah sumber kebenaran. Terapkan ACID, idempotency, dan penguncian.
Dua kasir tidak boleh memproses tiket yang sama. Payment tidak boleh
double process. Membership active-session reservation/validation harus atomik lintas kendaraan member. Idempotency record
menyimpan key, actor/service, resource, payload fingerprint, status,
result. Key sama/payload sama mengembalikan hasil konsisten; key
sama/payload berbeda ditolak. Optimistic concurrency untuk
config/tariff; pessimistic lock untuk resource kritis jika sesuai.
ETag/If-Match atau version token; konflik 409/412. Claim bukan bukti
transaksi selesai. Jangan menahan DB transaction selama I/O hardware
atau menunggu approval. MQTT dedupe berdasarkan message ID/sender.
Command non-idempotent UNKNOWN wajib reconcile. Isolation level, claim
expiry, lock timeout: TBD.

## 27. Aturan bisnis dan alur validasi

Backend satu-satunya otoritas aturan bisnis; frontend hanya validasi
awal; Hardware Service/controller bukan otoritas bisnis.

Pipeline: parse → authenticate → authorize → schema validate → resource
lookup → domain validate → state validate → concurrency/idempotency → DB
transaction → persist/audit → response/event.

Invariant: tiket berhasil sebelum Gate In open; pembayaran terverifikasi
sebelum Gate Out open kecuali pengecualian; snapshot tarif tidak berubah
diam-diam; hanya ada satu sesi aktif membership lintas kendaraan member; waiver bukan pendapatan; refund
selesai hanya setelah settlement terverifikasi; record keuangan/audit
tidak diubah diam-diam; tidak ada bypass endpoint alternatif.

## 28. HAL dan siklus hidup command perangkat keras

Lapisan: Application → HAL → Hardware Service/Adapter →
Controller/physical device. Perangkat: Sensor 1, Sensor 2 mandiri,
printer 80 mm, camera, ANPR opsional, barcode scanner, ESP32/Arduino
atau controller kompatibel, Gate Out controller.

Gate In Controller berkomunikasi langsung dengan Local Server; tidak
ada Gate In Cashier PC atau Hardware Service per Gate In. Gate Out
menggunakan Hardware Service .NET Worker Service pada masing-masing
Cashier PC. Sensor 2 tetap controller keselamatan independen.

Command state konseptual: `CREATED`, `VALIDATING`, `AUTHORIZED`,
`DISPATCHED`, `RECEIVED`, `EXECUTING`, `SUCCEEDED`, `FAILED`, `TIMEOUT`,
`UNKNOWN`, `CANCELLED`, `EXPIRED`, `RECONCILIATION_REQUIRED`.

Bedakan sent/received/executed/verified. Envelope memuat commandId,
correlationId, target, expiry, schemaVersion. Printer READY bukan bukti
cetak. Sensor 2 independen. Backend memberi otorisasi gate; interlock
controller tetap mandiri. Retry hanya untuk operasi aman/idempotent;
command non-idempotent UNKNOWN tidak boleh blind retry.

## 29. Provisioning perangkat, registrasi, pairing, dan credential

Setiap device/service memiliki Device ID unik; IP/nama/serial saja tidak
cukup. Registry menyimpan type, vendor/model/serial, hardware/firmware
version, gate/service assignment, protocol, capability, status,
timestamps; secret tidak ditampilkan.

Lifecycle: `DISCOVERED`, `REGISTRATION_PENDING`, `APPROVED`,
`PAIRING_PENDING`, `PAIRED`, `CREDENTIAL_ISSUED`, `ACTIVE`, `DISABLED`,
`REVOKED`, `RETIRED`.

Discovery bukan authorization. Registration/pairing perlu verifikasi
kompatibilitas, assignment, konflik, dan approval Admin sesuai
kebijakan.

Credential lifecycle: `PENDING`, `ACTIVE`, `ROTATION_PENDING`,
`EXPIRED`, `DISABLED`, `REVOKED`. Revocation memutus authentication,
MQTT ACL, dan active sessions. Replacement memakai Device ID/credential
baru; histori lama dipertahankan.

## 30. Pemantauan perangkat keras, diagnostik, gangguan, dan pemulihan

Health status: `HEALTHY`, `DEGRADED`, `DISCONNECTED`, `FAULT`,
`MAINTENANCE`, `UNKNOWN`. Monitor device, Hardware Service, controller,
sensors, printer, camera/ANPR, scanner, heartbeat, event, connection,
dan diagnostic yang benar-benar didukung.

Jangan menyimpulkan posisi barrier tanpa feedback controller yang dapat
dipercaya. Bedakan gangguan Hardware Service, host, device, LAN,
Backend.

Fault menyimpan ID, device/gate, code, severity, source, timestamps,
status, command dan incident terkait. Severity `INFO`, `WARNING`,
`ERROR`, `CRITICAL`.

Dampak: - Printer/Sensor 1/controller Gate In gagal: isolasi Gate In
terkait. - Sensor 2 gagal: prosedur keselamatan; aplikasi bukan
pengganti interlock. - Camera Gate In gagal: tidak otomatis memblokir. -
ANPR gagal: manual fallback. - Hardware Service/Cashier PC Gate Out
gagal: isolasi Gate Out terkait. - Scanner gagal: manual input hanya
jika diizinkan. - Backend/PostgreSQL/core LAN gagal: stop transaksi baru
seluruh gate.

Recovery: fault → incident → impact assessment → isolation → diagnosis →
proposed action → authorization → execution → functional test →
verification → resolution → return to service.

Automated recovery hanya tindakan aman dan terdefinisi (mis.
reconnect/restart service sesuai policy). Dilarang auto-open gate,
mutasi payment, membuat tiket baru, menghapus transaksi, force-close
incident, atau blind retry command non-idempotent.

Command reconciliation: `CONFIRMED_SUCCEEDED`, `CONFIRMED_FAILED`,
`PARTIALLY_EXECUTED`, `NOT_EXECUTED`, `STILL_UNKNOWN`,
`MANUAL_REVIEW_REQUIRED`. Restart bukan bukti sehat; lakukan
revalidation/reconciliation.

## 31. Pengelolaan gate, konfigurasi, status operasional, dan siklus hidup

Setiap gate mempunyai Gate ID permanen, Gate Code, nama, tipe In/Out,
lokasi fisik, status, config version, controller/service, timestamps,
dan histori. Satu lokasi dapat memiliki banyak Gate In/Out; jumlah
fleksibel; tidak ada multi-location pada scope awal.

Lifecycle konseptual: `CREATED`, `CONFIGURATION_PENDING`, `CONFIGURED`,
`TESTING`, `READY_FOR_ACTIVATION`, `ACTIVE`, `DEGRADED`,
`OUT_OF_SERVICE`, `MAINTENANCE`, `DISABLED`, `RETIRED`.

Operational state terpisah: `OPERATIONAL`, `OPERATIONAL_WITH_WARNING`,
`DEGRADED`, `OUT_OF_SERVICE`, `MAINTENANCE`, `RECOVERY_REQUIRED`,
`UNKNOWN`.

Config dapat mencakup controller, Hardware Service, sensors, printer,
camera, ANPR, network reference, policy, capability, version. Assignment
history dipertahankan. Aktivasi mensyaratkan konfigurasi valid, device
terdaftar, komunikasi sehat, lulus uji fungsi/keselamatan, tidak ada
gangguan kritis, dan mendapat persetujuan Admin.

Gate In dikendalikan Local Server tanpa Cashier PC; Sensor 1, printer
80mm, Camera Service, ANPR optional, Sensor 2 mandiri.
Printer/Sensor1/controller wajib gagal mengisolasi gate. Gate Out
memakai Cashier app/workstation, Hardware Service di Cashier PC,
scanner, camera, optional ANPR, controller. Backend memverifikasi
payment. Scanner fallback manual hanya jika diizinkan.
Workstation/Hardware Service gagal mengisolasi gate terkait.

Perubahan config harus versioned, memeriksa active transaction/command,
dan menyediakan rollback/recovery bila hasil tidak pasti. Deactivation
memeriksa transaksi/perintah aktif. Maintenance/retirement/replacement
mempertahankan histori. Gate retired tetap muncul pada laporan.

Endpoint: - `GET/POST /api/v1/gates` -
`GET/PUT /api/v1/gates/{gateId}` -
`POST /api/v1/gates/{gateId}/configure` -
`POST /api/v1/gates/{gateId}/activate` -
`POST /api/v1/gates/{gateId}/deactivate` -
`POST /api/v1/gates/{gateId}/isolate` -
`POST /api/v1/gates/{gateId}/maintenance` -
`POST /api/v1/gates/{gateId}/retire` -
`GET /api/v1/gates/{gateId}/devices` -
`GET /api/v1/gates/{gateId}/health` -
`GET /api/v1/gates/{gateId}/history`

## 32. Siklus hidup transaksi parkir, pemulihan, dan penanganan pengecualian

Transaksi, tiket, payment, dan hardware command memiliki state machine
terpisah tetapi saling berkorelasi. State hanya diubah oleh Backend
melalui use case yang sah. Setiap transisi mencatat actor/service,
timestamp, previous/new state, reason bila diperlukan, correlation ID,
dan result. State terminal tidak dibuka kembali diam-diam; koreksi
melalui recovery atau financial event tertaut.

State transaksi konseptual: pre-issue
`CREATED → PRINT_PENDING → ISSUED`; active parking `ACTIVE`; exit
`EXIT_PROCESSING`; terminal `COMPLETED` atau `CANCELLED`; exception
`RECOVERY_REVIEW`. Final states/transitions wajib dicocokkan dengan
schema database.

Guard: - CREATED bukan tiket aktif. - ISSUED hanya setelah hasil issue
dapat dipastikan. - EXIT_PROCESSING mengunci/claim transaksi agar tidak
diproses dua kasir. - COMPLETED perlu financial resolution yang sah dan
exit process verified. - CANCELLED perlu permission/reason; tiket yang
sudah terbit harus invalidated. - RECOVERY_REVIEW jika fakta
fisik/finansial belum pasti.

Recovery cases: 1. Printer mencetak tetapi respons hilang: jangan buat
tiket baru; periksa command, printer, transaction/ticket ID, evidence;
tentukan confirmed success/failure/unknown; unknown masuk manual review.
2. Tiket tercetak tetapi kendaraan tidak masuk: Operator berwenang
membatalkan dengan reason; barcode invalidated; histori dipertahankan.
3. Pembayaran diterima tetapi provider response hilang: payment UNKNOWN;
gate tetap tertutup; inquiry/reconciliation; jangan kirim payment ulang
tanpa idempotency dan status. 4. Cashier PC/Hardware Service putus saat
exit: controller hanya menyelesaikan siklus aman yang diterima; setelah
pulih rekonsiliasi command/transaksi. 5. Local Server/Backend/PostgreSQL
restart: masuk RECOVERY_MODE; validasi DB, transaksi, payment, command,
Hardware Service, controller, gate; transaksi inkonsisten masuk review;
gate menunggu core health/safety check. 6. Barrier terbuka ketika app
crash: controller menyelesaikan safety cycle mandiri; setelah pulih
rekonsiliasi status fisik/command; jangan membuat transaksi pengganti
otomatis.

Exception memuat exception ID, resource terkait, kategori/code,
deskripsi, requester, approver, reason, evidence, waktu, status, hasil
review, audit. Exception tidak boleh melewati payment/safety rules.
Emergency override terpisah, perlu permission, reason, audit, post-event
review.

Endpoint: -
`GET /api/v1/parking-transactions/{transactionId}/lifecycle` -
`GET /api/v1/parking-transactions/{transactionId}/events` -
`POST /api/v1/parking-transactions/{transactionId}/recover` -
`POST /api/v1/parking-transactions/{transactionId}/reconcile` -
`POST /api/v1/parking-transactions/{transactionId}/exceptions` -
`POST /api/v1/exceptions/{exceptionId}/review` -
`POST /api/v1/exceptions/{exceptionId}/approve` -
`POST /api/v1/exceptions/{exceptionId}/resolve` -
`GET /api/v1/commands/{commandId}/reconciliation`

## 33. Kontrak event, WebSocket, dan MQTT

Event memuat `eventId`, `eventType`, `schemaVersion`, `occurredAt`,
`producerId`, `correlationId`, optional `causationId`, `resourceType`,
`resourceId`, dan payload sesuai schema.

Event dapat terkirim ulang; consumer wajib idempotent/dedupe. Event
bukan pengganti state otoritatif Backend. WebSocket untuk UI; saat
reconnect klien mengambil snapshot REST. MQTT topic, QoS, retained
message, expiry, ACL, payload schema: TBD dalam `MQTT-PROTOCOL.md`.
WebSocket event schema: TBD dalam `WEBSOCKET-EVENTS.md`.

## 34. Idempotency, timeout, retry, dan rekonsiliasi

Operasi create/payment/refund/gate command yang berisiko duplikasi
menggunakan idempotency/correlation identifier sesuai kebutuhan. Timeout
tidak berarti gagal. Retry hanya setelah status sebelumnya diperiksa.
Operasi hanya-baca boleh diulang sesuai kebijakan. Hasil UNKNOWN pada operasi non-idempotent harus
direkonsiliasi. Command memiliki expiry; command kedaluwarsa tidak boleh
dieksekusi. Eksekusi parsial dicatat dan ditinjau bila tidak dapat
dipulihkan otomatis. Timeout/retry/backoff/expiry values: TBD
berdasarkan uji perangkat.

## 35. Daftar TBD

### Kontrak API

Response envelope; request/response schemas; naming;
pagination/filter/sort; correlation/idempotency/version headers; full
OpenAPI; error catalog.

### Domain/state

Final state machine untuk transaction, ticket, payment, refund,
membership session, gate, device, command, incident, deployment,
restore; legal transitions/guards; formula tarif, rounding, grace
period, caps, test vectors; Gate
Out camera failure; emergency override limits.

### Keamanan

Role-permission matrix; session/token lifecycle; mTLS/device credential;
TLS/crypto/key storage/rotation; rate limits/lockout/replay window; file
upload policy; audit retention.

### Perangkat keras/operasi

Model perangkat dan compatibility test; sensor/controller wiring dan
safety interlock; printer physical print confirmation; camera/ANPR
policy per gate; heartbeat/polling/timeout/retry/diagnostic intervals;
MQTT topic/QoS/schema/ACL; WebSocket schema; gate activation checklist.

### Data/infrastruktur

API-to-database mapping; legal retention; physical backup tool;
encryption/off-site policy; restore schedule;
performance/capacity target dari hardware target; log retention/storage;
timezone/clock sync.

### Tata kelola

Endpoint inventory final; `API-ERROR-CATALOG.md`;
`API-AUTHORIZATION-MATRIX.md`; `API-EVENT-CATALOG.md`;
`MQTT-PROTOCOL.md`; `WEBSOCKET-EVENTS.md`; `API-TEST-PLAN.md`;
release/deprecation; traceability PRD → TECHNICAL-SPEC → DATABASE-SCHEMA
→ API → Test → Release.

## 36. Inventaris endpoint ringkas

  Domain                         Resource utama                                  Status
  -----------------------------  ----------------------------------------------  -----------
  Autentikasi/sesi               login, logout, refresh/revoke, session          Draft
  Pengguna/peran                 users, roles, permissions, approvals             Draft
  Parkir                         transactions, tickets, lifecycle, recovery      Draft
  Tarif                          tariffs, activation, pricing quote              Draft
  Membership                     members, vehicles, subscriptions, identifiers  Draft
  Hak khusus                     privileges, waivers, approvals                  Draft
  Pembayaran/refund              payment, verify, refund, settlement             Draft
  Kasir/keuangan                 shifts, counts, expenses, reconciliation        Draft
  Dashboard/pelaporan            summary, operations, exports                    Draft
  Peringatan/insiden             alerts, incidents, notifications                Draft
  Pemeliharaan                   assets, schedules, work orders                  Draft
  Backup/pemulihan               backup, verify, restore                         Draft
  Konfigurasi                    settings, versions, rollback                    Draft
  Deployment                     releases, preflight, execute, rollback          Draft
  Audit                          audit events, history, export                   Draft
  Integrasi                      providers, connections, diagnostics             Draft
  Perangkat keras/perangkat      devices, commands, events, diagnostics          Draft
  Provisioning                   registration, pairing, credentials              Draft
  Gate                           registry, config, lifecycle, health             Draft
  Operasi                        health, readiness, recovery, metrics             Draft

## 37. Kriteria penerimaan sebelum dikunci

API-SPEC baru dapat diajukan untuk persetujuan jika: 1. Semua domain
memiliki request/response schema. 2. Setiap endpoint mendefinisikan
authentication, permission, validation, errors, side effects,
idempotency, audit. 3. State machine
transaction/payment/refund/gate/device/command disetujui. 4. Seluruh
endpoint konsisten dengan DATABASE-SCHEMA. 5. Tidak ada bypass aturan
tiket, pembayaran, atau safety interlock. 6. Gate In/Out failure modes
diuji pada simulasi dan hardware. 7. Concurrency dan duplicate request
tests lulus. 8. Crash/timeout/UNKNOWN recovery diuji. 9. OpenAPI
tervalidasi dan contract test berjalan. 10. TBD kritis ditutup atau
diterima sebagai risiko resmi. 11. Traceability
PRD/TECHNICAL-SPEC/DATABASE/API/TEST lengkap. 12. Pengguna menyetujui
dokumen sebagai baseline.

## 38. Catatan akhir

Dokumen ini merupakan konsolidasi rancangan API dan bukan pengganti
otomatis dokumen baseline yang telah dikunci. Sebelum implementasi,
lakukan cross-document consistency audit terhadap PRD v1.0,
TECHNICAL-SPEC v1.0, dan DATABASE-SCHEMA v1.0; cocokkan field/relasi
dengan database resmi; pertahankan TBD; jangan mengubah keputusan
baseline tanpa persetujuan eksplisit.

**Status akhir: DRAFT — TERKONSOLIDASI, BELUM DISETUJUI, BELUM DIKUNCI.**


## 39. Kontrak HTTP, envelope, paginasi, dan concurrency

### 39.1 Header request

| Header | Aturan |
|---|---|
| `Authorization` | Wajib untuk endpoint terlindungi; bearer token atau mekanisme cookie sesuai client |
| `Content-Type` | `application/json` untuk body JSON |
| `Accept` | `application/json` secara default |
| `X-Correlation-Id` | Opsional dari client; server membuat jika tidak ada dan selalu mengembalikan |
| `Idempotency-Key` | Wajib untuk operasi create/execute non-idempotent yang ditandai pada endpoint |
| `If-Match` | Wajib untuk update resource versioned bila endpoint mengaktifkan optimistic concurrency |
| `X-Device-Id` | Wajib untuk request device/service; identitas tetap diverifikasi secara kriptografis |

Header bukan bukti authorization. `X-Device-Id` tidak boleh dipakai
sebagai satu-satunya autentikasi device.

### 39.2 Envelope sukses

```json
{
  "data": { "id": "opaque-resource-id", "status": "CURRENT_STATE" },
  "meta": {
    "correlationId": "opaque-correlation-id",
    "occurredAt": "2026-11-29T07:00:00Z",
    "resourceVersion": 1
  }
}
```

Untuk list:

```json
{
  "data": { "items": [], "pagination": {
    "page": 1, "pageSize": 25, "totalItems": 0, "totalPages": 0
  }},
  "meta": { "correlationId": "opaque-correlation-id", "occurredAt": "2026-11-29T07:00:00Z" }
}
```

`totalItems` dapat tidak disediakan pada query mahal; bila tidak
tersedia, `hasNextPage` harus disediakan. Nilai waktu contoh hanya
ilustrasi format.

### 39.3 Envelope error

```json
{
  "error": {
    "code": "DOMAIN_ERROR_CODE",
    "message": "Pesan aman untuk pengguna.",
    "details": [{ "field": "fieldName", "code": "VALIDATION_CODE", "message": "Alasan validasi." }],
    "retryable": false
  },
  "meta": { "correlationId": "opaque-correlation-id", "occurredAt": "2026-11-29T07:00:00Z" }
}
```

Stack trace, SQL, filesystem path, secret, credential, token, dan data
pribadi yang tidak diperlukan tidak boleh masuk ke response.

### 39.4 Semantik HTTP

- `GET`: hanya-baca; tidak boleh menimbulkan perubahan bisnis.
- `POST`: command/create; endpoint command harus eksplisit dan diaudit.
- `PUT`: penggantian penuh resource/config sesuai schema.
- `PATCH`: perubahan parsial hanya jika endpoint mendefinisikan field
  yang dapat diubah.
- `DELETE`: tidak digunakan untuk menghapus transaksi/keuangan/audit;
  resource master menggunakan disable/retire bila histori diperlukan.
- `202`: proses asinkron diterima; response wajib memberi operation ID
  dan endpoint status.
- `409`: state conflict, duplicate business operation, atau claim aktif.
- `412`: `If-Match`/resource version tidak cocok.
- `422`: validasi domain gagal.
- `503`: layanan inti tidak siap; client tidak boleh membuat fallback
  transaksi lokal.

### 39.5 Kontrak idempotency

> **Status historis revisi 30 November: PROPOSED.** P0-04 kemudian disetujui secara konseptual menurut Decision Register v0.4 (2 Desember 2026). Butir berikut adalah target contract/candidate behavior untuk endpoint yang dinyatakan idempotency-enabled; approval konseptual tidak menetapkan generic idempotency store, schema, retention, atau implementation. Cakupan per endpoint, persistence fisik, dan retention tetap OPEN dan perlu direkonsiliasi dengan baseline database asli.


Untuk setiap endpoint idempotent-key-enabled:
1. Key unik dalam scope tenant/lokasi + client identity + operation.
2. Server menyimpan key, actor/device, endpoint, payload fingerprint,
   status processing/final, resource/result reference, dan expiry.
3. Key sama dengan payload sama mengembalikan hasil operasi pertama
   atau status proses yang sama; tidak membuat side effect kedua.
4. Key sama dengan payload berbeda ditolak `409 IDEMPOTENCY_KEY_REUSED`.
5. Request timeout tidak menghapus catatan key.
6. Retry tidak boleh mengganti key untuk menyamarkan operasi yang status
   sebelumnya UNKNOWN.
7. Retention key minimal melampaui jendela retry/reconciliation yang
   disetujui; durasi final TBD setelah analisis operasional.

### 39.6 Concurrency optimistis

Resource konfigurasi/tarif/gate menggunakan `resourceVersion` atau ETag.
Client mengirim `If-Match`; mismatch menghasilkan `412 VERSION_MISMATCH`.
Claim transaksi Gate Out menggunakan operasi atomik Backend dengan
lease/expiry yang terukur. Claim hanya mencegah dua kasir bekerja
bersamaan; claim bukan bukti pembayaran atau transaksi selesai.

## 40. Kontrak domain kritis — request/response minimum

Schema berikut adalah kontrak API tingkat domain. Nama field yang
berkorespondensi dengan kolom fisik harus dipetakan pada audit database;
dokumen ini tidak mengklaim nama kolom database yang belum diverifikasi.

### 40.1 Membuat transaksi Gate In

`POST /api/v1/parking-transactions`

Request minimum:

```json
{
  "entryGateId": "gate-id",
  "vehicleCategoryId": "category-id",
  "entrySource": "GATE_BUTTON",
  "deviceId": "device-id",
  "requestId": "client-generated-operation-id"
}
```

Aturan: Gate aktif; Sensor 1 menunjukkan kendaraan; command berasal dari
perangkat yang terdaftar; request idempotent; Backend menentukan nomor
tiket/transaksi dan snapshot tarif. Client tidak boleh mengirim nilai
nomor tiket, tarif final, atau status `ISSUED` yang dipilih sendiri.

Response: transaction ID, ticket ID/number (jika telah dialokasikan),
state awal, print command ID, correlation ID, resource version. Response
pembuatan transaksi tidak berarti tiket sudah tercetak atau gate boleh
terbuka.

### 40.2 Dispatch dan hasil cetak tiket

Dispatch print adalah operasi terpisah dari konfirmasi hasil fisik. Backend membuat `ticket_print_jobs` baru untuk setiap percobaan dan selalu menggunakan tiket/barcode yang sama.

`POST /api/v1/parking-transactions/{transactionId}/issue-ticket`

Request dari aplikasi kasir/Backend orchestration tidak boleh menyatakan hasil fisik cetak sebagai fakta. Request dispatch minimum:
```json
{
  "ticketId": "ticket-id",
  "printerDeviceId": "printer-device-id",
  "workstationId": "workstation-id",
  "requestId": "stable-operation-id"
}
```

Response: `ticketId`, `ticketNumber`, `printJobId`, `commandId`, `attemptNumber`, `ticketStatus`, `printJobStatus`, `correlationId`. Response `202 Accepted` atau response dispatch setara tidak berarti tiket tercetak dan tidak mengotorisasi gate.

Hasil printer diterima hanya dari identitas Hardware Service/controller tepercaya melalui event/endpoint internal yang diautentikasi. Event minimum memuat `printJobId`, `commandId`, `deviceId`, `deviceEventId`, `outcome`, `occurredAt`, `correlationId`, dan evidence reference bila tersedia. `outcome` konseptual: `CONFIRMED_PRINTED`, `CONFIRMED_NOT_PRINTED`, `UNKNOWN`. `SENT`, `ACK`, dan `PRINTER_READY` bukan bukti fisik cetak.

Jika outcome `UNKNOWN`, tiket dan transaksi masuk kondisi `RECONCILIATION_REQUIRED`; gate tetap tertutup dan tidak ada tiket/barcode baru. Retry normal dilarang sampai Operator memeriksa area printer secara fisik.

### 40.2.1 Rekonsiliasi fisik hasil cetak

`POST /api/v1/tickets/{ticketId}/print-reconciliations`

Request:
```json
{
  "printJobId": "print-job-id",
  "physicalOutcome": "TICKET_NOT_FOUND",
  "reason": "Pemeriksaan fisik printer dan tray selesai",
  "evidenceFileObjectId": null
}
```

`physicalOutcome`: `TICKET_NOT_FOUND`, `TICKET_FOUND_READABLE`, `TICKET_FOUND_DAMAGED`, `INCONCLUSIVE`.

Keputusan Backend:
- `TICKET_NOT_FOUND`: jika pemeriksaan dan permission valid, izinkan retry untuk ticket ID, ticket number, dan barcode yang sama; retry membuat print job baru.
- `TICKET_FOUND_READABLE`: rekonsiliasi tiket yang telah tercetak; tidak ada print ulang otomatis.
- `TICKET_FOUND_DAMAGED` atau `INCONCLUSIVE`: tetap tahan; prosedur penggantian tiket memerlukan keputusan/otorisasi terpisah.

Response: reconciliation ID, ticket status, print-job status, next allowed action, transaction status, resource version. Actor Operator diambil dari identity server, bukan body. Reason wajib. Audit event wajib.

### 40.2.2 Guard pembukaan gate

Backend hanya dapat menerbitkan gate-open authorization jika seluruh syarat berikut terpenuhi:
1. tiket utama transaksi ada dan berstatus `ISSUED`;
2. terdapat print result tepercaya yang mengonfirmasi cetak berhasil atau rekonsiliasi Operator yang mengonfirmasi tiket fisik yang sama telah ditemukan dan valid;
3. tidak ada unresolved print job / reconciliation hold;
4. transaksi belum dibatalkan dan semua guard Gate In lain terpenuhi.

Tidak ada endpoint client yang dapat mengubah `ticketStatus` menjadi `ISSUED` atau mengirim `CONFIRMED_PRINTED` atas nama printer.

### 40.3 Claim transaksi Gate Out

`POST /api/v1/parking-transactions/{transactionId}/claim`

Request: optional `claimRequestId` sebagai correlation reference. User/workstation diambil dari principal/session/device identity tepercaya; tidak dipercaya dari body.

Backend memvalidasi tiket belum selesai/dibatalkan, tidak sedang di-claim
oleh kasir lain, dan membuat claim atomik dengan expiry. Response
memuat `claimId`, `claimedBy`, `claimedAt`, `expiresAt`, transaction
state, resource version. Lease expiry hanya mengakhiri hak owner lama. Takeover dapat dilakukan setelah expiry terverifikasi oleh server/database; payment/command yang unresolved tetap dipertahankan dan wajib direkonsiliasi oleh owner baru, bukan dihapus atau dibatalkan.

### 40.4 Kutipan biaya

`POST /api/v1/pricing/quote`

Request: transaction ID atau ticket ID, timestamp evaluasi bila policy
mengizinkan, vehicle/category reference. Backend mengambil snapshot
entry dan policy yang berlaku; client tidak boleh mengirim override
nominal final.

Response minimum: `currency: IDR`, `grossAmount`, `discountAmount`,
`waivedAmount`, `amountDue`, `calculationReference`, `tariffSnapshotId`,
`calculatedAt`, `warnings`. Nominal Rupiah integer. Quote tidak mencatat
payment dan tidak mengotorisasi gate.

### 40.5 Membuat pembayaran

`POST /api/v1/payments`

Header `Idempotency-Key` wajib.

Request minimum:

```json
{
  "parkingTransactionId": "transaction-id",
  "method": "CASH",
  "amountDue": 15000,
  "cashReceived": 20000,
  "providerReference": null,
  "claimId": "active-cashier-claim-id"
}
```

Field `claimId` pada body (jika dipertahankan) hanya referensi korelasi dan harus cocok dengan claim context aktif. Field tersebut tidak menggantikan fencing token yang harus dikirim melalui fencing context pada setiap mutasi cashier-originated.

Backend menghitung ulang/validasi `amountDue`; nilai dari client hanya
indikasi dan tidak otoritatif. Untuk cash, `cashReceived` harus cukup;
change dihitung Backend. Untuk non-cash, provider reference dan bukti
verifikasi wajib sesuai integrasi. Payment tidak dianggap sukses hanya
karena request dibuat.

Response memuat payment ID, state, expected amount, received amount,
change amount, verification state, provider reference tersanitasi,
correlation ID. Gate tetap tertutup sampai `SUCCEEDED` atau exception
resmi yang valid.

### 40.6 Verifikasi dan rekonsiliasi pembayaran

`POST /api/v1/payments/{paymentId}/verify` dan
`POST /api/v1/payments/{paymentId}/reconcile` adalah command terpisah.
Verifikasi menerima source/provider evidence reference dan hasil
verifikasi yang diperoleh server-side. Client tidak boleh mengirim
`verified=true` sebagai satu-satunya bukti.

Hasil rekonsiliasi: `CONFIRMED_SUCCEEDED`, `CONFIRMED_FAILED`,
`STILL_UNKNOWN`, `MANUAL_REVIEW_REQUIRED`. `STILL_UNKNOWN` mempertahankan
gate tertutup. Payment sukses tidak boleh diproses ulang sebagai payment
baru.

### 40.7 Pengembalian dana

`POST /api/v1/refunds` request minimum: `originalPaymentId`, `amount`,
`reason`, `requestedMethod`, `evidenceReferences`. Backend memvalidasi
sisa refundable amount dan policy metode refund Admin.

Approval: `POST /api/v1/refunds/{refundId}/approve` atau `/reject`;
menyimpan approver dan reason. Requester tidak boleh menyetujui request
sendiri kecuali policy eksplisit mengizinkan dan audit menandainya.

Execution: `POST /api/v1/refunds/{refundId}/execute` membuat perintah
settlement/idempotency record. `verify-settlement` memerlukan bukti
settlement aktual. Hanya status `SETTLED` setelah verifikasi yang
menandai refund selesai. Pending/failed/unknown tetap terlihat untuk
rekonsiliasi. Payment asli tidak diubah menjadi `REFUNDED` secara
langsung; agregat refund dihitung dari refund settled.

### 40.8 Waiver / pembebasan biaya

`POST /api/v1/waivers` request minimum: transaction ID, waiver type,
reason, requested amount atau full waiver intent, evidence reference.
Backend menghitung nilai maksimum yang dapat dibebaskan. Approval
Supervisor/Admin sesuai matriks. Waiver tidak boleh mengubah tarif
snapshot atau mengubah waived amount menjadi revenue. Semua keputusan
mencatat requester, approver, waktu, alasan, dan nilai.

### 40.9 Pendaftaran dan perpanjangan membership

Request minimum untuk `POST /api/v1/members/{memberId}/renew`: `planId`,
`paymentReference` atau referensi inisiasi payment, `effectiveAt` hanya
jika kebijakan Admin mengizinkan penjadwalan, serta `reason` jika diwajibkan.
Backend memvalidasi bahwa plan yang dipilih aktif dan berjenis bulanan atau
tahunan, menghitung periode subscription, mencatat Admin yang mendaftarkan,
dan bila berlaku mengaitkan perpanjangan dengan subscription sebelumnya.
Status payment harus diverifikasi sesuai kebijakan payment normal sebelum
subscription yang diperpanjang dianggap sudah dibayar/aktif. Endpoint ini
tidak membuat atau menambah stored value milik member. Idempotency mencegah
record perpanjangan ganda saat retry. DTO final dan batas inisiasi payment
menunggu review kontrak endpoint.

Validasi sesi membership harus secara atomik memastikan paling banyak satu
sesi parkir membership aktif untuk seluruh kendaraan milik member yang sama.
Aturan concurrency ini tidak bergantung pada akun stored value member.

### 40.10 Penutupan shift/rekonsiliasi

`POST /api/v1/cashier-shifts/{shiftId}/close` memicu snapshot expected
cash/payment/expense dan status shift, bukan menghapus sesi atau
mengubah transaksi. `count` merekam actual cash per denominasi atau
jumlah agregat sesuai desain UI. Selisih dihitung Backend. Review,
rejection, approval, dan resolution merupakan event terpisah dengan
actor/reason/timestamp. Pengeluaran Kas Shift mengurangi saldo shift;
Kas Operasional Perusahaan dicatat terpisah.

### 40.11 Command perangkat keras

Command request minimum: `targetDeviceId`, `gateId`, `commandType`,
`commandId`, `correlationId`, `issuedAt`, `expiresAt`, `schemaVersion`,
`payload`. Backend mengotorisasi command bisnis; service/controller
memvalidasi device target dan interlock fisik. Command response/event
membedakan `DISPATCHED`, `RECEIVED`, `EXECUTING`, `SUCCEEDED`, `FAILED`,
`TIMEOUT`, `UNKNOWN`, `RECONCILIATION_REQUIRED`.

Command `OPEN_GATE` tidak dapat dibuat oleh Dashboard/Cashier langsung
ke controller tanpa otorisasi Backend. Controller tetap menjalankan
safety interlock lokal. Expired command tidak boleh dieksekusi.

### 40.12 Pemulihan transaksi

`POST /api/v1/parking-transactions/{transactionId}/recover` tidak
mengubah status menjadi selesai secara paksa. Request harus menyebut
`recoveryCase`, `observedFacts`, evidence references, dan alasan.
Backend mengembalikan checklist/action yang diizinkan serta status
review. Recovery yang mengubah state memerlukan permission, audit, dan
verifikasi bukti.

## 41. Matriks otorisasi awal

Matriks ini merupakan baseline rancangan API dan tetap harus diverifikasi
terhadap permission matrix resmi. Prinsip least privilege berlaku.

| Domain/action | Super Admin | Admin | Supervisor | Cashier | Operator | Technician |
|---|---|---|---|---|---|---|
| User/role/system security | Full | Manage | Read limited | No | No | No |
| Tariff/configuration | Full | Manage | Read | No | No | No |
| Gate activation/retire | Full | Approve/manage | Verify/limited | No | No | Request/test assigned |
| Gate In issue ticket | System | System | No | No | Device/system | No |
| Gate Out payment | Override only by policy | Oversight | Review | Execute assigned shift | No | No |
| Waiver request | Full | Full | Approve | Request | No | No |
| Refund request/execute | Policy | Approve/manage | Review/approve by policy | Request/execute limited | No | No |
| Shift close/count | Read | Oversight | Review/approve | Own shift | No | No |
| Reports | Full | Full | Operational/financial | Own/limited | Operational limited | Maintenance limited |
| Incident acknowledge/resolve | Full | Full | Operational | Acknowledge assigned | Acknowledge assigned | Resolve assigned technical work |
| Maintenance/work order | Full | Manage | Verify | Report issue | Report issue | Assigned work |
| Backup/restore | Full | Approve/manage | Request/read status | No | No | No |
| Device credentials | Full | Manage | Read/disable request | No | No | No |

Catatan: role Super Admin/Admin tidak boleh menjadi alasan untuk
mengabaikan audit, reason, atau verifikasi keselamatan. Endpoint harus
memeriksa permission spesifik, ownership/scope, state, dan separation of
duties. Hak final tiap action/limit emergency tetap TBD hingga matriks
resmi disetujui.

## 42. Katalog error domain minimum

| Error code | HTTP | Makna / tindakan |
|---|---:|---|
| `VALIDATION_FAILED` | 422 | Field/domain validation gagal; perbaiki input |
| `AUTHENTICATION_REQUIRED` | 401 | Login/token tidak valid |
| `PERMISSION_DENIED` | 403 | Role/permission/scope tidak cukup |
| `RESOURCE_NOT_FOUND` | 404 | Resource tidak ditemukan atau tidak terlihat oleh caller |
| `STATE_CONFLICT` | 409 | Operasi tidak legal pada state saat ini |
| `IDEMPOTENCY_KEY_REUSED` | 409 | Key sama dipakai dengan payload berbeda |
| `RESOURCE_ALREADY_CLAIMED` | 409 | Transaksi sedang diproses kasir lain |
| `VERSION_MISMATCH` | 412 | Resource berubah sejak dibaca |
| `PAYMENT_NOT_VERIFIED` | 422 | Pembayaran belum terverifikasi; gate tetap tertutup |
| `TICKET_NOT_ISSUED` | 422 | Tiket belum berhasil diterbitkan |
| `DEVICE_NOT_REGISTERED` | 403 | Device tidak terdaftar/diotorisasi |
| `DEVICE_UNAVAILABLE` | 503 | Device/service tidak tersedia; jangan blind retry |
| `CORE_SERVICE_UNAVAILABLE` | 503 | Infrastruktur inti tidak sehat; hentikan transaksi baru |
| `COMMAND_OUTCOME_UNKNOWN` | 409 | Rekonsiliasi command wajib dilakukan |
| `APPROVAL_REQUIRED` | 403 | Persetujuan belum tersedia |
| `INSUFFICIENT_CASH_RECEIVED` | 422 | Uang diterima kurang dari kewajiban |
| `REFUND_NOT_SETTLED` | 409 | Refund belum terverifikasi settlement |
| `RECOVERY_REVIEW_REQUIRED` | 409 | Perlu pemeriksaan/review manual |
| `RATE_LIMITED` | 429 | Tunggu sesuai Retry-After |
| `INTERNAL_ERROR` | 500 | Kesalahan internal; gunakan correlation ID untuk dukungan |

Error code final dan pesan terjemahan dikelola pada katalog terpisah.
Client tidak boleh membuat keputusan finansial atau gate hanya dari
pesan bebas; gunakan code dan resource state otoritatif.

## 43. Transisi state dan invariant lintas domain

State machine final harus dipublikasikan sebagai diagram dan tabel
transisi pada artefak pendukung. Sampai itu selesai, invariant berikut
mengikat seluruh endpoint:

1. Ticket `ISSUED` hanya setelah issue berhasil dipastikan; status
   printer `READY` bukan bukti print.
2. Gate In tidak menerima automatic open authorization sebelum tiket
   sukses diterbitkan.
3. Payment `UNKNOWN` tidak sama dengan `FAILED` atau `SUCCEEDED` dan
   tidak mengizinkan Gate Out open.
4. Gate Out open memerlukan payment `SUCCEEDED` atau exception resmi
   yang disetujui sesuai policy.
5. Transaction `COMPLETED` hanya setelah exit cycle dan penyelesaian
   finansial tervalidasi.
6. Refund `SETTLED` hanya setelah settlement aktual diverifikasi.
7. Satu member hanya memiliki satu membership parking session aktif
   lintas kendaraan pada satu waktu.
8. Waiver tidak dihitung sebagai revenue dan tidak mengubah tarif
   snapshot.
9. Disabled/retired gate/device tidak dihapus dari histori.
10. Backend/PostgreSQL/core LAN failure menghentikan transaksi baru
    semua gate; peripheral/workstation failure mengisolasi gate terkait.
11. Controller menyelesaikan safety cycle yang telah diterima; aplikasi
    tidak menggantikan interlock Sensor 2.
12. Command non-idempotent dengan outcome UNKNOWN harus direkonsiliasi
    sebelum retry atau command pengganti.
13. Financial, audit, dan transaction history tidak di-overwrite atau
    dihapus melalui endpoint normal.
14. Restart service bukan bukti bahwa perangkat, barrier, payment, atau
    transaction telah pulih; lakukan revalidation.

## 44. Ketertelusuran API-ke-database

Pemetaan harus menggunakan nama tabel/kolom yang benar-benar terdapat
pada DATABASE-SCHEMA v1.0 yang disetujui. Dari struktur yang tersedia,
relasi domain yang wajib diperiksa meliputi:

| API domain | Database concept yang harus ditelusuri |
|---|---|
| Parking/ticket | parking transaction, ticket, vehicle, gate, tariff snapshot, calculation |
| Payment | payments, payment events, payment allocations bila digunakan |
| Refund | refunds, refund approvals, settlement/evidence records |
| Membership | members, member vehicles, subscriptions, identifiers, membership snapshots, active sessions |
| Gate command | gate commands, gate command events, device registry/status history |
| Authentication | users, roles/permissions, user sessions |
| Audit/incident | audit logs/events, incidents, incident events |
| Evidence | file metadata/reference dan relasi ke transaksi/work order |
| Cashier/finance | shifts, shift counts, expenses, reconciliation records |
| Configuration | settings/config versions dan revision history |

Setiap endpoint mutasi harus memiliki mapping: API field → domain model
→ table/column/constraint → transaction boundary → emitted event → audit
event. Mapping belum dinyatakan final sampai nama kolom, FK, unique
constraint, check constraint, index, dan RLS/access policy diperiksa
terhadap file schema resmi. Jangan menambahkan tabel/kolom baru hanya
untuk memenuhi API tanpa change request dan persetujuan desain database.

## 46. Perbaikan audit dan status revisi

| Audit ID | Perbaikan pada v0.2 | Status |
|---|---|---|
| API-AUD-01 | Topologi Gate In langsung ke Local Server; Hardware Service Gate Out per Cashier PC | Addressed |
| API-AUD-02 | RPO 15 menit dan RTO 24 jam dikembalikan sesuai baseline | Addressed |
| API-AUD-03 | Envelope, headers, pagination, contoh kontrak domain kritis ditambahkan | Partially addressed; seluruh endpoint masih perlu schema OpenAPI |
| API-AUD-04 | Lifecycle payment dipisah dari lifecycle refund | Addressed at domain level |
| API-AUD-05 | Idempotency-Key, fingerprint, replay, timeout, retry, reconciliation ditetapkan | Partially addressed; retention/expiry numeric TBD |
| API-AUD-06 | Matriks authorization awal ditambahkan | Provisional; approval matrix final TBD |
| API-AUD-07 | Invariant dan guard lintas domain ditambahkan | Partially addressed; diagram state machine final TBD |
| API-AUD-08 | Traceability domain-to-database ditambahkan | Partially addressed; mapping kolom/constraint menunggu schema resmi verbatim |

### Blocker yang tersisa sebelum persetujuan API-SPEC

- Verifikasi naskah PRD/TECHNICAL-SPEC/DATABASE-SCHEMA asli yang
  disetujui, bukan rekonstruksi.
- Final permission matrix dan separation-of-duties.
- State transition diagram final untuk transaction/ticket/payment/refund/
  membership/gate/device/command/incident/recovery.
- Mapping setiap endpoint ke tabel, kolom, FK, constraint, index,
  transaction boundary, dan event database resmi.
- Schema request/response seluruh endpoint inventaris dan validasi
  OpenAPI 3.x.
- Nilai timeout, claim expiry, idempotency retention, retry/backoff,
  rate limit, payload limits, health thresholds, dan performance targets.
- Uji fisik model printer, controller, Sensor 1/2, kamera, scanner, dan
  perangkat pembayaran yang benar-benar dipilih.

**Status revisi:** DRAFT v0.2 — temuan audit ditangani sesuai tingkat
kepastian, tetapi dokumen belum disetujui dan belum dikunci.


## 47. Log perubahan v0.4 — P0-01
- Memperinci event audit sebagai resource API hanya-baca.
- Menambahkan filter, paginasi cursor, permission `audit.read`/`audit.export`, export asynchronous, penyamaran data, dan perilaku fail-closed.
- Tidak menambahkan endpoint untuk menulis/menghapus audit.
Status pada revisi ini (30 November): P0-01 masih usulan; status konseptual diperbarui dalam Decision Register v0.4 (2 Desember), sedangkan detail fisik tetap terbuka.


---

## P0-02 — Kontrak normatif pemisahan tiket, transaksi, dan print job (DISETUJUI)

**Status keputusan:** Disetujui pengguna 30 November 2026. Detail endpoint dan payload di bagian ini merupakan kontrak rancangan yang harus diselaraskan dengan baseline asli sebelum implementasi produksi.

### Agregat dan sumber kebenaran
- `parking_transactions`: sesi parkir dan lifecycle bisnis.
- `parking_tickets`: identitas tiket/barcode dan lifecycle validitas.
- `ticket_print_jobs`: setiap dispatch/percobaan cetak.
- `ticket_print_reconciliations`: hasil pemeriksaan fisik Operator.
- Status transaksi, tiket, dan print job tidak boleh disatukan atau saling menimpa.

### State yang relevan untuk alur cetak
- Ticket: `PENDING_PRINT`, `RECONCILIATION_REQUIRED`, `ISSUED`, `VOIDED`, `USED`.
- Print job: `REQUESTED`, `SENT`, `CONFIRMED_PRINTED`, `CONFIRMED_NOT_PRINTED`, `UNKNOWN`, `RECONCILIATION_REQUIRED`, `FAILED`.
- Transaction: status recovery/reconciliation ditetapkan terpisah; jangan menyalin status print menjadi transaction status tanpa transisi domain yang eksplisit.
- Daftar state ini adalah keputusan konseptual P0-02; kamus status final keseluruhan tetap menjadi ruang lingkup P0-08.

### Idempotency, retry, dan keamanan
- Pembuatan transaksi + tiket utama + snapshot tarif harus atomik.
- Setiap print attempt memiliki printJobId/commandId tersendiri, tetapi tetap merujuk ticketId/barcode yang sama.
- Retry dengan print job baru hanya setelah rekonsiliasi Operator berstatus `TICKET_NOT_FOUND`.
- Hasil UNKNOWN tidak pernah memicu tiket baru, barcode baru, retry otomatis, atau gate open.
- Hanya event dari Hardware Service/controller tepercaya yang dapat menyampaikan hasil printer; client UI tidak dipercaya sebagai sumber bukti.
- Semua hasil, pemeriksaan fisik, keputusan retry, pembatalan, dan otorisasi gate dicatat di audit.
- Print-job history tidak dihapus atau ditimpa.

### Kriteria penerimaan
1. Dua request Gate In identik dengan idempotency key sama tidak membuat dua transaksi/tiket.
2. Satu transaksi tidak dapat memiliki dua tiket utama.
3. Ticket number dan barcode tidak dapat diduplikasi.
4. Print UNKNOWN menahan gate dan transaksi dalam rekonsiliasi.
5. Operator tanpa permission tidak dapat mengirim hasil pemeriksaan.
6. Operator menyatakan tiket tidak ditemukan: retry menggunakan ticket/barcode yang sama dan printJob baru.
7. Operator menemukan tiket yang valid: sistem merekonsiliasi tiket yang sama, tidak mencetak/menerbitkan tiket baru.
8. Pemeriksaan inconclusive atau tiket rusak tetap ditahan.
9. Client UI tidak dapat memalsukan hasil cetak atau mengubah status tiket.
10. Pembatalan tiket mempertahankan transaksi, pembayaran, print jobs, dan audit.
11. Gate-open authorization ditolak jika ticket belum `ISSUED` atau masih ada unresolved reconciliation.
12. Crash/restart tidak menghilangkan print job dan reconciliation history.


---

## Dokumen terkait

Pemetaan endpoint ke tabel/kolom dan audit mapping dipisahkan dalam `API-DB-MAPPING.md`. Dokumen mapping adalah artefak pendamping; kontrak API pada dokumen ini tetap menjadi acuan perilaku endpoint.

## 48. Audit kontrak claim Gate Out — P0-03 (disetujui)

P0-03 telah disetujui pengguna pada 30 November 2026 dengan nilai normatif:

- Lease aktif: **60 detik**.
- Heartbeat/renewal interval: **20 detik**.
- Identitas user/workstation diambil dan divalidasi dari principal/session tepercaya; nilai identitas dari request body tidak boleh menjadi sumber otoritatif.
- Akuisisi dan renewal harus atomik pada Backend/database.
- Lease expiry hanya mengakhiri hak claim; tidak membatalkan transaksi, payment, ticket, atau command yang sedang unresolved.
- Claim tidak menjadi bukti pembayaran dan tidak mengizinkan gate open.
- Claim aktif yang sudah dimiliki kasir lain menghasilkan `RESOURCE_ALREADY_CLAIMED` (409).
- Jika heartbeat gagal atau hasil renewal tidak diketahui, client harus membaca status claim/transaksi dari Backend sebelum mengambil tindakan lanjutan.

**Batas persetujuan:** durasi lease dan heartbeat DISETUJUI. Bentuk penyimpanan fisik (kolom pada transaksi atau tabel claim terpisah), nama tabel/kolom, strategi indeks unik parsial, dan query pemulihan tetap memerlukan rekonsiliasi schema serta pengendalian perubahan; usulan `gate_out_claims` pada P0-03 belum menjadi persetujuan struktur database.

## 49. Audit kesiapan kontrak endpoint — hasil pemeriksaan v0.3

Audit terhadap inventaris endpoint dan kontrak pada bagian 1–47 menghasilkan klasifikasi berikut:

| Kelompok | Kesiapan kontrak | Kesenjangan utama sebelum OpenAPI |
|---|---|---|
| Transaksi parkir/tiket/cetak | Sebagian — paling rinci | Skema seluruh response/error, siklus transaksi lengkap, dan pemetaan DB resmi |
| Claim Gate Out | Sebagian | Waktu wajib P0-03 60s/20s; penyimpanan fisik belum diputuskan |
| Penetapan harga/tarif | Sebagian | Formula, pembulatan, skema kebijakan tarif, dan vektor uji |
| Membership | Sebagian | Permission, siklus identitas, schema subscription, serta memastikan tidak ada saldo/deposit |
| Hak khusus/waiver | Sebagian | Pemisahan tugas, status approval, dan sumber data persetujuan |
| Pembayaran/pengembalian dana | Sebagian | P0-06 disetujui secara konseptual; penyimpanan tender/kembalian, status provider, dan percobaan settlement belum final |
| Shift kasir/keuangan | Sebagian | Rincian hitung kas, batas transaksi, dan sumber kebenaran rekonsiliasi |
| Pelaporan/export | Inventaris draft | Kontrak query, filter, zona waktu/batas waktu, resource operasi asinkron, dan otorisasi file |
| Peringatan/insiden | Inventaris draft | Sumber event, aturan transisi, induk notifikasi, dan siklus pengiriman |
| Pemeliharaan/aset | Inventaris draft | FK bukti/file, transisi work order, dan cakupan role |
| Backup/pemulihan | Inventaris draft | Resource job, guard preflight/pemulihan, retensi, dan audit pemulihan |
| Konfigurasi/deployment | Inventaris draft | Concurrency versi, penyimpanan deployment, dan bukti rollback |
| Audit | Sebagian | P0-01 disetujui secara konseptual; tabel fisik `audit_logs` dan pemetaan masih terbuka |
| Perangkat/command/provisioning | Sebagian | Konsep deduplikasi event P0-05 disetujui; schema/protokol perangkat, versi command, siklus credential, dan urutan masih terbuka |
| Integrasi/provider | Kesenjangan | Batas registry/konfigurasi provider, penyimpanan secret, dan verifikasi callback |

**Kesimpulan:** inventaris endpoint belum dapat dianggap sebagai API contract lengkap. Hanya beberapa operasi domain kritis yang memiliki request/response minimum. Sebagian besar endpoint lain masih berupa daftar route atau resource tanpa schema, permission spesifik, idempotency policy, transaction boundary, event, dan test case.


## 50. Addendum audit kontrak API–Database — v0.4

Bagian ini merupakan klarifikasi audit yang lebih baru dan mengesampingkan pembacaan yang dapat menyiratkan bahwa proposal P0 sudah disetujui. Bagian 1–49 tetap dipertahankan sebagai histori rancangan.

### 50.1 Batas keputusan dan dependency

| Area kontrak | Perilaku yang sudah dapat dipertahankan | Detail yang belum boleh dianggap final |
|---|---|---|
| Tiket/cetak | P0-02 DISETUJUI: satu tiket utama per transaksi, print job terpisah, UNKNOWN ditahan, retry memakai tiket/barcode sama setelah pemeriksaan fisik | Nama/DDL fisik dan FK harus cocok dengan baseline schema asli; konsep deduplikasi event P0-05 disetujui, tetapi penyimpanan/protokol tetap terbuka |
| Claim Gate Out | P0-03 DISETUJUI: lease 60 detik, heartbeat 20 detik, satu claim aktif per transaksi, expiry bukan pembatalan, takeover setelah expiry dengan fencing token | Persistensi DB, endpoint heartbeat/status/release, payload fencing token, dan constraint fisik belum final |
| Audit | P0-01 disetujui secara konseptual | Tabel fisik `audit_logs`, DDL, trigger, privilege, retensi, endpoint, dan permission tetap terbuka; jangan menganggap detail implementasi tertentu telah disetujui |
| Idempotency | P0-04 disetujui secara konseptual: scope, key, fingerprint, lifecycle, serta penanganan replay/conflict/hasil tidak pasti | Penyimpanan generik fisik, cakupan endpoint, retensi, dan persistensi tetap terbuka; kontrak umum §39.5 belum siap diimplementasikan |
| Inbound event | P0-05 disetujui secara konseptual: identitas dalam cakupan sumber, payload hash, receipt durable sebelum ACK, deduplikasi, dan rekonsiliasi | Tabel fisik `inbound_event_receipts`, unique key, protokol provider/firmware, dan retensi tetap perlu diputuskan; jangan menjadikannya dependensi fisik |
| Tender tunai | P0-06 disetujui secara konseptual: amount due, alokasi, uang diterima, kembalian, kas tertahan, dan currency dibedakan | Model persistensi, DTO final, aturan alokasi, dan pemetaan shift masih belum lengkap |
| Mata uang | P0-07 disetujui secara konseptual: nominal IDR pada domain memakai bilangan bulat Rupiah | Pilihan BIGINT vs NUMERIC, rentang, pembulatan, dan serialisasi API masih terbuka; jangan menganggap tipe fisik database sudah sesuai |

### 50.2 Kekurangan spesifik Gate Out claim

§40.3 hanya menggambarkan acquire claim dan response dasar. §48 menyebut heartbeat, tetapi belum memberikan kontrak endpoint/command renewal, status, release, takeover dan fencing secara lengkap. Sebelum OpenAPI, definisikan secara konsisten:
- satu claim aktif per transaksi;
- acquire/renew dilakukan secara atomik, expiry 60 detik, sasaran heartbeat setiap 20 detik;
- fencing token monotonik/unik untuk setiap pemilik claim baru; setiap mutasi Gate Out yang bergantung pada claim wajib memvalidasi token terkini;
- token lama ditolak setelah takeover, sekalipun kasir lama kembali online;
- expiry lease hanya mengakhiri claim; status payment, ticket, transaction, dan gate command tidak dihapus/diatur ulang;
- takeover hanya setelah expiry; jika hasil payment/command UNKNOWN, transaksi tetap dalam status rekonsiliasi dan pemilik baru wajib melanjutkannya, bukan membuat efek samping baru;
- heartbeat gagal/UNKNOWN: client membaca ulang status otoritatif sebelum melanjutkan operasi.

Route, DTO, dan header kandidat acquire/status/renew/release/takeover kini dicatat pada §51 dan `GATE-OUT-API-CONTRACT-ADDENDUM.md`; seluruhnya tetap DRAFT/DIUSULKAN dan bukan kontrak API/OpenAPI final yang disetujui.

### 50.3 Pembayaran/pengembalian dana dan pemetaan penyimpanan

§40.5 menerima `cashReceived` dan mengembalikan nilai uang diterima/kembalian. R4 `payments` hanya mendefinisikan `amount` dan tidak menjelaskan apakah itu kewajiban, tender fisik, atau nominal yang berhasil dibayar. `parking_transactions.change_amount` hanya projection/cache, bukan sumber kebenaran. P0-06 kini disetujui secara konseptual, tetapi pemetaan tunai belum lengkap dan API pembayaran belum siap diimplementasikan.

§40.7 menjelaskan pelaksanaan refund dan verifikasi settlement, sedangkan R4 `refunds` menyediakan satu `settlement_reference`/`settled_at` dan `refund_approvals`. Belum ada model percobaan settlement yang eksplisit untuk beberapa attempt atau hasil UNKNOWN. Tentukan apakah `refunds` cukup sebagai satu record siklus hidup dengan `payment_events` yang hanya ditambahkan, atau perlu model attempt terpisah melalui pengendalian perubahan; jangan menambah tabel sepihak.

### 50.4 Putusan kesiapan

- API Gate In/tiket/print: SEBAGIAN SIAP; perilaku P0-02 dapat dipertahankan. Schema per endpoint dan pemetaan fisik masih harus diverifikasi.
- Claim Gate Out: BELUM SIAP DIIMPLEMENTASIKAN — kandidat lifecycle/fencing dijelaskan pada §51, tetapi route/DTO/header belum disetujui dan pemetaan fisik belum selesai.
- Pembayaran/refund: BELUM SIAP — penyimpanan tender/kembalian, P0-06, P0-07, serta pemetaan percobaan provider/settlement belum selesai.
- Semua endpoint mutasi lain: status tetap SEBAGIAN SIAP/DRAFT sampai request/response, permission, constraint, batas transaksi, event, idempotency, audit, dan test dipetakan per endpoint.

**Status dokumen:** DRAFT — BELUM SIAP UNTUK OPENAPI — BELUM DISETUJUI — BELUM DIKUNCI.


## 51. Addendum kontrak API Gate Out — P0-03 (draft v0.1)

Dokumen pendamping `GATE-OUT-API-CONTRACT-ADDENDUM.md` merinci kandidat acquire/status/renew/release/takeover, fencing context, cakupan mutasi kasir, callback service/device, error candidate, recovery, dan 24 acceptance scenarios.

- P0-03 tetap DISETUJUI hanya untuk satu claim aktif per transaksi, lease 60 detik, heartbeat 20 detik, fencing/takeover setelah expiry, serta pemeliharaan state payment/gate-command.
- Route kandidat: `POST .../{transactionId}/claim`, `GET .../{transactionId}/claim`, `POST .../{transactionId}/claim/renew`, dan release melalui route yang sudah ada `POST .../{transactionId}/release-claim`. Header fencing, DTO, kode error, format token, dan pengecualian approval tetap DRAFT dan belum disetujui.
- Takeover menggunakan acquire yang sama setelah expiry diverifikasi oleh server/database; draft ini tidak menyediakan route takeover terpisah.
- Setiap mutasi Gate Out yang berasal dari kasir wajib membawa fencing context dan memvalidasinya secara atomik bersama perubahan domain. Callback provider/controller menggunakan identitas service/device tepercaya, bukan token kasir.
- Penyimpanan claim fisik, constraint DB, matriks permission, pemetaan endpoint-ke-kolom, financial clearance, command outbox, dan bukti perlintasan tetap TERBUKA.
- GO-API-001..024 BERSTATUS RENCANA SAJA — BELUM DIJALANKAN — BELUM DIVERIFIKASI.

**Status:** API-SPEC tetap DRAFT, BELUM SIAP UNTUK OPENAPI, BELUM DISETUJUI, BELUM DIKUNCI. Addendum tidak mengubah baseline atau mengizinkan implementasi.

## 52. Audit cakupan tingkat route Gate Out v0.1

`GATE-OUT-ROUTE-COVERAGE-AUDIT.md` mencatat 12 temuan pada tingkat route: 3 KRITIS, 5 TINGGI, dan 4 SEDANG. Temuan kritis: belum ada kontrak eksplisit untuk otorisasi/command pembukaan gate, penyelesaian transaksi belum terikat pada bukti perlintasan fisik, dan ingress event perlintasan controller/Hardware Service belum lengkap.

- Urutan prioritas penutupan: authorization → command → passage → completion; pisahkan ingress provider/device dari command kasir; lengkapi route pelat nomor/waiver/pembatalan; tetapkan katalog route dan batas efek samping; lalu petakan DTO/permission/fencing/atomicity DB/event/audit/error/idempotency/test.
- GO-API-025..040 ditambahkan. GO-API-001..040 BERSTATUS RENCANA SAJA — BELUM DIJALANKAN — BELUM DIVERIFIKASI.
- Audit ini tidak mengesahkan route atau DTO apa pun. API tetap BELUM SIAP UNTUK OPENAPI / BELUM DISETUJUI / BELUM DIKUNCI.

## 53. Kontrak otorisasi Gate Out dan bukti perlintasan kendaraan v0.1

`GATE-OUT-AUTHORIZATION-PASSAGE-CONTRACT.md` merinci pemisahan financial clearance, gate authorization, gate command, physical passage evidence, dan transaction completion.

- `Payment SUCCEEDED` tidak otomatis membuka gate; command `EXECUTED` bukan bukti kendaraan lewat; kasir tidak dapat memaksa penyelesaian transaksi.
- Request otorisasi yang berasal dari kasir wajib mengikuti fencing P0-03. Event provider/controller menggunakan identitas service/device tepercaya dan tetap melalui correlation, deduplikasi, serta pemeriksaan state.
- GAP-001..020 BERSTATUS RENCANA SAJA — BELUM DIJALANKAN — BELUM DIVERIFIKASI.
- Route/path, DTO, enum final, masa berlaku authorization, sumber bukti, penandatanganan event, outbox/idempotency durable, dan pemetaan DB fisik tetap TERBUKA. Persetujuan P0-03 tidak diperluas.

## 54. Matriks kontrak route Gate Out v0.1

`GATE-OUT-ROUTE-CONTRACT-MATRIX.md` memetakan route kandidat untuk claim, pricing/payment/waiver, authorization, status command, ingress provider, ingress command/perlintasan controller, dan penyelesaian internal.

- Semua path baru (terutama authorization pembukaan gate dan ingress provider/controller) adalah kandidat, bukan route yang disetujui.
- Kasir tidak boleh memanggil penyelesaian transaksi sebagai jalan pintas; Backend hanya menyelesaikannya setelah bukti perlintasan tervalidasi.
- Ingress provider/controller memakai identitas service/device tepercaya; mutasi kasir mengikuti fencing P0-03.
- DTO, permission, pemetaan error HTTP, penyimpanan idempotency/deduplikasi, outbox, pemetaan fisik, dan OpenAPI final tetap TERBUKA.
- Belum ada route yang SIAP; semantik P0-03 yang disetujui tidak berubah.

## 55. Audit mendalam route Gate Out v0.1

`GATE-OUT-ROUTE-DEEP-AUDIT.md` memeriksa GO-R01..GO-R19 terhadap route catalog, actor, fencing, side effect, DTO minimum, concurrency, recovery, dan logical persistence.

- Hasil: 4 KRITIS, 8 TINGGI, 4 SEDANG, 3 RENDAH; belum ada route yang SIAP.
- Temuan historis: path renew GO-R03 dahulu tidak konsisten antara matriks dan addendum. **SUDAH DISELESAIKAN pada tingkat method/path** melalui persetujuan pengguna 30 November 2026; Candidate A dengan scope transaksi menjadi route canonical dan Candidate B tidak dipilih. Lihat §57.
- Completion GO-R15 tidak boleh menjadi route publik untuk cashier; perlakukan sebagai transisi domain/event handler internal setelah ada bukti kendaraan melintas yang tepercaya.
- Verifikasi/rekonsiliasi pembayaran harus memisahkan tindakan manual kasir dari ingress provider/service; konsep P0-04/06/07/08 telah disetujui, sedangkan detail kontrak/penyimpanan masih terbuka.
- Ingress provider/controller dan bukti perlintasan fisik belum siap diimplementasikan; konsep P0-05 telah disetujui, sedangkan protokol/penyimpanan masih terbuka dan hardware belum diuji.
- Audit ini hanya statis; GO-API-001..040, GAP-001..020, dan GDR-001..036 masih BERSTATUS RENCANA SAJA / BELUM DIJALANKAN / BELUM DIVERIFIKASI.

API-SPEC tetap DRAFT / BELUM SIAP UNTUK OPENAPI / BELUM DISETUJUI / BELUM DIKUNCI. Persetujuan P0-03 tidak diperluas.


## 56. Klarifikasi audit — inventaris claim Gate Out dan batas penyelesaian

Bagian ini melengkapi inventaris awal §5.3 berdasarkan audit silang Gate Out. Ini adalah klarifikasi inventaris draft, bukan persetujuan route atau OpenAPI.

### 56.1 Inventaris route lifecycle claim (kandidat saja)

| Operasi | Route kandidat | Status |
|---|---|---|
| Akuisisi / takeover | `POST /api/v1/parking-transactions/{transactionId}/claim` | Draft kandidat |
| Baca status claim | `GET /api/v1/parking-transactions/{transactionId}/claim` | Draft kandidat; tidak tercantum di inventaris asli §5.3 |
| Renew / heartbeat — kanonis | `POST /api/v1/parking-transactions/{transactionId}/claim/renew` | DISETUJUI — hanya method/path (Decision Register §20) |
| Renew / heartbeat — Kandidat B | `POST /api/v1/gate-out-claims/{claimId}/heartbeat` | DITOLAK / TIDAK DIPILIH; tidak boleh dipublikasikan sebagai alias |
| Release | `POST /api/v1/parking-transactions/{transactionId}/release-claim` | Draft kandidat; path inventaris yang ada dipertahankan |

**Route renew kanonis DISETUJUI sebagai Kandidat A (hanya method/path), sesuai §57 dan Decision Register §20. Kandidat B tidak dipilih dan tidak boleh dipublikasikan sebagai alias. Perilakunya hanya mengikuti semantik P0-03 yang disetujui: satu claim aktif per transaksi, lease 60 detik, heartbeat 20 detik, fencing, takeover setelah expiry, serta pemeliharaan state payment/gate-command.

### 56.2 Penyelesaian bukan route kasir

String `POST /api/v1/parking-transactions/{transactionId}/complete` dalam inventaris asli §5.3 harus ditafsirkan sebagai **transisi domain internal Backend yang masih kandidat**, bukan endpoint publik untuk kasir. Penyelesaian hanya boleh terjadi setelah bukti kendaraan melintas yang tepercaya tersedia dan seluruh guard transaksi terpenuhi. `GO-R15` tetap internal; command `EXECUTED` saja bukan bukti kendaraan melintas. Jangan publikasikan operasi ini sebagai route OpenAPI untuk kasir.

### 56.3 Ketertelusuran test

`GO-API-001..024` dan `GCR-001..024` tetap merupakan himpunan ID test yang berbeda. Cakupan kecocokan persis/dekat/sebagian/unik tercatat dalam `GO-R01-R04-ACCEPTANCE-TEST-CROSSWALK-v0.1.md`. Tidak ada ID yang dihapus atau dinomori ulang. Semua test tetap BERSTATUS RENCANA SAJA — BELUM DIJALANKAN — BELUM DIVERIFIKASI.

### 56.4 Kesiapan

GO-R03 hanya disetujui pada tingkat method/path; route belum siap diimplementasikan. DTO GO-R01..GO-R04, response envelope, pengiriman fencing, error, permission, persistence claim fisik, perilaku locking/clock, serta pemetaan endpoint-ke-kolom masih TERBUKA. API-SPEC tetap BELUM SIAP UNTUK OPENAPI.


### 56.5 Penjagaan status idempotency

Kontrak umum pada §39.5 harus dibaca sebagai **perilaku kandidat saja**. P0-04 disetujui secara konseptual menurut Decision Register v0.4; penyimpanan generik, cakupan per endpoint, fingerprint, rincian replay, retensi, persistensi, dan cakupan endpoint belum final. Jangan menganggap persistensi generik telah disetujui.

## 57. Keputusan route kanonis GO-R03 — 30 November 2026

**DISETUJUI — hanya method/path canonical:** `POST /api/v1/parking-transactions/{transactionId}/claim/renew`.

Keputusan ini menggantikan konflik route GO-R03 yang dicatat sebelumnya pada §§55–56 dan audit route pendukung. Kandidat B `POST /api/v1/gate-out-claims/{claimId}/heartbeat` tidak dipilih dan tidak boleh dipublikasikan sebagai alias.

Route ini memakai cakupan transaksi dan sekeluarga dengan route acquire/status. Pemilihan ini tidak memfinalkan DTO request/response, header claim/fencing, representasi token, response envelope, pemetaan HTTP/error, matriks authorization/permission, rate limiting, schema OpenAPI, implementasi, pemetaan database fisik, DDL, migration, rollback, ataupun deployment. Semua detail tersebut masih TERBUKA.

Perilaku P0-03 yang disetujui tidak berubah: satu claim aktif per transaksi, lease 60 detik, heartbeat 20 detik, fencing, takeover hanya setelah expiry, dan pemeliharaan state payment/gate-command. Test GO-API/GCR tetap berupa rencana dan belum dijalankan atau diverifikasi. API-SPEC tetap BELUM SIAP UNTUK OPENAPI.


---

## Lampiran sumber — Konsolidasi P0 untuk API

**Status sumber:** ADDENDUM DESAIN API WORKING — BELUM FINAL / BELUM DIKUNCI\
**Induk:** Draft API-SPEC v0.6. Lampiran ini tidak mengubah baseline PRD/TECHNICAL-SPEC/DATABASE-SCHEMA yang dikunci dan tidak menyetujui DTO, OpenAPI, pemetaan DB fisik, permission, kode, ataupun deployment.

## 1. Aturan API umum

- Backend tetap menjadi satu-satunya otoritas bisnis untuk transaksi, tarif, verifikasi pembayaran, authorization, dan izin membuka gate.
- X-Correlation-ID dipakai untuk traceability, bukan sebagai idempotency key.
- Mutasi yang memenuhi syarat memakai konsep idempotency generik yang disetujui dengan Idempotency-Key; cakupan endpoint dan kontrak wire masih TBD.
- Scope/key/fingerprint yang sama harus memutar ulang hasil tercatat dengan aman; key yang sama dengan fingerprint berbeda menghasilkan conflict. Status in-progress dan hasil uncertain tetap dibedakan dan memerlukan rekonsiliasi.
- Event perangkat/provider masuk memakai mekanisme receipt/deduplikasi event yang terpisah. Idempotency API tidak menjamin side effect eksternal terjadi tepat satu kali.
- UNKNOWN bukan success maupun failure. Hasil print, payment, command, event, dan file memerlukan jalur rekonsiliasi; retry buta yang tidak aman dilarang.
- Nominal IDR pada domain memakai satuan Rupiah bulat; floating-point bukan sumber kebenaran perhitungan. Tipe fisik PostgreSQL masih terbuka.
- Label state pada draft yang ada masih sementara sampai tabel transisi per entitas disetujui.

## 2. Perilaku P0 per domain API

### P0-01 Audit

Mutasi sensitif yang wajib diaudit harus menyimpan mutasi dan record audit wajib secara atomik. Jika penyimpanan audit wajib gagal, mutasi tidak boleh dilaporkan berhasil. Record harus mengaitkan user/service/device, tindakan, resource, waktu, hasil, sumber, alasan bila berlaku, before/after yang telah disanitasi, dan correlation. Baca/search/export dikendalikan permission dan diaudit. Secret tidak disertakan. Route dan DTO final masih TBD.

### P0-02 Tiket dan print

Transaksi dan tiket adalah resource terpisah. Satu transaksi memiliki paling banyak satu tiket utama. Percobaan print merupakan operasi turunan yang terpisah. Hasil print UNKNOWN ditahan untuk rekonsiliasi fisik. Retry memakai tiket/barcode yang sama dan tidak membuat tiket baru. Pembukaan otomatis Gate In memerlukan bukti penerbitan tiket yang berhasil dan tepercaya. Operasi transaksi, tiket, dispatch/hasil/rekonsiliasi print, dan otorisasi gate harus dapat dibedakan.

### P0-03 Claim Gate Out / GO-R03

Satu transaksi hanya memiliki satu claim aktif; lease 60 detik; heartbeat 20 detik; takeover hanya setelah expiry dengan generation fencing baru. Pemilik claim lama tidak boleh mengubah state setelah takeover. State payment dan gate-command tetap dipertahankan saat takeover.

Route canonical (method/path disetujui):

POST /api/v1/parking-transactions/{transactionId}/claim/renew

Jangan menyediakan POST /api/v1/gate-out-claims/{claimId}/heartbeat sebagai alias. Detail route/DTO/header/token/error/permission lainnya tetap draft.

### P0-04 Idempotency API

Setiap mutasi yang memenuhi syarat menetapkan scope, principal/source, key, canonical request fingerprint, perilaku replay, conflict, in-progress, penanganan side effect yang uncertain, dan retensi. Replay tidak boleh mengulangi side effect fisik printer/payment/gate. Efek eksternal memerlukan correlation dan rekonsiliasi tersendiri.

### P0-05 Deduplikasi inbound event

Autentikasi/otorisasi sumber; validasi payload dan state domain; identifikasi event dalam scope sumber; bandingkan canonical payload hash; simpan receipt durable sebelum ACK sukses; tangani event duplicate, conflict, terlambat, out-of-order, stale, dan quarantine. Sequence/epoch hanya digunakan bila didukung protokol sumber. Jangan mengklaim delivery exactly-once.

### P0-06/P0-07 Pembayaran dan nominal

Bedakan amountDue, allocatedAmount, cashReceived, changeAmount, cashRetained, dan currency.

Untuk satu tender tunai: cashReceived >= amountDue; changeAmount = cashReceived - amountDue; allocatedAmount = amountDue; cashRetained = cashReceived - changeAmount. Kas tidak cukup harus ditolak. Backend menjadi sumber kebenaran kembalian. Jangan menerapkan semantik tunai pada pembayaran non-tunai. Mixed tender tetap tidak aktif.

Jika uang tunai mungkin sudah diterima sebelum crash tetapi belum ada durable commit, kasir harus mengonfirmasi kondisi fisik; selisih/ketidakpastian masuk review, tidak boleh ada posting duplikat, dan gate tetap tertutup. Jika commit berhasil tetapi response hilang, replay idempotent mengembalikan hasil commit. Nilai IDR adalah satuan Rupiah bulat; tipe DB fisik dan detail serialisasi wire masih terbuka.

### P0-08 Lifecycle

Setiap resource memiliki lifecycle sendiri. API tidak boleh memakai satu field status generik untuk mencampur transaksi, payment, approval, rekonsiliasi, health perangkat, eksekusi command, atau lease claim. Label UI hanya untuk presentasi. Koreksi pada resource terminal memerlukan compensating action yang terotorisasi.

### P0-09 Pembukaan gate manual

Satu request logis yang terotorisasi membuat satu command unik sekali pakai untuk satu gate dan satu tujuan. Retry/rekonsiliasi mengacu ke command yang sama. Command baru hanya boleh dibuat setelah hasil sebelumnya dan state gate direkonsiliasi. UNKNOWN harus fail-closed. Command diterima/terkirim/tereksekusi bukan bukti kendaraan telah lewat. Pembukaan manual tidak boleh merekayasa bukti payment/tiket/perlintasan atau melewati state P0-02/P0-03/P0-04 yang belum terselesaikan tanpa kebijakan darurat terpisah yang disetujui.

### P0-10 Metadata file

Upload/retrieval memakai identitas file logis yang stabil; path filesystem client/storage key tidak pernah menjadi sumber otoritatif. Validasi tujuan, otorisasi, media type, ukuran, dan konten. File asli dipertahankan; derivative memiliki identitas terpisah. Partial failure metadata/binary harus dapat dideteksi dan direkonsiliasi. Backup/restore mencakup metadata dan bytes. Route, format, batas ukuran, scanning, encryption, dan retensi final masih TBD.

## 3. Checklist kontrak endpoint

Sebelum route dinyatakan final, tetapkan method/path, pemilik resource, actor/service, permission, DTO/validasi, status sukses/error, idempotency, concurrency/fencing/version, audit event, korelasi event, side effect, perilaku UNKNOWN/recovery, referensi persistence, dan bukti acceptance-test.

## 4. Item terbuka

Selesaikan DCR-01..DCR-28 terhadap P0-04 dan security review; inventaris endpoint dan DTO; matriks authorization; kontrak sumber event; retensi idempotency; verifikasi pembayaran khusus provider; kategori/batas/scanning/encryption/retensi file; transisi state final P0-08; serta rekonsiliasi baseline DB asli.

**Status:** Sinkronisasi konseptual selesai; belum OpenAPI-ready dan belum siap implementasi.
