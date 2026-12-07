# D’FIXER PARKING — SCHEMA DATABASE KANDIDAT REBASELINE

**Status:** KANDIDAT — BELUM DISETUJUI — BELUM DIKUNCI\
**Sumber:** DATABASE-SCHEMA.md (rekonstruksi repository; bukan salinan verbatim baseline asli yang terverifikasi)\
**Cakupan crosswalk:** RBL-DB-001 sampai RBL-DB-128

> Dokumen ini membawa seluruh materi dan kebutuhan dari rekonstruksi schema agar kebutuhan data dan catatan TBD tidak hilang. Status pada bagian-bagian lama merupakan riwayat revisi; dokumen kandidat ini bukan baseline fisik dan bukan migration. Persetujuan P0 bersifat konseptual pada cakupan yang tercatat di REBASELINE-CROSSWALK.md. Nama tabel/kolom, tipe, constraint, index, locking, retensi, dan DDL tetap harus ditinjau sebelum menjadi keputusan implementasi.

---

# D’FIXER PARKING — SKEMA DATABASE
## Konsolidasi Rekonstruksi — Draft v0.1 (Belum Baseline)

> **STATUS DOKUMEN KONSOLIDASI: DRAFT UNTUK AUDIT — BELUM DIKUNCI.**
> Paket ini merupakan penyusunan ulang dari artefak Library dan keputusan yang tercatat dalam history percakapan. Ini bukan salinan verbatim dokumen asli yang pernah disetujui. Baseline PRD v1.0, TECHNICAL-SPEC v1.0, dan DATABASE-SCHEMA v1.0 tetap menjadi acuan keputusan sampai rekonsiliasi dan persetujuan konsolidasi selesai.
> Keputusan APPROVED dipertahankan; PROPOSED dan TBD tidak dinaikkan statusnya. Tidak ada migrasi database, perubahan kode, atau deployment yang dilakukan oleh paket dokumentasi ini.

# D’FIXER PARKING
# DATABASE-SCHEMA.md

**Versi naskah:** 1.0-R4 (rekonstruksi; CHANGE-001 + P0-01 detail + P0-02 approved)\
**Status:** REKONSTRUKSI R4 — P0-01..P0-10 DISETUJUI SECARA KONSEPTUAL PER DECISION REGISTER v0.4; DETAIL FISIK DAN BASELINE CHECK MASIH TERBUKA
**Acuan:** PRD.md v1.0 dan TECHNICAL-SPEC.md v1.0\
**Database:** PostgreSQL\
**Bahasa:** Indonesia

> **CHANGE-001 (approved 29 November 2026):** Fitur saldo/deposit member dihapus. Tidak ada `membership_accounts`, `membership_ledger`, top-up, debit saldo, balance adjustment, atau refund deposit. Paket membership yang dipertahankan adalah bulanan/tahunan; benefit khusus hanya berupa konfigurasi hak/benefit, bukan saldo. QR/RFID, banyak kendaraan per member, satu sesi aktif lintas kendaraan, expiry check saat Gate Out, dan tarif publik saat membership kedaluwarsa tetap berlaku. Dokumen ini adalah revisi kerja R2; baseline DATABASE-SCHEMA v1.0 yang telah dikunci tidak ditimpa.

> **Catatan rekonstruksi:** Dokumen ini disusun kembali dari keputusan database, hasil Final Consistency Audit, dan ringkasan pembahasan yang tersedia. Ini bukan salinan verbatim file asli yang pernah disetujui. Baseline `DATABASE-SCHEMA.md v1.0` sebelumnya telah disetujui dan dikunci pengguna; naskah rekonstruksi ini perlu diperiksa untuk memastikan seluruh nama tabel, kolom, tipe data, constraint, dan relasi sesuai dengan dokumen asli. Jangan menganggap nama teknis yang belum pernah dikonfirmasi sebagai keputusan final. Seluruh item TBD tetap terbuka.

---

## 1. Tujuan, Ruang Lingkup, dan Prinsip Database

### 1.1 Tujuan

Dokumen ini menjadi acuan struktur data PostgreSQL D’FIXER PARKING, termasuk entitas, relasi, integritas referensial, constraint, transaksi, audit, konfigurasi, perangkat, pembayaran, pelaporan, backup, dan retensi.

### 1.2 Ruang lingkup

Database mendukung:
- satu lokasi parkir pada versi awal;
- banyak Gate In dan Gate Out yang dapat dikonfigurasi;
- transaksi kendaraan, tiket, tarif, membership, privilege, exemption;
- pembayaran, refund, shift kasir, kas operasional, dan rekonsiliasi;
- pengguna, role, permission, session, approval, dan audit;
- perangkat, command gate, status perangkat, alert, dan incident;
- maintenance, work order, backup, file metadata, dan konfigurasi sistem.

### 1.3 Prinsip wajib

1. PostgreSQL pusat adalah sumber kebenaran data operasional.
2. Backend adalah satu-satunya jalur akses bisnis ke database.
3. Integritas data harus dijaga di level aplikasi dan database.
4. Foreign key, unique constraint, check constraint, dan index digunakan secara eksplisit.
5. Perubahan historis penting dicatat, bukan ditimpa tanpa jejak.
6. Transaksi pembayaran, tiket, gate command, dan shift harus aman terhadap retry serta request paralel.
7. Data yang memiliki nilai audit/keuangan tidak boleh dihapus melalui alur normal.
8. Snapshot menyimpan konteks aturan yang berlaku pada waktu transaksi.
9. File biner disimpan di Local File Storage; database menyimpan metadata dan referensi.
10. Setiap kelompok konfigurasi harus memiliki satu sumber kebenaran.
11. Tidak ada database transaksi offline terpisah di komputer kasir.
12. Desain ini untuk satu lokasi; multi-location bukan bagian scope awal.

---

## 2. Konvensi Skema dan Tipe Data

### 2.1 Konvensi penamaan

- Nama tabel dan kolom menggunakan `snake_case`.
- Nama tabel menggunakan bentuk jamak secara konsisten.
- Primary key menggunakan identifier yang konsisten.
- Foreign key menggunakan pola `<entity>_id`.
- Timestamp operasional disimpan dengan zona waktu (`timestamptz`) dan disajikan menurut zona waktu lokasi.
- Nilai uang menggunakan `numeric`, bukan floating point.
- Boolean digunakan untuk flag sederhana; status lifecycle menggunakan nilai status yang tervalidasi.
- Kolom waktu, status, dan relasi yang sering dicari harus memiliki index sesuai pola query.

### 2.2 Tipe data yang direkomendasikan

| Kebutuhan | Tipe PostgreSQL |
|---|---|
| Identifier internal | UUID atau BIGINT sesuai keputusan implementasi |
| Nominal uang | NUMERIC(18,2) atau presisi yang disetujui |
| Waktu kejadian | TIMESTAMPTZ |
| Tanggal bisnis | DATE |
| Durasi | BIGINT/INTEGER dalam satuan yang dinyatakan jelas |
| Status | VARCHAR dengan CHECK atau PostgreSQL ENUM setelah evaluasi |
| Data terstruktur tambahan | JSONB dengan validasi schema di Backend |
| Boolean | BOOLEAN |
| Nomor urut | BIGINT/sequence/atomic counter |

**TBD:** pilihan final UUID vs BIGINT, presisi nominal, strategi enum, format nomor transaksi/tiket, dan standar timezone lokasi harus ditetapkan pada implementasi/migration baseline.

### 2.3 Kolom umum

Kolom berikut digunakan bila relevan, bukan dipaksakan pada semua tabel:
- `id`
- `created_at`
- `created_by`
- `updated_at`
- `updated_by`
- `status`
- `version` atau concurrency token
- `deleted_at` hanya untuk entitas yang memang mengizinkan soft disable; bukan untuk menghapus histori keuangan/transaksi.

Waktu pembuatan dan perubahan harus menggunakan sumber waktu server yang konsisten. Kolom audit khusus tetap diperlukan untuk perubahan sensitif.

---

## 3. Domain Lokasi, Gate, Perangkat, dan Identitas

### 3.1 `parking_locations`

Mewakili lokasi fisik parkir. Pada versi awal hanya satu lokasi aktif yang menjadi scope operasional.

Kolom konseptual:
- `id`
- `location_code` — unik
- `name`
- `address`
- `timezone`
- `is_active`
- `created_at`
- `updated_at`

Constraint:
- `location_code` unik.
- Zona waktu wajib valid.
- Lokasi yang telah memiliki transaksi historis tidak dihapus secara fisik.

### 3.2 `gates`

Mewakili Gate In atau Gate Out.

Kolom konseptual:
- `id`
- `location_id` FK
- `gate_code`
- `gate_name`
- `gate_type` — `IN` / `OUT`
- `operational_status`
- `is_enabled`
- `created_at`
- `updated_at`

Constraint:
- Kombinasi lokasi dan `gate_code` unik.
- `gate_type` harus bernilai yang diizinkan.
- Gate yang telah memiliki histori dinonaktifkan, bukan dihapus.
- Setiap transaksi menyimpan gate sumber yang relevan.

### 3.3 `devices`

Registry perangkat fisik/logis.

Kolom konseptual:
- `id`
- `device_code` — unik
- `device_type`
- `gate_id` FK nullable jika perangkat tidak melekat pada satu gate
- `device_name`
- `manufacturer`
- `model`
- `serial_number`
- `connection_type`
- `network_address` atau konfigurasi koneksi yang diamankan
- `firmware_version`
- `identity_status`
- `operational_status`
- `last_seen_at`
- `is_enabled`
- `created_at`
- `updated_at`

Ketentuan:
- Identitas perangkat harus unik dan dapat dicabut.
- Credential rahasia tidak disimpan sebagai plaintext.
- Penghapusan perangkat historis dilarang melalui alur normal; gunakan disable/retire.
- Perangkat yang belum diuji tidak boleh ditandai kompatibel produksi.

### 3.4 `device_credentials`

Menyimpan referensi/metadata credential perangkat, bukan secret plaintext.

Kolom konseptual:
- `id`
- `device_id` FK
- `credential_type`
- `credential_fingerprint` atau hash/reference
- `issued_at`
- `expires_at`
- `revoked_at`
- `status`

Credential harus dapat dirotasi dan dicabut. Detail token format, secret vault, dan mTLS masih TBD.

### 3.5 `device_status_history`

Riwayat status perangkat.

Kolom konseptual:
- `id`
- `device_id` FK
- `status`
- `observed_at`
- `source`
- `details` JSONB tervalidasi

Data ini menjadi dasar riwayat health dan investigasi incident. Retensi monitoring masih TBD.

---

## 4. Domain Pengguna, Peran, Izin, Sesi, dan Persetujuan

### 4.1 `users`

Menyimpan identitas pengguna aplikasi.

Kolom konseptual:
- `id`
- `username` — unik
- `display_name`
- `email` nullable/unik bila digunakan
- `password_hash`
- `is_active`
- `created_at`
- `updated_at`
- `last_login_at`

Password disimpan dalam bentuk hash BCrypt melalui mekanisme autentikasi yang disepakati. Password plaintext tidak boleh disimpan.

### 4.2 `roles`

Role baseline:
- Super Admin
- Admin
- Supervisor
- Cashier
- Operator
- Maintenance Technician

Kolom konseptual:
- `id`
- `role_code` — unik
- `role_name`
- `description`
- `is_system_role`

### 4.3 `permissions`

Kolom konseptual:
- `id`
- `permission_code` — unik
- `module`
- `action`
- `description`

### 4.4 `user_roles`

Relasi many-to-many pengguna dan role:
- `user_id` FK
- `role_id` FK
- `assigned_at`
- `assigned_by` FK ke users

Unique constraint pada pasangan `user_id`, `role_id`.

### 4.5 `role_permissions`

Relasi many-to-many role dan permission:
- `role_id` FK
- `permission_id` FK
- `created_at`

Unique constraint pada pasangan `role_id`, `permission_id`.

Matriks permission lengkap masih TBD dan harus disetujui sebelum produksi.

### 4.6 `user_sessions`

Mencatat sesi aktif/revoked:
- `id`
- `user_id` FK
- `workstation_id` atau identitas perangkat klien
- `session_token_hash`/identifier aman
- `created_at`
- `last_activity_at`
- `expires_at`
- `revoked_at`
- `revocation_reason`
- `status`

Aturan satu sesi aktif per user per komputer ditegakkan dengan validasi Backend dan constraint/index yang sesuai. Token mentah tidak disimpan.

### 4.7 `workstations`

Registry komputer server/kasir/dashboard:
- `id`
- `workstation_code` unik
- `workstation_name`
- `workstation_type`
- `registered_at`
- `last_seen_at`
- `status`
- `is_enabled`

### 4.8 `approval_requests`

Mencatat permintaan tindakan yang memerlukan persetujuan:
- `id`
- `request_type`
- `resource_type`
- `resource_id`
- `requested_by` FK users
- `requested_at`
- `reason`
- `approval_status`
- `reviewed_by` FK users nullable
- `reviewed_at`
- `review_note`
- `result_reference`

Permintaan dan keputusan approval harus dapat ditelusuri. `approval_requests` digunakan untuk approval generik selain refund dan manual gate opening yang telah memiliki entitas khusus. `refund_approvals` adalah catatan kanonis keputusan approval refund sesuai FIX-05. Approval manual gate opening dicatat pada entitas khususnya. Backend harus mencegah dua sumber approval untuk tindakan bisnis yang sama. Pasangan `resource_type/resource_id` bukan FK database dan harus dibatasi serta divalidasi Backend.

### 4.9 `audit_logs` — rancangan konseptual jejak audit (P0-01 DISETUJUI SECARA KONSEPTUAL)

> Bagian ini adalah rancangan konseptual. P0-01 disetujui secara konseptual dalam Decision Register v0.4; definisi ini tetap bukan tabel fisik baseline yang disetujui atau migration-ready.

**Tujuan:** satu append-only record untuk tindakan sensitif, perubahan state penting, keputusan otorisasi, hasil operasi, dan aktivitas administrasi yang perlu ditelusuri. `audit_logs` bukan pengganti operational/application logs, payment events, gate command events, atau incident events; tabel ini menyimpan jejak siapa melakukan apa, terhadap resource mana, kapan, dari sumber mana, dan dengan hasil apa.

**Kolom konseptual yang direkomendasikan:**

| Kolom | Tipe konseptual | Ketentuan |
|---|---|---|
| `id` | UUID / BIGINT identity | Primary key internal; tidak digunakan sebagai ID publik bila tidak perlu |
| `event_id` | UUID | ID audit publik/idempotent; UNIQUE dan dibuat Backend |
| `occurred_at` | TIMESTAMPTZ | Waktu tindakan terjadi menurut sumber tepercaya; UTC |
| `recorded_at` | TIMESTAMPTZ | Waktu record diterima database; default server `clock_timestamp()` dan menjadi timestamp pagination kanonis |
| `actor_type` | VARCHAR/CHECK | `USER`, `SERVICE`, `DEVICE`, `SYSTEM` |
| `actor_user_id` | FK users nullable | Wajib hanya untuk `USER` |
| `actor_service_instance_id` | FK hardware_service_instances nullable | Wajib hanya untuk `SERVICE` yang terdaftar pada `hardware_service_instances`; komponen internal seperti Backend API/recovery worker dicatat sebagai `SYSTEM` dengan `system_component_code` |
| `actor_device_id` | FK devices nullable | Wajib hanya untuk `DEVICE` |
| `workstation_id` | FK workstations nullable | Konteks workstation; wajib bila tindakan berasal dari workstation terdaftar |
| `system_component_code` | VARCHAR nullable | Identitas komponen untuk `SYSTEM`; mis. `backend-api`, `recovery-worker` |
| `action_code` | VARCHAR | Kode aksi stabil dan terkontrol, bukan teks bebas |
| `resource_type` | VARCHAR | Nama resource/domain stabil |
| `resource_id` | VARCHAR nullable | ID resource; nullable untuk event global/authentication yang belum terkait resource |
| `result_status` | VARCHAR/CHECK | `SUCCEEDED`, `FAILED`, `DENIED`, `UNKNOWN` |
| `reason_code` | VARCHAR nullable | Kode alasan terkontrol jika tersedia |
| `reason_text` | TEXT nullable | Alasan manusia; wajib untuk aksi yang diwajibkan policy |
| `source_app` | VARCHAR nullable | `dashboard`, `cashier`, `server-app`, `hardware-service`, dll. |
| `source_ip` | INET nullable | Hanya bila relevan dan kebijakan privasi mengizinkan |
| `correlation_id` | UUID nullable | Menghubungkan satu alur lintas API/service |
| `causation_event_id` | UUID nullable | Menghubungkan event pemicu bila ada |
| `request_id` | UUID nullable | ID request API, bukan pengganti `event_id` |
| `before_data` | JSONB nullable | Field yang berubah saja; allowlist, redacted |
| `after_data` | JSONB nullable | Field yang berubah saja; allowlist, redacted |
| `metadata` | JSONB nullable | Metadata terstruktur yang telah disanitasi |
| `schema_version` | SMALLINT | Versi payload audit untuk evolusi skema |

**Constraint dan integritas:**
1. `event_id` UNIQUE.
2. Actor consistency: tepat satu identitas actor sesuai `actor_type`; `SYSTEM` menggunakan `system_component_code`, bukan user/service/device ID. `workstation_id` adalah konteks tambahan, bukan actor kedua.
3. `result_status` dibatasi pada nilai yang ditetapkan.
4. `action_code` dan `resource_type` wajib non-empty; panjang dibatasi.
5. FK actor/workstation menggunakan `ON DELETE RESTRICT`; akun/perangkat/service historis dinonaktifkan, bukan dihapus.
6. `resource_type/resource_id` adalah polymorphic reference dan bukan FK; Backend wajib membatasi `resource_type` ke registry resource yang dikenal.
7. `before_data`, `after_data`, dan `metadata` harus object JSON, ukuran payload dibatasi, dan field sensitif di-redact sebelum persist.

**Index awal:**
- UNIQUE (`event_id`).
- (`recorded_at` DESC, `id` DESC) untuk timeline dan pagination.
- (`actor_type`, `actor_user_id`, `recorded_at` DESC) untuk investigasi user.
- (`actor_service_instance_id`, `recorded_at` DESC) dan (`actor_device_id`, `recorded_at` DESC).
- (`resource_type`, `resource_id`, `recorded_at` DESC) untuk histori resource.
- (`action_code`, `recorded_at` DESC).
- (`correlation_id`) dan (`request_id`) bila tidak null.
Index harus divalidasi dengan `EXPLAIN ANALYZE`; jangan membuat GIN index untuk seluruh JSONB sebelum ada kebutuhan query yang terbukti.

**Append-only dan keamanan:**
- Runtime application role hanya memperoleh `INSERT` dan `SELECT` sesuai kebutuhan; tidak diberi `UPDATE`, `DELETE`, `TRUNCATE`, atau hak mengubah trigger/schema.
- Audit table owner/migration role terpisah dari runtime role.
- Trigger database menolak `UPDATE` dan `DELETE`; privilege juga harus menolak `TRUNCATE`. Trigger saja tidak cukup terhadap table owner/superuser.
- Tidak ada endpoint aplikasi untuk create/update/delete audit record. Record ditulis oleh Backend melalui audit writer terpusat.
- Koreksi dilakukan dengan event baru yang mereferensikan event lama melalui `causation_event_id` atau metadata koreksi; record lama tidak disentuh.
- Akses baca audit dibatasi permission khusus; export dan akses investigasi sensitif ikut diaudit.
- Retensi logis: permanen sesuai keputusan proyek; tidak ada purge otomatis. Backup audit wajib termasuk backup database. Retensi fisik/partitioning hanya boleh dirancang dengan mekanisme arsip yang dapat dibuktikan dan tanpa kehilangan histori.
- Database owner/superuser tetap merupakan trust boundary. Untuk tamper evidence yang lebih kuat, tambahkan salinan backup off-host immutable/WORM dan audit akses administratif; hash-chain global tidak diwajibkan pada tahap ini karena kompleksitas concurrency dan recovery.

**Aturan transaksi penulisan:**
- Untuk mutasi bisnis sensitif yang sukses, audit row dan perubahan domain harus commit dalam transaksi database yang sama. Jika audit insert gagal, transaksi bisnis ikut rollback (fail closed).
- Untuk aksi ditolak/gagal sebelum mutasi (mis. login gagal, permission denied), Backend mencoba menulis audit record secara terpisah; kegagalan audit harus memicu alert operasional dan tidak boleh disamarkan.
- Event eksternal asynchronous yang telah diterima dicatat pada event receipt domain terkait; audit record merekam keputusan/efek bisnis, bukan menyalin payload mentah provider/perangkat.
- Audit record untuk satu operasi memakai `event_id` stabil agar retry tidak membuat audit ganda; dedupe request/event P0-04/P0-05 tetap menjadi mekanisme terpisah.

**Data yang dilarang disimpan:** password, password hash, access/refresh token, API key, private key, cookie/session secret, full payment-card data, PIN, QR/RFID secret mentah, credential perangkat, payload provider mentah yang memuat secret, dan foto/binary. Simpan fingerprint/reference yang aman bila benar-benar dibutuhkan.

**Retensi dan operasi:** audit tidak boleh dihapus melalui aplikasi normal. Restore backup harus mempertahankan audit. Akses administrator database, perubahan privilege, migration yang menyentuh audit, dan restore harus dicatat pada kanal audit eksternal/OS bila database audit belum tersedia selama tindakan tersebut.
---

## 5. Domain Kendaraan, Tiket, dan Transaksi Parkir

### 5.1 `vehicles`

Identitas kendaraan:
- `id`
- `plate_number_normalized`
- `plate_number_display`
- `vehicle_category_id` FK
- `created_at`
- `updated_at`
- `is_active`

Nomor polisi tidak boleh diasumsikan selalu unik sepanjang masa karena perubahan/duplikasi administratif mungkin terjadi; aturan uniqueness perlu ditetapkan sesuai kebijakan data dan histori.

### 5.2 `vehicle_categories`

Kategori kendaraan untuk tarif dan laporan:
- `id`
- `category_code` unik
- `category_name`
- `is_active`

### 5.3 `parking_transactions`

Entitas kanonis sesi/proses bisnis parkir dari Gate In sampai Gate Out. Identitas dan lifecycle tiket tidak disimpan sebagai kolom duplikat di tabel ini.

Kolom konseptual:
- `id` — primary key.
- `transaction_number` — UNIQUE.
- `vehicle_id` FK nullable sampai kendaraan diidentifikasi.
- `vehicle_category_id` FK/snapshot kategori.
- `entry_gate_id` FK NOT NULL.
- `exit_gate_id` FK nullable sampai keluar.
- `entry_device_id` FK nullable.
- `exit_device_id` FK nullable.
- `entry_at` TIMESTAMPTZ.
- `exit_at` TIMESTAMPTZ nullable.
- `transaction_status` — lifecycle sesi parkir, terpisah dari status tiket dan print job.
- `tariff_snapshot_id` FK NOT NULL.
- `membership_snapshot_id` FK nullable.
- `exemption_snapshot_id` FK nullable.
- `gross_amount`, `discount_amount`, `final_amount`.
- `paid_amount` — projection/cache pembayaran terverifikasi, bukan sumber kebenaran.
- `change_amount` — projection/cache kembalian tunai, bukan sumber kebenaran.
- `created_at`, `updated_at`, `version`.

Aturan:
- `transaction_number` unik.
- Tidak ada kolom `ticket_number`, `ticket_barcode_value`, `ticket_status`, atau `print_status` pada tabel transaksi; sumber kebenaran atribut tiket berada di `parking_tickets`.
- Transaksi Gate In dan pembuatan tiket utama dilakukan dalam satu transaksi database atomik.
- Satu transaksi mempunyai paling banyak satu tiket utama; tiket utama dibuat pada alur Gate In sebelum print dispatch.
- Transaksi tidak boleh dianggap siap membuka gate hanya karena row transaksi/tiket berhasil dibuat.
- Pembatalan transaksi harus menyimpan alasan, aktor, waktu, dan jejak audit.
- `tariff_snapshot_id` wajib menunjuk snapshot kanonis.
- **AUD-06:** `payments` dan catatan keuangan terkait adalah sumber kebenaran pembayaran aktual. `paid_amount`/`change_amount` hanya projection/cache yang dapat dibangun ulang dan direkonsiliasi.
- Jangan menghapus transaksi historis.

### 5.4 `parking_tickets`

Entitas kanonis identitas tiket/barcode yang menjadi bukti akses kendaraan. P0-02 menetapkan tabel ini terpisah dari `parking_transactions`.

Kolom konseptual:
- `id` — primary key.
- `parking_transaction_id` FK NOT NULL ke `parking_transactions.id`, UNIQUE.
- `ticket_number` — UNIQUE NOT NULL.
- `barcode_value` — UNIQUE NOT NULL; nilai opaque/acak yang tidak mudah ditebak.
- `ticket_status` — lifecycle tiket terpisah dari transaction status dan print-job status.
- `created_at` / `issued_at` sesuai definisi waktu penerbitan; `issued_at` hanya diisi saat tiket dinyatakan berhasil diterbitkan.
- `used_at` nullable.
- `invalidated_at` nullable.
- `invalidation_reason` nullable.
- `invalidated_by` FK nullable ke users bila pembatalan dilakukan user.

Constraint/aturan:
- `parking_transaction_id` UNIQUE + NOT NULL: satu tiket utama maksimum untuk satu transaksi; setiap tiket wajib memiliki tepat satu transaksi.
- `ticket_number` dan `barcode_value` UNIQUE.
- FK `parking_transaction_id` menggunakan `ON DELETE RESTRICT`.
- Tiket dibuat dengan status awal `PENDING_PRINT`; pembuatan row bukan bukti cetak berhasil.
- Status `ISSUED` hanya setelah hasil cetak terverifikasi melalui sumber tepercaya dan guard Backend terpenuhi.
- `UNKNOWN`/ketidakpastian hasil cetak menahan tiket pada status rekonsiliasi; barcode tetap sama dan tidak diterbitkan ulang.
- Tiket `VOIDED`/invalidated tidak dapat digunakan Gate Out; tiket `USED` tidak dapat digunakan ulang.
- Pembatalan tiket tidak menghapus transaksi, print jobs, pembayaran, atau audit history.
- Tidak ada penghapusan fisik melalui alur aplikasi normal.

### 5.4.1 `ticket_print_jobs`

Mencatat setiap permintaan/perintah dan percobaan cetak untuk satu tiket. Satu tiket dapat memiliki beberapa print job, tetapi seluruh retry normal menggunakan `ticket_id`, `ticket_number`, dan `barcode_value` yang sama.

Kolom konseptual:
- `id` — print job ID.
- `ticket_id` FK NOT NULL ke `parking_tickets.id`.
- `attempt_number` — nomor urut percobaan dalam tiket; UNIQUE bersama `ticket_id`.
- `printer_device_id` FK NOT NULL ke `devices.id`.
- `workstation_id` FK nullable ke `workstations.id`.
- `requested_at`, `sent_at`, `result_received_at` TIMESTAMPTZ.
- `command_id` UNIQUE untuk command hardware terkait.
- `device_event_id` nullable; unique dalam scope sumber bila event identity tersedia.
- `print_job_status` — `REQUESTED`, `SENT`, `CONFIRMED_PRINTED`, `CONFIRMED_NOT_PRINTED`, `UNKNOWN`, `RECONCILIATION_REQUIRED`, `FAILED`.
- `result_source` / `evidence_reference` nullable.
- `error_code`, `error_detail` nullable.
- `correlation_id` UUID.
- `created_at`.

Aturan:
- Print job immutable setelah hasil final; koreksi hasil melalui event/reconciliation record baru, bukan menimpa histori.
- `SENT`, printer READY, atau ACK penerimaan command tidak sama dengan `CONFIRMED_PRINTED`.
- `CONFIRMED_PRINTED` memerlukan bukti dari jalur hardware tepercaya yang didefinisikan implementasi dan tidak boleh berasal dari klaim bebas client UI.
- Satu tiket dapat memiliki banyak print job; tidak ada print job yang boleh mengganti identitas tiket.
- Hasil `UNKNOWN` mengubah transaksi/tiket ke kondisi rekonsiliasi dan memblokir gate-open authorization.
- Retry hanya boleh dilakukan setelah Operator melakukan pemeriksaan fisik dan menyatakan `CONFIRMED_NOT_PRINTED`; retry membuat print job baru untuk tiket/barcode yang sama.
- Jika hasil fisik tidak dapat dipastikan, transaksi tetap ditahan; tidak ada retry otomatis.
- Bila pemeriksaan menemukan tiket sudah tercetak, sistem harus merekonsiliasi tiket yang sama; tidak membuat barcode/tiket baru.
- Penggantian tiket fisik yang rusak/terbukti sudah tercetak memerlukan prosedur pembatalan/penggantian terotorisasi yang terpisah dan keputusan desain lanjutan; tidak termasuk retry normal P0-02.

### 5.4.2 `ticket_print_reconciliations`

Catatan pemeriksaan fisik Operator untuk print outcome yang tidak pasti.

Kolom konseptual:
- `id`.
- `ticket_id` FK NOT NULL.
- `print_job_id` FK NOT NULL.
- `checked_by` FK users NOT NULL (Operator berwenang).
- `checked_at` TIMESTAMPTZ NOT NULL.
- `physical_outcome` — `TICKET_NOT_FOUND`, `TICKET_FOUND_READABLE`, `TICKET_FOUND_DAMAGED`, `INCONCLUSIVE`.
- `reason` TEXT NOT NULL.
- `evidence_file_object_id` FK nullable ke `file_objects`.
- `decision` — `ALLOW_RETRY_SAME_TICKET`, `CONFIRM_EXISTING_TICKET`, `KEEP_ON_HOLD`.
- `created_at`.

Aturan:
- Rekonsiliasi fisik wajib untuk print outcome UNKNOWN sebelum retry.
- `TICKET_NOT_FOUND` yang diverifikasi mengizinkan retry menggunakan tiket/barcode yang sama.
- `TICKET_FOUND_READABLE` merekonsiliasi tiket yang sudah ada; tidak ada print ulang otomatis.
- `TICKET_FOUND_DAMAGED` dan `INCONCLUSIVE` tetap ditahan untuk prosedur lanjutan; tidak boleh otomatis membuat tiket baru.
- Pemeriksaan dan keputusan dicatat dalam audit log; bukti foto opsional mengikuti policy evidence.
- Hanya Operator dengan permission yang sesuai dapat melakukan pemeriksaan; Backend tetap memvalidasi state dan permission.

### 5.5 `transaction_vehicle_events`

Riwayat perubahan identifikasi kendaraan:
- `id`
- `parking_transaction_id` FK
- `old_plate_number`
- `new_plate_number`
- `source`
- `changed_by` FK users nullable
- `changed_at`
- `reason`

Digunakan untuk mempertahankan histori koreksi plat dan sumber identifikasi.

### 5.6 `transaction_calculations`

Riwayat kalkulasi transaksi yang immutable:
- `id`
- `parking_transaction_id` FK
- `calculation_version`
- `calculated_at`
- `calculation_input` JSONB tervalidasi
- `calculation_result` JSONB tervalidasi
- `gross_amount`
- `discount_amount`
- `final_amount`
- `calculated_by`/source

Setiap kalkulasi ulang membuat record baru; record kalkulasi lama tidak ditimpa. Struktur JSON wajib divalidasi di Backend.

### 5.7 `transaction_photos`

Metadata foto transaksi:
- `id`
- `parking_transaction_id` FK
- `device_id` FK
- `photo_type` — entry/exit/other sesuai enum
- `captured_at`
- `file_object_id` FK NOT NULL ke `file_objects.id`
- `capture_status`
- `capture_metadata` JSONB nullable dan tervalidasi

**AUD-02:** `file_objects` adalah satu-satunya sumber kebenaran metadata storage (`storage_path`, `content_hash`, `file_size`, `mime_type`, nama file, kategori, retensi). `transaction_photos` hanya menyimpan relasi transaksi/perangkat dan metadata pengambilan foto. FK `file_object_id` memakai `ON DELETE RESTRICT`; metadata storage tidak digandakan di tabel foto.

---

## 6. Domain Tarif dan Snapshot Tarif

### 6.1 `tariff_plans`

Identitas paket tarif:
- `id`
- `tariff_code` unik
- `tariff_name`
- `description`
- `is_active`
- `effective_from`
- `effective_until` nullable
- `created_at`
- `updated_at`

### 6.2 `tariff_rules`

Aturan tarif berdasarkan kategori dan konfigurasi:
- `id`
- `tariff_plan_id` FK
- `vehicle_category_id` FK
- `calculation_type`
- `initial_duration`
- `initial_amount`
- `subsequent_duration`
- `subsequent_amount`
- `grace_entry_enabled`
- `grace_entry_duration`
- `grace_billing_enabled`
- `grace_billing_duration`
- `grace_billing_scope`
- `daily_cap_amount`
- `lifetime_cap_amount`
- `partial_period_policy`
- `rounding_policy`
- `progression_24h_policy` — `RESET` atau `CONTINUE` untuk tarif progresif berulang
- `effective_from`
- `effective_until`
- `is_active`

Nama dan granularitas kolom final mengikuti formula tarif yang disepakati; formula, rounding, edge cases, dan test vectors tetap TBD. `progression_24h_policy` wajib disalin ke `tariff_snapshots.snapshot_data`. `RESET` mengulang urutan progresif pada batas 24 jam sesuai definisi aturan; `CONTINUE` melanjutkan urutan tanpa reset. Definisi batas waktu, zona waktu, rumus, dan test vectors tetap TBD.

### 6.3 `tariff_snapshots` — snapshot kanonis

Tabel snapshot tarif kanonis yang membekukan konfigurasi tarif saat transaksi masuk.

Kolom konseptual:
- `id`
- `source_tariff_plan_id` nullable/FK
- `snapshot_version`
- `snapshot_data` JSONB tervalidasi
- `snapshot_hash`
- `created_at`
- `created_by`/source

**FIX-01:** `parking_transactions.tariff_snapshot_id` harus mereferensikan `tariff_snapshots.id`. Snapshot kanonis bukan sekadar JSON salinan yang tersebar di tabel transaksi.

Ketentuan:
- Snapshot tidak boleh diubah setelah dipakai transaksi.
- Perubahan tarif baru menghasilkan konfigurasi/snapshot baru.
- Histori snapshot harus dipertahankan.
- **AUD-10:** `parking_transactions.tariff_snapshot_id` wajib NOT NULL sebelum transaksi masuk status operasional `ACTIVE`. Transaksi dan snapshot tarif dibuat dalam satu transaction boundary; kegagalan snapshot membatalkan transaksi. `membership_snapshot_id` dan `exemption_snapshot_id` hanya wajib bila membership/exemption berlaku; nullable untuk transaksi biasa. Snapshot immutable dan FK `ON DELETE RESTRICT`. Satu transaksi memiliki satu snapshot tarif kanonis; snapshot lain mengikuti cardinality yang disepakati. Kalkulasi ulang tidak menimpa snapshot awal.

### 6.4 `tariff_change_history`

Jika diperlukan terpisah dari audit umum:
- `id`
- `tariff_plan_id` FK
- `old_value` JSONB
- `new_value` JSONB
- `changed_by` FK users
- `changed_at`
- `reason`

Sumber histori final harus tunggal dan tidak boleh menduplikasi otoritas audit tanpa alasan.

---

## 7. Domain Membership dan Identifikasi Anggota

### 7.1 `members`

Data anggota:
- `id`
- `member_number` unik
- `full_name`
- `contact_reference`
- `member_status`
- `created_at`
- `updated_at`

Data pribadi yang tidak dibutuhkan tidak dikumpulkan.

### 7.2 `member_vehicles`

Relasi anggota dan kendaraan:
- `id`
- `member_id` FK
- `vehicle_id` FK
- `assigned_at`
- `unassigned_at`
- `status`

Satu anggota dapat memiliki beberapa kendaraan. Aturan satu sesi parkir membership aktif lintas kendaraan anggota harus ditegakkan secara transaksional oleh Backend dan constraint yang sesuai.

### 7.3 `membership_plans`

Jenis membership:
- `id`
- `plan_code` unik
- `plan_name`
- `billing_type` — `monthly` atau `yearly`; tidak ada jenis paket berbasis saldo/deposit. Kebijakan/benefit khusus, bila diperlukan, menjadi konfigurasi benefit paket dan bukan akun saldo.
- `duration`
- `price`
- `benefit_config` JSONB tervalidasi
- `is_active`

### 7.4 `member_subscriptions`

Pendaftaran/masa aktif:
- `id`
- `member_id` FK
- `membership_plan_id` FK
- `started_at`
- `expires_at`
- `subscription_status`
- `registered_by` FK users
- `renewed_from_id` nullable FK
- `created_at`

Registrasi dan perpanjangan dilakukan Admin; auto-renew tidak menjadi baseline.

### 7.5 `member_identifiers`

Identitas QR/RFID:
- `id`
- `member_id` FK nullable
- `vehicle_id` FK nullable
- `identifier_type`
- `identifier_value_hash` atau token reference
- `valid_from`
- `valid_until`
- `revoked_at`
- `status`

**TBD:** QR/RFID ditautkan ke level member atau kendaraan, termasuk kebijakan QR dinamis, reissue, dan rotasi.

### 7.6 `membership_snapshots`

Snapshot konteks membership saat transaksi:
- `id`
- `member_id` FK
- `subscription_id` FK nullable
- `snapshot_data` JSONB tervalidasi
- `snapshot_at`
- `snapshot_hash`

**FIX-03:** expiry membership diperiksa saat kendaraan keluar. Snapshot saat masuk mencatat status, masa berlaku, dan policy pada saat masuk, tetapi tidak memberikan hak yang tidak bersyarat sampai kendaraan keluar.

**Aturan operasional CHANGE-001:**
- Subscription yang dapat memberikan hak membership hanya paket bulanan atau tahunan yang aktif dan belum kedaluwarsa.
- Satu member dapat menghubungkan beberapa kendaraan, tetapi hanya satu transaksi parkir membership aktif lintas seluruh kendaraan member tersebut.
- Backend wajib melakukan validasi dan reservasi sesi aktif secara atomik; validasi di UI saja tidak cukup.
- Jika subscription kedaluwarsa sebelum Gate Out, Backend menghitung tarif publik sesuai snapshot tarif dan aturan tarif yang berlaku untuk transaksi tersebut; tidak ada debit saldo member.
- Pembayaran pendaftaran/perpanjangan dicatat melalui domain `payments` perusahaan. Tidak ada dana tersimpan atau saldo terutang kepada member.

**Catatan migrasi:** penghapusan entitas dari target schema R2 bukan instruksi untuk langsung menjalankan `DROP TABLE` pada database operasional. Jika implementasi/database lama ternyata sudah memiliki akun atau ledger member, hentikan penulisan fitur tersebut, ekspor dan rekonsiliasi histori, tentukan kebutuhan retensi/legal, lalu lakukan migrasi destruktif hanya setelah backup terverifikasi dan persetujuan perubahan database tersendiri. Data historis tidak boleh dihapus hanya karena fitur dikeluarkan dari scope.

---

## 8. Domain Hak Khusus Kendaraan dan Pembebasan Biaya

### 8.1 `vehicle_privileges`

Privilege terdaftar:
- `id`
- `privilege_code` unik
- `privilege_name`
- `description`
- `is_active`
- `effective_from`
- `effective_until`

### 8.2 `vehicle_privilege_assignments`

Relasi privilege dengan kendaraan/owner sesuai model yang disetujui:
- `id`
- `vehicle_id` FK nullable
- `owner_reference`
- `vehicle_privilege_id` FK
- `valid_from`
- `valid_until`
- `status`
- `created_by` FK users

### 8.3 `fee_exemptions`

Catatan pembebasan biaya:
- `id`
- `parking_transaction_id` FK
- `exemption_type`
- `privilege_assignment_id` FK nullable
- `normal_tariff_amount`
- `waived_amount`
- `actual_amount_due`
- `reason`
- `requested_by` FK users
- `requested_at`
- `approved_by` FK users nullable
- `approved_at` nullable
- `exemption_status`

### 8.4 `exemption_snapshots`

Snapshot exemption/privilege pada transaksi:
- `id`
- `parking_transaction_id` FK unik sesuai kebijakan satu keputusan final
- `snapshot_data` JSONB tervalidasi
- `snapshot_hash`
- `created_at`

**FIX-02:** nilai exemption adalah informasi nilai yang dibebaskan; bukan pendapatan. Nilai transaksi ringkasan dan riwayat kalkulasi dipisahkan. Jika terdapat koreksi, catat event keuangan terpisah dan tertaut.

Ketentuan:
- Cashier dapat meminta exemption dengan alasan.
- Supervisor menyetujui; Admin memiliki kewenangan sesuai policy.
- Emergency privilege mengikuti role/limit konfigurasi dan post-event review.
- Perubahan plat menyimpan plat lama dan baru.
- Jika membership dan exemption sama-sama berlaku, prioritas dipilih menurut konfigurasi Admin; tidak ada double discount.
- Snapshot disimpan agar histori keputusan dapat direkonstruksi.

---

## 9. Domain Pembayaran, Pengembalian Dana, Shift, dan Keuangan

### 9.1 `payments`

Transaksi pembayaran:
- `id`
- `payment_number` unik
- `parking_transaction_id` FK
- `payment_method`
- `payment_provider` nullable
- `amount`
- `payment_status`
- `provider_reference` nullable
- `initiated_at`
- `verified_at` nullable
- `verified_by`/source
- `failure_reason` nullable
- `idempotency_key` unik sesuai scope

Status pembayaran harus membedakan setidaknya kondisi dibuat, pending, verified/settled, failed, cancelled, dan unknown sesuai kontrak API.

### 9.2 `payment_allocations`

Alokasi pembayaran ke kewajiban/komponen:
- `id`
- `payment_id` FK
- `allocation_type`
- `reference_type`
- `reference_id`
- `amount`

**FIX-04:** struktur payment allocation dipertahankan. Mixed tender belum aktif sampai kebijakan dan pengujian disetujui. Constraint harus mencegah alokasi melebihi nilai pembayaran atau kewajiban terkait.

### 9.3 `payment_events`

Riwayat event pembayaran:
- `id`
- `payment_id` FK
- `event_type`
- `event_status`
- `event_payload` JSONB tervalidasi
- `provider_reference`
- `provider_code` nullable
- `provider_event_id` nullable — ID unik event provider bila tersedia
- `occurred_at`
- `received_at`
- `correlation_id`

**AUD-03:** unique constraint `(provider_code, provider_event_id)` untuk event provider yang memiliki ID. Jika provider tidak memberi ID event, adapter wajib menetapkan fingerprint deduplikasi deterministik sesuai kontrak provider. Scope keunikan harus dikonfirmasi terhadap provider terpilih. Event replay tidak boleh menjalankan efek bisnis dua kali. Event append-only.

### 9.4 `refunds`

Permintaan/pelaksanaan refund:
- `id`
- `refund_number` unik
- `payment_id` FK
- `parking_transaction_id` FK
- `requested_amount`
- `approved_amount`
- `original_payment_method`
- `actual_refund_method`
- `reason`
- `requested_by` FK users
- `requested_at`
- `refund_status`
- `settlement_reference`
- `settled_at` nullable
- `verified_by` FK users nullable
- `verified_at` nullable

### 9.5 `refund_approvals`

Approval refund terpisah:
- `id`
- `refund_id` FK
- `requested_by` FK users
- `approved_by` FK users nullable
- `approval_status`
- `reason`
- `requested_at`
- `reviewed_at`
- `review_note`

**FIX-05:** tabel refund dan approval dipisahkan secara struktural, dengan desain sederhana. Refund tidak boleh ditandai selesai sebelum settlement aktual diverifikasi. Kebijakan apakah metode refund harus sama dengan metode asli atau dapat berbeda ditentukan Admin.

### 9.6 `cashier_shifts`

Shift kasir:
- `id`
- `shift_number` unik
- `cashier_user_id` FK
- `workstation_id` FK
- `opened_at`
- `opening_float`
- `closed_at` nullable
- `expected_cash`
- `actual_cash`
- `cash_difference`
- `shift_status`
- `reviewed_by` FK users nullable
- `reviewed_at` nullable

### 9.7 `cashier_shift_transactions`

Relasi transaksi dengan shift:
- `id`
- `cashier_shift_id` FK
- `parking_transaction_id` FK
- `linked_at`

Constraint mencegah relasi ganda yang tidak sah.

### 9.8 `cash_movements`

Catatan kas masuk/keluar:
- `id`
- `cashier_shift_id` FK nullable
- `movement_type`
- `cash_source`
- `amount`
- `reason`
- `reference_type`
- `reference_id`
- `created_by` FK users
- `created_at`
- `approved_by` FK users nullable

Kas Shift mengubah saldo kas shift. Kas Operasional Perusahaan dicatat terpisah dan tidak dicampur dengan saldo kasir.

### 9.9 `financial_reconciliations`

Rekonsiliasi keuangan:
- `id`
- `reconciliation_type`
- `period_start`
- `period_end`
- `status`
- `prepared_by` FK users
- `reviewed_by` FK users nullable
- `approved_by` FK users nullable
- `prepared_at`
- `reviewed_at`
- `approved_at`
- `summary` JSONB tervalidasi

Status workflow mencakup `PENDING`, `UNDER_REVIEW`, `WAITING_APPROVAL`, `APPROVED`, `REJECTED`, dan `RESOLVED` sesuai jenis proses.

### 9.10 Aturan keuangan

- Pembayaran non-tunai harus diverifikasi sebelum gate dibuka.
- Status UNKNOWN tidak dianggap sukses.
- Pembayaran tunai merekam uang diterima dan kembalian.
- Refund adalah event keuangan baru yang tertaut pada pembayaran/transaksi asli.
- Koreksi salah tagih dicatat sebagai event terpisah, bukan mengubah transaksi lama seolah tidak pernah terjadi.
- Shift tidak dapat ditutup jika ada transaksi/pembayaran yang belum aman atau belum direkonsiliasi.

**FIX-06:** penutupan shift harus diblokir ketika terdapat transaksi atau pembayaran yang tidak aman/belum selesai.

---

## 10. Domain Command Gate, Event Perangkat Keras, dan Pembukaan Manual

### 10.1 `gate_commands`

Perintah gate:
- `id`
- `command_id` unik
- `gate_id` FK
- `device_id` FK nullable
- `parking_transaction_id` FK nullable
- `command_type`
- `command_status`
- `requested_by`/source
- `authorized_by` FK users nullable
- `created_at`
- `authorized_at`
- `sent_at`
- `received_at`
- `accepted_at`
- `executed_at`
- `expires_at`
- `correlation_id`
- `failure_reason`

Command ID unik menjadi dasar idempotency dan rekonsiliasi. Status mencakup lifecycle command dan status alternatif yang dijelaskan pada TECHNICAL-SPEC.

### 10.2 `gate_command_events`

Event lifecycle command:
- `id`
- `gate_command_id` FK
- `event_type`
- `event_status`
- `source_device_id` FK nullable
- `message_id` — wajib untuk event perangkat yang dapat diproses ulang
- `event_payload` JSONB tervalidasi
- `occurred_at`
- `received_at`

**AUD-03:** unique constraint `(source_device_id, message_id)` untuk event perangkat. Kedua kolom wajib terisi untuk event dari controller/Hardware Service. Scope keunikan dan format message ID harus dikonfirmasi terhadap firmware/protokol sebelum migration final. Event replay tidak boleh menimbulkan efek bisnis kedua kali. Event bersifat append-only.

### 10.3 `hardware_service_instances`

Registrasi Hardware Service:
- `id`
- `workstation_id` FK
- `device_id` FK nullable
- `service_instance_code` unik
- `version`
- `last_seen_at`
- `status`

### 10.4 `manual_gate_openings`

Catatan pembukaan manual:
- `id`
- `gate_id` FK
- `gate_command_id` FK nullable ke `gate_commands.id`
- `opening_type` — normal/emergency
- `requested_by` FK users
- `approved_by` FK users nullable
- `reason`
- `requested_at`
- `approved_at` nullable
- `executed_at` nullable
- `result_status`
- `post_review_by` FK users nullable
- `post_review_at` nullable
- `post_review_note`

Normal manual opening memerlukan approval Supervisor/Admin. Emergency opening mengikuti prosedur khusus dan memerlukan post-recovery review. Semua pembukaan manual diaudit.

**AUD-04:** `gate_command_id` menghubungkan permintaan manual dengan command aktual. Jika satu permintaan dapat menghasilkan beberapa command setelah rekonsiliasi, gunakan bridge table `manual_gate_opening_commands(manual_gate_opening_id, gate_command_id, linked_at)` dengan unique constraint pasangan tersebut. Approval membuktikan otorisasi, bukan keberhasilan fisik. `result_status` hanya sukses setelah controller mengonfirmasi eksekusi; keadaan tidak diketahui tetap `UNKNOWN`/menunggu rekonsiliasi. FK `ON DELETE RESTRICT`.

### 10.5 Pemetaan perangkat

- Gate In Controller terhubung langsung ke Local Server.
- Gate Out Hardware Service berjalan pada komputer kasir.
- Sensor 2 menggunakan controller independen.
- **FIX-07:** skema harus mendukung Gate In controller langsung dan Gate Out Hardware Service.
- **FIX-08:** Sensor 2 tetap direpresentasikan sebagai perangkat/controller independen; integrasi aplikasi bersifat opsional.

---

## 11. Domain Peringatan, Insiden, Notifikasi, dan Pemantauan

### 11.1 `alerts`

Alert operasional:
- `id`
- `alert_code`
- `severity` — INFO/WARNING/ERROR/CRITICAL
- `source_type`
- `source_id`
- `title`
- `description`
- `alert_status` — NEW/ACKNOWLEDGED/RESOLVED
- `deduplication_key`
- `created_at`
- `acknowledged_by` FK users nullable
- `acknowledged_at` nullable
- `resolved_by` FK users nullable
- `resolved_at` nullable
- `resolution_evidence`

### 11.2 `incidents`

Incident yang mengelola siklus gangguan:
- `id`
- `incident_number` unik
- `incident_type`
- `severity`
- `incident_status`
- `started_at`
- `acknowledged_at`
- `resolved_at`
- `root_cause`
- `impact_summary`
- `resolution_summary`
- `previous_incident_id` FK nullable
- `created_at`

### 11.3 `incident_events`

Riwayat incident:
- `id`
- `incident_id` FK
- `event_type`
- `actor_id` nullable
- `event_data` JSONB tervalidasi
- `occurred_at`

**FIX-09:** alert dan incident memiliki lifecycle berbeda. Acknowledge alert tidak otomatis menyelesaikan incident.

### 11.4 `notification_routes`

Routing penerima notifikasi:
- `id`
- `route_code`
- `severity`
- `recipient_type`
- `recipient_reference`
- `channel`
- `is_enabled`

### 11.5 `user_notification_preferences`

Preferensi notifikasi per pengguna:
- `id`
- `user_id` FK
- `channel`
- `severity`
- `is_enabled`
- `updated_at`

**FIX-10:** routing penerima notifikasi dan preferensi user dipisahkan.

### 11.6 `notification_deliveries`

Log pengiriman:
- `id`
- `incident_id` FK nullable
- `alert_id` FK nullable
- `channel`
- `recipient_reference`
- `delivery_status`
- `attempt_count`
- `last_attempt_at`
- `delivered_at`
- `failure_reason`
- `provider_reference`

**AUD-07:** setiap delivery harus terkait tepat ke satu parent: incident atau alert. Terapkan CHECK XOR sehingga tepat satu dari `incident_id` dan `alert_id` NOT NULL; kedua kolom memiliki FK `ON DELETE RESTRICT`.

### 11.7 `system_health_history`

Riwayat health state sistem:
- `id`
- `health_state` — HEALTHY/DEGRADED/RECOVERY_MODE/CRITICAL
- `observed_at`
- `source`
- `details` JSONB tervalidasi

Retensi data monitoring masih TBD dan wajib diputuskan sebelum produksi.

---

## 12. Domain Pemeliharaan, Aset, File, dan Cadangan

### 12.1 `assets`

Registry aset:
- `id`
- `asset_code` unik
- `asset_type`
- `brand`
- `model`
- `serial_number`
- `acquisition_date`
- `installation_date`
- `warranty_start`
- `warranty_end`
- `expected_lifespan`
- `vendor_reference`
- `asset_status`
- `location_reference`

### 12.2 `maintenance_schedules`

Jadwal preventive maintenance:
- `id`
- `asset_id` FK nullable
- `device_id` FK nullable
- `schedule_name`
- `interval_type`
- `interval_value`
- `next_due_at`
- `checklist_template`
- `is_active`

### 12.3 `work_orders`

Perintah kerja:
- `id`
- `work_order_number` unik
- `asset_id`/`device_id` FK nullable
- `maintenance_type`
- `priority`
- `description`
- `assigned_to` FK users nullable
- `created_by` FK users
- `created_at`
- `started_at`
- `completed_at`
- `verified_by` FK users nullable
- `verified_at` nullable
- `work_order_status`

### 12.4 `work_order_logs`

Riwayat pengerjaan:
- `id`
- `work_order_id` FK
- `performed_by` FK users
- `activity`
- `parts_replaced`
- `cost_amount`
- `performed_at`
- `evidence_reference` nullable

### 12.5 `file_objects`

Metadata file yang disimpan di Local File Storage:
- `id`
- `file_category`
- `storage_path`
- `original_filename`
- `mime_type`
- `file_size`
- `content_hash`
- `uploaded_by` FK users nullable
- `created_at`
- `retention_class`

Database tidak menyimpan isi binary foto/dokumen. Path dan akses file harus dibatasi dan divalidasi.

### 12.6 `backup_jobs`

Riwayat backup:
- `id`
- `backup_type`
- `started_at`
- `completed_at`
- `backup_status`
- `storage_location`
- `file_reference`
- `file_size`
- `checksum`
- `verification_status`
- `verified_at`
- `verified_by` nullable
- `error_details`

**FIX-13:** status `VERIFIED` hanya boleh diberikan setelah verifikasi benar-benar berhasil.

### 12.7 `backup_restore_tests`

Riwayat uji restore:
- `id`
- `backup_job_id` FK
- `test_started_at`
- `test_completed_at`
- `target_environment`
- `test_status`
- `integrity_result`
- `performed_by`
- `notes`

### 12.8 Retensi

- Backup harian 30 hari.
- Backup bulanan 12 bulan.
- Backup penting dapat permanen.
- Retensi log, monitoring, foto, file bukti, dan histori maintenance harus ditetapkan terpisah.
- **FIX-14:** monitoring retention policy wajib ditentukan sebelum produksi.
- **FIX-15:** data historis dipertahankan; hindari hard delete pada data transaksi/audit/keuangan.

---

## 13. Domain Konfigurasi dan Nomor Urut

### 13.1 `system_settings`

Konfigurasi global:
- `id`
- `setting_key` unik
- `setting_value` JSONB tervalidasi
- `setting_group`
- `updated_by` FK users
- `updated_at`
- `version`

Hanya untuk konfigurasi global yang memang tidak memiliki tabel domain tersendiri.

### 13.2 `configuration_history`

Riwayat perubahan konfigurasi:
- `id`
- `setting_key`
- `old_value` JSONB
- `new_value` JSONB
- `changed_by` FK users
- `changed_at`
- `reason`

### 13.3 Sumber kebenaran konfigurasi

**FIX-11:** setiap kelompok konfigurasi memiliki satu sumber kebenaran. Jangan menyimpan salinan aktif yang dapat berbeda di beberapa tabel/aplikasi. Cache boleh digunakan, tetapi harus memiliki invalidation/version strategy dan bukan menjadi sumber otoritatif.

### 13.4 Nomor transaksi dan tiket

**FIX-12:** nomor transaksi/tiket harus dibuat melalui PostgreSQL sequence atau atomic counter yang aman terhadap konkurensi. Jangan membuat nomor dengan pola `MAX(number) + 1`.

Tabel counter khusus dapat digunakan jika diperlukan:
- `id`
- `counter_key` unik
- `current_value`
- `updated_at`

Increment harus atomik dan berada dalam transaction boundary yang tepat.

---

## 14. Relasi Utama dan ERD Konseptual

ERD berikut bersifat konseptual. Nama tabel/kolom final harus diselaraskan dengan migration dan spesifikasi asli sebelum implementasi.

```mermaid
erDiagram
    PARKING_LOCATIONS ||--o{ GATES : contains
    GATES ||--o{ DEVICES : has
    GATES ||--o{ PARKING_TRANSACTIONS : entry_or_exit
    VEHICLES ||--o{ PARKING_TRANSACTIONS : participates
    VEHICLE_CATEGORIES ||--o{ VEHICLES : classifies
    TARIFF_SNAPSHOTS ||--o{ PARKING_TRANSACTIONS : freezes
    PARKING_TRANSACTIONS ||--o{ TRANSACTION_CALCULATIONS : recalculated
    PARKING_TRANSACTIONS ||--o{ PAYMENTS : paid_by
    PAYMENTS ||--o{ PAYMENT_EVENTS : records
    PAYMENTS ||--o{ REFUNDS : may_refund
    REFUNDS ||--o{ REFUND_APPROVALS : requires
    MEMBERS ||--o{ MEMBER_VEHICLES : owns
    VEHICLES ||--o{ MEMBER_VEHICLES : assigned
    MEMBERS ||--o{ MEMBER_SUBSCRIPTIONS : subscribes
    PARKING_TRANSACTIONS ||--o{ GATE_COMMANDS : triggers
    GATE_COMMANDS ||--o{ GATE_COMMAND_EVENTS : emits
    USERS ||--o{ USER_SESSIONS : opens
    USERS ||--o{ AUDIT_LOGS : performs
    PARKING_TRANSACTIONS ||--o{ TRANSACTION_PHOTOS : has
    FILE_OBJECTS ||--o{ TRANSACTION_PHOTOS : stores
    GATE_COMMANDS ||--o{ MANUAL_GATE_OPENINGS : executes
    INCIDENTS ||--o{ INCIDENT_EVENTS : tracks
    DEVICES ||--o{ DEVICE_STATUS_HISTORY : reports
```

Catatan:
- ERD tidak menampilkan seluruh tabel junction, approval, notification, maintenance, backup, dan configuration.
- Hubungan polymorphic seperti `reference_type/reference_id` memerlukan validasi Backend karena tidak dapat selalu ditegakkan dengan FK biasa.
- Relasi transaksi dengan snapshot, pembayaran, command, dan audit harus memiliki constraint sesuai lifecycle.

---

## 15. Constraint, Index, dan Aturan Integritas

### 15.1 Unique constraints

Minimal unique constraint diperlukan untuk:
- `parking_locations.location_code`
- `gates(location_id, gate_code)`
- `devices.device_code`
- `users.username`
- `roles.role_code`
- `permissions.permission_code`
- `parking_transactions.transaction_number`
- `parking_tickets.ticket_number`
- `parking_tickets.barcode_value`
- `tariff_plans.tariff_code`
- `members.member_number`
- `payments.payment_number`
- `refunds.refund_number`
- `cashier_shifts.shift_number`
- `gate_commands.command_id`
- `audit_logs.event_id`
- `payment_events(provider_code, provider_event_id)` untuk event provider yang memiliki ID
- `gate_command_events(source_device_id, message_id)` untuk event perangkat
- `incidents.incident_number`
- `work_orders.work_order_number`
- `assets.asset_code`
- `system_settings.setting_key`
- idempotency key dalam scope endpoint/operasi yang tepat.

### 15.2 Check constraints

Contoh validasi database:
- nominal uang tidak negatif kecuali jenis ledger tertentu secara eksplisit mengizinkan nilai bertanda;
- `exit_at >= entry_at` jika `exit_at` terisi;
- `expires_at > started_at` untuk subscription;
- status hanya nilai yang diizinkan;
- jumlah refund tidak melebihi batas refundable setelah memperhitungkan refund sebelumnya;
- nilai allocation tidak melampaui nilai payment/obligation sesuai model;
- timestamp approval tidak mendahului request;
- satu transaksi tidak boleh memiliki lebih dari satu keputusan final yang saling bertentangan.

**AUD-11:** daftar status final transaksi/recovery, tiket/print, payment, refund/settlement, gate command, manual opening, shift, approval, incident, alert, backup, dan reconciliation ditetapkan sebagai state machine di API-SPEC. Database membatasi nilai status melalui CHECK/ENUM/lookup table. Transisi ditegakkan Backend dengan validasi status asal/tujuan, actor/permission, prasyarat, transaction boundary, dan audit trail. Client tidak boleh mengirim status final untuk memaksa transisi. Status/transisi yang belum disetujui tetap TBD.

### 15.3 Foreign key

- Gunakan FK untuk relasi entitas yang jelas.
- `ON DELETE RESTRICT` menjadi pilihan aman untuk histori transaksi, pembayaran, refund, audit, dan perangkat yang sudah direferensikan.
- `CASCADE` hanya untuk data turunan non-historis yang memang aman dihapus bersama parent dan telah ditinjau.
- Hindari orphan record.
- Penghapusan user/perangkat yang memiliki histori dilakukan dengan disable/anonymize sesuai kebijakan, bukan hard delete.

### 15.4 Index

Index disiapkan untuk:
- seluruh FK yang sering dipakai join;
- nomor tiket/barcode;
- nomor transaksi;
- plat kendaraan yang dinormalisasi;
- status dan waktu transaksi;
- pembayaran berdasarkan transaksi/status/provider reference;
- command berdasarkan Command ID, gate, status, waktu;
- shift berdasarkan kasir/status/waktu;
- alert/incident berdasarkan status/severity/waktu;
- audit berdasarkan actor/resource/timestamp;
- payment event berdasarkan provider dan waktu penerimaan;
- gate command event berdasarkan sumber perangkat, message ID, dan waktu penerimaan;
- backup berdasarkan status/waktu.

Index tambahan ditentukan dari `EXPLAIN ANALYZE` dan query workload aktual. Hindari index berlebihan pada kolom yang jarang difilter atau sering diubah.

### 15.5 Soft delete dan retensi

- Transaksi, tiket, pembayaran, refund, ledger, gate command, audit, incident, dan histori konfigurasi tidak dihapus melalui alur normal.
- Master data yang sudah dipakai dapat dinonaktifkan.
- Kebijakan anonymization untuk data pribadi, jika diperlukan, harus menjaga integritas keuangan dan audit serta ditetapkan secara eksplisit.

---

## 16. Batas Transaksi, Concurrency, dan Idempotency

### 16.1 Transaksi database

Operasi berikut membutuhkan transaction boundary yang jelas:
- pembuatan transaksi parkir dan tiket;
- penguncian/penggunaan tiket;
- penyimpanan snapshot tarif;
- pembuatan payment dan payment allocation;
- perubahan status payment setelah verifikasi;
- refund dan approval;
- penutupan shift dan rekonsiliasi;
- reservasi/otorisasi gate command;
- perubahan data member, kendaraan anggota, paket membership, subscription, dan identifier.

### 16.2 Idempotency

- Gunakan idempotency key untuk request yang dapat diulang.
- Simpan hasil operasi atau referensi operasi sebelumnya.
- Retry dengan key sama tidak boleh membuat record bisnis baru.
- Unique constraint wajib mendukung perlindungan dari duplikasi.
- Event perangkat harus memiliki message ID dan deduplication handling.

### 16.3 Concurrency

- Gunakan row-level lock/optimistic concurrency sesuai jenis operasi.
- Validasi satu sesi membership aktif lintas kendaraan harus atomik.
- Penggunaan tiket untuk keluar harus mencegah dua kasir menyelesaikan tiket yang sama.
- Pembayaran dan refund harus aman dari double submit.
- Penutupan shift harus mengunci/memvalidasi transaksi yang terkait.
- Gate command harus unik dan tidak dikirim ulang sebelum status command sebelumnya direkonsiliasi.

### 16.4 Unknown state

Jika operasi eksternal tidak dapat dipastikan:
- simpan status UNKNOWN/PENDING_RECONCILIATION;
- jangan menganggap berhasil;
- jangan membuat operasi pengganti sebelum rekonsiliasi;
- simpan event, waktu, correlation ID, dan referensi eksternal;
- sediakan alur review oleh role berwenang.

---

## 17. Cadangan, Pemulihan, dan Operasi Database

### 17.1 Strategi

- Logical backup menggunakan `pg_dump` dan restore menggunakan `pg_restore`.
- Physical backup dan WAL/PITR direncanakan sebagai lapisan tambahan.
- Backup disimpan lokal dan salinan eksternal.
- Cloud backup dapat ditambahkan kemudian.
- RPO maksimal 15 menit dan RTO maksimal 24 jam menjadi sasaran pemulihan.

### 17.2 Verifikasi

Backup dianggap valid hanya setelah:
- file tersedia dan ukuran wajar;
- checksum/integrity check berhasil;
- metadata backup tercatat;
- uji restore berkala berhasil pada lingkungan terpisah.

### 17.3 Migration

- Migration memiliki urutan dan versi yang jelas.
- Migration diuji pada staging/copy database.
- Backup dilakukan sebelum migration produksi.
- Perubahan destructive memerlukan review khusus dan strategi pemulihan.
- Rollback tidak boleh menghapus transaksi yang sudah terjadi.

---

## 18. Daftar FIX Final Consistency Audit

Daftar berikut wajib dipertahankan sebagai bagian baseline:

| ID | Perbaikan final |
|---|---|
| FIX-01 | Snapshot tarif kanonis berada pada tabel tersendiri; `parking_transactions.tariff_snapshot_id` mereferensikannya. |
| FIX-02 | Total transaksi merupakan ringkasan terkini; riwayat kalkulasi immutable; exemption snapshot hanya informasional. |
| FIX-03 | Expiry membership diperiksa saat keluar; snapshot masuk merekam konteks/policy, bukan entitlement tanpa syarat. |
| FIX-04 | Struktur payment allocation dipertahankan; mixed tender belum aktif sebelum disetujui. |
| FIX-05 | Refund dan approval dipisahkan; desain tetap sederhana. |
| FIX-06 | Shift tidak dapat ditutup jika masih ada transaksi/pembayaran yang tidak aman atau belum selesai. |
| FIX-07 | Skema mendukung Gate In Controller langsung dan Gate Out Hardware Service. |
| FIX-08 | Sensor 2 independen; integrasi ke aplikasi bersifat opsional. |
| FIX-09 | Alert dan incident memiliki lifecycle terpisah. |
| FIX-10 | Routing penerima notifikasi dan preferensi user dipisahkan. |
| FIX-11 | Satu sumber kebenaran untuk setiap kelompok konfigurasi. |
| FIX-12 | Nomor transaksi/tiket menggunakan PostgreSQL sequence atau atomic counter. |
| FIX-13 | Backup hanya berstatus VERIFIED setelah verifikasi berhasil. |
| FIX-14 | Monitoring retention policy wajib ditetapkan sebelum produksi. |
| FIX-15 | Histori data dipertahankan; hindari penghapusan historis. |

---

## 19. Keputusan Terbuka / TBD

Daftar berikut tetap terbuka dan harus diputuskan pada tahap desain rinci atau implementasi:

1. UUID atau BIGINT sebagai primary key final.
2. Standar timezone dan format nomor transaksi/tiket.
3. Nama tabel/kolom final dan kesesuaian dengan dokumen asli.
4. Pemisahan tabel `parking_tickets` atau penyimpanan atribut tiket di transaksi.
5. Formula tarif final, pembulatan, grace period, daily/lifetime cap, dan test vectors.
6. Struktur final kategori kendaraan dan perubahan kategori.
7. Level keterikatan QR/RFID: member atau kendaraan.
8. Kebijakan benefit khusus paket membership, jika ada, tanpa saldo/deposit member.
9. Kebijakan mixed tender dan struktur allocation final.
10. Daftar status final payment/refund dan provider callback.
11. Approval matrix final dan constraint persetujuan.
12. Model identitas Gate In Controller, Gate Out Hardware Service, dan Sensor 2.
13. Model event/telemetry perangkat dan retensi.
14. Model kamera, file metadata, retensi foto, dan kebijakan kegagalan kamera.
15. Retensi audit, log, monitoring, incident, foto, dan maintenance.
16. Tool physical backup, WAL/PITR, dan jadwal pengujian restore.
17. Model concurrency token dan isolation level per operasi.
18. Penggunaan PostgreSQL ENUM atau VARCHAR + CHECK.
19. Kebijakan anonymization data personal tanpa merusak audit.
20. Register DB-01 sampai DB-89 dari catatan desain asli belum tersedia dalam bahan rekonstruksi yang dapat diverifikasi. Nomor dan isi item tidak boleh direka ulang. Daftar TBD rekonstruksi ini hanya parsial dan bukan pengganti register asli. Dokumen/register asli perlu dicocokkan satu per satu sebelum rekonstruksi dinyatakan identik.

---

## 20. Tata Kelola Baseline

1. `DATABASE-SCHEMA.md v1.0` sebelumnya telah disetujui dan dikunci sebagai baseline database resmi setelah Final Consistency Audit.
2. Dokumen ini adalah rekonstruksi naskah, bukan salinan verbatim.
3. FIX-01 sampai FIX-15 wajib dipertahankan.
4. Daftar TBD tidak boleh dianggap selesai tanpa keputusan eksplisit.
5. Perubahan schema harus disertai alasan, migration plan, dampak ke PRD/TECHNICAL-SPEC/API-SPEC, dan strategi backup/restore.
6. Data historis transaksi, pembayaran, refund, audit, dan command tidak boleh dihapus untuk menyederhanakan implementasi.
7. Jika ditemukan konflik antara rekonstruksi ini dan file asli, file asli serta keputusan eksplisit pengguna menjadi acuan; konflik harus dicatat dan diperbaiki sebelum implementasi.
8. API-SPEC harus merujuk struktur database yang disepakati dan tidak boleh memperkenalkan aturan bisnis yang bertentangan.


---

## 21. Tindak Lanjut Audit Konsistensi Final — AUD-01 sampai AUD-12

Perbaikan berikut dimasukkan ke naskah rekonstruksi setelah persetujuan pengguna. Ini bukan klaim bahwa file baseline asli telah diedit.

| ID | Temuan | Perbaikan | Status |
|---|---|---|---|
| AUD-01 | `audit_logs` direferensikan tetapi definisi/enforcement belum lengkap | Struktur konseptual, actor consistency, FK, index, redaction, append-only DB privileges/trigger, atomic audit write, dan akses baca dirinci pada P0-01 | Struktur diperinci; approval dan physical baseline check tertunda |
| AUD-02 | Metadata file foto dan file object ganda | `file_objects` metadata storage kanonis; `transaction_photos.file_object_id` FK | Ditangani |
| AUD-03 | Deduplikasi event pembayaran/perangkat belum tegas | Unique provider event ID dan device message ID; fallback mengikuti kontrak provider/perangkat | Ditangani dengan detail integrasi TBD |
| AUD-04 | Manual opening tidak terhubung ke gate command | FK/bridge table; approval dibedakan dari bukti eksekusi controller | Ditangani |
| AUD-05 | Progresif 24 jam reset/continue tidak termodelkan | `progression_24h_policy` RESET/CONTINUE dalam snapshot tarif | Ditangani; formula waktu TBD |
| AUD-06 | Nominal transaksi dan pembayaran berpotensi dua sumber kebenaran | Payment/catatan keuangan sumber kebenaran; kolom transaksi projection/cache | Ditangani |
| AUD-07 | Parent notification delivery ambigu | FK incident/alert dengan CHECK XOR tepat satu parent | Ditangani |
| AUD-08 | Approval generik dan refund approval tumpang tindih | Refund memakai `refund_approvals`; generik untuk tindakan lain; manual opening memakai entitas khusus | Ditangani |
| AUD-09 | Model saldo akun dan ledger membership | Tidak berlaku setelah approved scope change: fitur saldo/deposit member dihapus; AUD-09 ditutup sebagai superseded, bukan diimplementasikan | SUPERSEDED — CHANGE-001 |
| AUD-10 | Lifecycle/FK snapshot belum eksplisit | Tarif wajib sebelum ACTIVE; snapshot lain kondisional; immutable/FK RESTRICT | Ditangani |
| AUD-11 | Lifecycle status belum final | DB membatasi nilai status; API-SPEC menetapkan state machine, transisi, permission, prasyarat, audit | Prinsip ditangani; detail final di API-SPEC |
| AUD-12 | Register TBD DB-01..DB-89 tidak tersedia | Tidak direka; register asli harus dicocokkan; daftar rekonstruksi parsial | Kontrol rekonstruksi ditangani; pencocokan asli tertunda |

### 21.1 Status yang wajib dirinci dalam API-SPEC

API-SPEC harus menetapkan state machine untuk transaksi/recovery, tiket/print, payment/provider callback, refund/approval/settlement, gate command/manual opening, cashier shift, approval generik, alert/incident/notification, backup/restore, dan financial reconciliation.

Setiap transisi mencantumkan status asal/tujuan, pemicu, actor/permission, prasyarat, efek database, idempotency behavior, dan audit event.

### 21.2 Batas penyelesaian audit

Hal yang tetap menunggu data/keputusan:
1. Pencocokan register DB-01..DB-89 dengan catatan asli.
2. Provider event ID/fallback deduplication berdasarkan provider terpilih.
3. Formula, batas waktu, dan rounding tarif progresif 24 jam.
4. Daftar status/transisi final pada API-SPEC dan constraint implementasi setelah state machine disetujui.
5. Tipe data, nama kolom final, dan migration setelah dibandingkan dengan file baseline asli.

---

## 22. Riwayat Revisi Rekonstruksi

| Versi naskah | Perubahan | Status |
|---|---|---|
| Rekonstruksi awal v1.0 | Disusun dari keputusan/ringkasan yang tersedia; mempertahankan FIX-01..FIX-15 | Untuk pemeriksaan |
| Rekonstruksi revisi audit v1.0-R1 | Memasukkan tindak lanjut AUD-01..AUD-12; memperjelas sumber kebenaran, deduplikasi event, relasi, snapshot, lifecycle, dan batas register TBD asli | Menunggu review/persetujuan pengguna |
| Rekonstruksi R4 | Mengintegrasikan CHANGE-001, rincian P0-01 sebagai proposal, dan P0-02 yang disetujui; mempertahankan label rekonstruksi dan blocker baseline | Draft; bukan baseline verbatim; bukan migration-ready |

**Penting:** `v1.0-R1` adalah revisi atas naskah rekonstruksi untuk ditinjau. Ini tidak mengubah otomatis status persetujuan baseline asli `DATABASE-SCHEMA.md v1.0` yang sebelumnya dikunci pengguna. Jangan gunakan naskah ini sebagai migration final sebelum review nama teknis, constraint, tipe data, dan TBD selesai.


## P0-01 — Riwayat rancangan jejak audit (R3)

Pada R3, rancangan audit pada bagian 4.9 masih berstatus usulan. Status konseptual P0-01 kemudian disetujui dalam Decision Register v0.4; approval tersebut tidak menyatakan trigger, privilege, atau migration sudah diterapkan pada database operasional.

### Cakupan event minimum
Audit wajib dibuat untuk:
- autentikasi: login berhasil/gagal, logout, revoke session, lock/unlock akun;
- user, role, permission, workstation, device credential, dan service identity;
- transaksi/tiket: issue, cancel, plate correction, Gate Out completion, recovery override;
- pembayaran, verifikasi, refund request/approval/execution/settlement, shift close/reopen;
- waiver/fee exemption, membership registration/renewal, perubahan privilege;
- perubahan tarif, konfigurasi, gate/device enable/disable;
- manual gate opening dan emergency override;
- backup/restore, deployment/update, maintenance action yang mengubah availability;
- akses/export audit dan tindakan administratif atas database/privilege.
Event telemetry rutin (heartbeat, sensor sample, health polling) tetap berada di event/monitoring domain, bukan audit log kecuali menghasilkan keputusan/perubahan penting.

### Status dan batas keputusan
- Definisi tabel konseptual: tersedia pada R3.
- Append-only privilege + trigger: rekomendasi wajib, belum migration-ready.
- Actor service identity untuk service selain Hardware Service: perlu registry service terpusat atau keputusan penggunaan `system_component_code`.
- Retensi permanen logis: mengikuti keputusan proyek; mekanisme off-host immutable backup dan kapasitas perlu dibuktikan.
- Baseline check: wajib mencocokkan file `DATABASE-SCHEMA v1.0` asli dan register DB-01..DB-89 sebelum perubahan fisik.



---

## P0-02 — Keputusan Disetujui: Pemisahan Tiket dan Transaksi (30 November 2026)

Status: **APPROVED BY USER**. Perubahan ini adalah keputusan desain yang disetujui untuk dibawa ke revisi dokumen berikutnya. Naskah ini tetap rekonstruksi kerja dan bukan pengganti baseline `DATABASE-SCHEMA v1.0` terkunci sampai baseline asli dibandingkan dan change control formal diselesaikan.

Keputusan kanonis:
1. `parking_transactions` adalah aggregate sesi parkir.
2. `parking_tickets` adalah aggregate identitas tiket/barcode.
3. Relasi tiket utama–transaksi adalah 1:1 maksimum, diwujudkan oleh `parking_tickets.parking_transaction_id NOT NULL UNIQUE`.
4. `ticket_print_jobs` menyimpan 1:N percobaan cetak per tiket.
5. `ticket_print_reconciliations` menyimpan hasil pemeriksaan fisik Operator untuk hasil cetak UNKNOWN.
6. Hasil cetak UNKNOWN menahan transaksi/tiket; tidak membuat tiket/barcode baru.
7. Retry normal hanya setelah Operator mengonfirmasi tiket tidak ditemukan secara fisik; retry menggunakan tiket/barcode yang sama dan membuat print job baru.
8. Gate open hanya setelah tiket berstatus berhasil diterbitkan berdasarkan bukti tepercaya; printer READY/SENT/ACK tidak cukup.
9. Pembatalan tiket tidak menghapus transaksi, pembayaran, print jobs, atau audit.
10. Penggantian tiket rusak yang sudah tercetak bukan retry normal dan tetap membutuhkan prosedur terotorisasi terpisah.

Pada snapshot 30 November 2026, P0-01 masih PROPOSED. Status tersebut kemudian diperbarui menjadi disetujui secara konseptual dalam Decision Register v0.4.


---

# Addendum Konsolidasi — Status Keputusan P0

Status konseptual pada bagian ini diselaraskan dengan `DECISION-REGISTER-v0.4.md` (2 Desember 2026). Status historis R3/R4 di atas dipertahankan sebagai riwayat dan tidak menyetujui detail schema fisik.

## P0-02 — Pemisahan tiket dan transaksi parkir
**APPROVED BY USER — 30 November 2026.** Pertahankan entitas `parking_transactions` dan `parking_tickets` secara terpisah; satu tiket utama maksimum per transaksi; `ticket_print_jobs` untuk percobaan cetak 1:N; retry normal memakai tiket/barcode yang sama; hasil UNKNOWN wajib ditahan dan diperiksa secara fisik oleh Operator melalui rekonsiliasi; gate open hanya setelah bukti cetak tepercaya dan tidak ada reconciliation hold. Pembatalan tidak menghapus histori transaksi, pembayaran, print, atau audit.

## P0-03 — Gate Out claim/lease
**APPROVED BY USER — 30 November 2026.** Lease 60 detik dan heartbeat 20 detik. Lease harus persisten, akuisisi atomik, maksimal satu claim aktif per transaksi, dan expiry tidak otomatis membatalkan transaksi/pembayaran. Detail tabel/kolom/constraint masih perlu diperiksa terhadap baseline database yang dikunci sebelum migrasi.

## P0-01 — Audit log
**DISETUJUI SECARA KONSEPTUAL — Decision Register v0.4.** Audit log DB-backed yang logically append-only dan penulisan audit atomik bersama mutasi sensitif disetujui secara konseptual. Tabel fisik, DDL, privilege, trigger, threat controls, retention, endpoint, dan permission tetap terbuka; approval ini bukan persetujuan migration.

## P0-04 sampai P0-10
**DISETUJUI SECARA KONSEPTUAL — Decision Register v0.4.** P0-04 sampai P0-10 menetapkan arah idempotency, event deduplication, semantik nominal, presisi Rupiah, lifecycle, manual gate command, dan file metadata. Nama tabel/kolom, DDL, constraint, indeks, locking, DTO, permission, protokol perangkat, dan migration tetap terbuka; tidak ada persetujuan skema fisik.

## CHANGE-001 — Penghapusan saldo membership
**APPROVED — 29 November 2026.** Hapus semua entitas/kolom/endpoint saldo/deposit member. Membership bulanan/tahunan dan identifikasi QR/RFID tetap ada.

## Aturan sumber kebenaran
- `DATABASE-SCHEMA v1.0` yang telah dikunci tetap menjadi baseline otoritatif.
- Dokumen ini adalah rekonstruksi kerja R4 yang dikonsolidasikan; bukan bukti bahwa seluruh nama tabel/kolom identik dengan baseline asli.
- Tidak boleh membuat migration SQL atau mengubah database produksi dari dokumen ini sebelum baseline check dan persetujuan perubahan selesai.
