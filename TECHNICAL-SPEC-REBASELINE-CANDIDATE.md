# D’FIXER PARKING — SPESIFIKASI TEKNIS KANDIDAT REBASELINE

**Status:** KANDIDAT — BELUM DISETUJUI — BELUM DIKUNCI\
**Sumber:** TECHNICAL-SPEC.md (rekonstruksi repository; belum diverifikasi sebagai salinan verbatim baseline asli)\
**Cakupan crosswalk:** RBL-TECH-001 sampai RBL-TECH-075

> Dokumen ini membawa seluruh materi dan kebutuhan dari spesifikasi teknis rekonstruksi. Status persetujuan atau penguncian di dalam naskah sumber merupakan klaim historis, bukan bukti bahwa file ini adalah baseline teknis asli. Gunakan REBASELINE-CROSSWALK.md untuk provenance dan cakupan persetujuan tiap keputusan. Persetujuan konseptual tetap dibatasi pada register keputusan; materi di bawah belum otomatis menjadi spesifikasi final.

---

# D’FIXER PARKING
# TECHNICAL-SPEC.md

**Versi:** 1.0\
**Status:** REKONSTRUKSI — BASELINE TEKNIS TELAH DISETUJUI PENGGUNA\
**Dokumen acuan:** PRD.md v1.0\
**Bahasa:** Indonesia

> **Catatan rekonstruksi:** Dokumen ini disusun kembali berdasarkan keputusan teknis dan ringkasan pembahasan D’FIXER PARKING yang tersedia. Dokumen ini bukan salinan verbatim dari file asli yang pernah disetujui. Status persetujuan baseline teknis mengacu pada keputusan pengguna sebelumnya; naskah rekonstruksi ini perlu diperiksa agar tidak ada detail yang keliru atau hilang. Keputusan yang sudah dikunci tidak boleh diubah tanpa persetujuan eksplisit. Hal yang belum diputuskan tetap ditandai TBD.

---

## 1. Tujuan dan Prinsip Desain

### 1.1 Tujuan

Dokumen ini menetapkan rancangan teknis D’FIXER PARKING sebagai pedoman implementasi, integrasi perangkat keras, pengelolaan data, keamanan, operasi, dan pemeliharaan.

### 1.2 Prinsip utama

1. **Local-first:** operasi inti berjalan di jaringan lokal tanpa ketergantungan internet.
2. **Single source of truth:** Local Server dan PostgreSQL menjadi sumber kebenaran transaksi.
3. **Backend sebagai otoritas bisnis:** aplikasi klien dan perangkat tidak boleh menetapkan sendiri status pembayaran, tarif final, hak akses, atau otorisasi pembukaan gate.
4. **Fail-safe:** kondisi tidak pasti tidak boleh menghasilkan pembukaan gate otomatis.
5. **Idempotent:** pengulangan request, event, pembayaran, atau perintah perangkat tidak boleh membuat transaksi ganda.
6. **Auditable:** tindakan sensitif dan perubahan keadaan penting harus memiliki jejak audit.
7. **Device isolation:** gangguan satu perangkat/gate diisolasi sejauh mungkin dan tidak otomatis menghentikan gate lain jika layanan pusat tetap sehat.
8. **Safety independent:** keselamatan mekanis gate tidak boleh hanya bergantung pada aplikasi, server, atau koneksi jaringan.
9. **No silent data loss:** data historis dan transaksi yang belum selesai tidak boleh dihapus otomatis untuk menutupi masalah.
10. **Incremental compatibility:** dukungan model perangkat harus dibuktikan melalui pengujian nyata, bukan diasumsikan hanya karena protokolnya sama.

---

## 2. Arsitektur Sistem

### 2.1 Pola arsitektur

Sistem menggunakan **Modular Monolith** pada Backend ASP.NET Core. Modul bisnis dipisahkan secara logis di dalam satu aplikasi backend pada tahap awal. Pemisahan menjadi microservices bukan bagian dari rancangan awal dan hanya dapat dipertimbangkan melalui evaluasi arsitektur serta persetujuan perubahan.

### 2.2 Komponen utama

- **Local Server:** menjalankan Backend API, PostgreSQL, MQTT Broker, layanan pendukung, penyimpanan file, backup, logging, monitoring, dan konfigurasi pusat.
- **PostgreSQL:** database utama dan sumber kebenaran data.
- **Backend API:** menjalankan aturan bisnis, otorisasi, validasi, kalkulasi, transaksi database, dan otorisasi perintah gate.
- **Dashboard Application:** antarmuka Admin, Supervisor, pemantauan, laporan, konfigurasi, dan pengelolaan sistem.
- **Cashier Application:** antarmuka transaksi Gate Out, pembayaran, dan proses operasional kasir.
- **Gate In Controller:** controller perangkat Gate In yang berkomunikasi langsung dengan Local Server melalui jaringan kabel.
- **Sensor 2 Controller:** pengendali sensor keselamatan/penutupan yang berdiri sendiri dan terpisah dari aplikasi utama.
- **Gate Out Hardware Service:** service lokal pada setiap komputer kasir yang menjembatani Backend dengan controller/perangkat Gate Out.
- **MQTT Broker:** Eclipse Mosquitto untuk komunikasi event/perintah perangkat yang memang menggunakan MQTT.
- **Camera Service:** mengelola integrasi kamera IP dan metadata hasil tangkapan.
- **Local File Storage:** menyimpan foto, bukti, dan file operasional; database hanya menyimpan metadata serta referensi/path.

### 2.3 Diagram konseptual

```text
                         INTERNET (opsional)
                                |
                         [Remote Access]
                                |
+----------------------------------------------------------------+
|                         LOCAL NETWORK                          |
|                                                                |
|  +-------------------------- LOCAL SERVER ------------------+  |
|  |                                                          |  |
|  |  Dashboard/API Backend (ASP.NET Core Modular Monolith)    |  |
|  |       |             |              |                     |  |
|  |  PostgreSQL    MQTT Broker     Camera Service             |  |
|  |       |             |                                    |  |
|  |  Backup / Logs / Monitoring / Local File Storage         |  |
|  +-------|-------------|------------------------------------+  |
|          |             |                                       |
|          |             +------ Gate In Controller             |
|          |                              |                      |
|          |                         Gate In Barrier             |
|          |                                                     |
|          +---------------- Cashier PC(s) ------------------+   |
|                                    |                       |   |
|                              Cashier App                   |   |
|                              Hardware Service              |   |
|                                    |                       |   |
|                              Gate Out Controller           |   |
|                                    |                       |   |
|                              Gate Out Barrier              |   |
|                                                                |
|  Sensor 2 Controller: independent safety controller           |
+----------------------------------------------------------------+
```

Diagram bersifat konseptual. Topologi kabel, VLAN, alamat IP, port, dan model perangkat ditentukan pada tahap deployment dan pengujian perangkat nyata.

### 2.4 Batas kebergantungan dan mode kegagalan

- Gangguan internet saja tidak menghentikan operasi inti selama Local Server, PostgreSQL, Backend, LAN lokal, dan perangkat terkait tetap sehat.
- Jika Local Server, Backend API, PostgreSQL, atau LAN pusat gagal sehingga layanan inti tidak tersedia, seluruh gate menghentikan transaksi baru.
- Jika satu komputer kasir, Hardware Service, controller, printer, kamera, atau perangkat gate mengalami gangguan, gate/perangkat terkait dapat diisolasi selama layanan pusat dan gate lain tetap sehat.
- Controller menyelesaikan siklus aman dari perintah yang sudah diterima sesuai kemampuan firmware dan interlock lokal.
- Perintah baru ditolak ketika komponen yang diperlukan tidak sehat.
- Tidak ada mode transaksi offline mandiri pada komputer kasir dan tidak ada antrean transaksi offline lokal.

---

## 3. Struktur Aplikasi dan Deployment

### 3.1 Tiga aplikasi utama

1. **Server Application**
   - Backend dan layanan inti berjalan sebagai OS services.
   - Server Desktop GUI untuk konfigurasi server, database, service, perangkat, backup, log, dan jaringan.
   - Menutup GUI tidak boleh menghentikan Backend, PostgreSQL, atau service inti.
   - Konsep Desktop Mode dan Headless Mode disediakan pada rancangan; operasi inti tetap berjalan sebagai service.

2. **Dashboard Application**
   - Web dan Desktop.
   - Untuk Admin, Supervisor, pemantauan, laporan, konfigurasi, manajemen pengguna, gate, tarif, membership, pengecualian, dan maintenance sesuai hak akses.

3. **Cashier Application**
   - Web dan Desktop.
   - Desktop menggunakan Electron.
   - Berfokus pada transaksi Gate Out, identifikasi tiket/kendaraan, pembayaran, dan proses kasir.
   - Berkomunikasi dengan Backend pusat; Hardware Service lokal menjadi jembatan perangkat.

### 3.2 Platform dan teknologi yang ditetapkan

| Lapisan | Teknologi baseline |
|---|---|
| Backend | ASP.NET Core, C# |
| Arsitektur Backend | Modular Monolith |
| Server Desktop | Avalonia UI, .NET/C# |
| Dashboard/Cashier UI | React, TypeScript |
| Build frontend | Vite |
| UI styling/components | Tailwind CSS dan shadcn/ui |
| Cashier Desktop | Electron |
| Database | PostgreSQL |
| ORM/data access | EF Core, Dapper, Npgsql |
| Hardware Service | .NET Worker Service |
| Message broker | Eclipse Mosquitto |
| API | REST API |
| Realtime UI | WebSocket |
| Device messaging | MQTT jika didukung dan diperlukan |
| Logging | Serilog |
| Monitoring | .NET services dan Windows Performance Counters secara hybrid |

Versi framework, runtime, package, dan library harus ditetapkan pada dokumen dependency/build saat implementasi. Gunakan versi yang masih didukung dan lakukan evaluasi kompatibilitas sebelum upgrade.

### 3.3 OS dan spesifikasi server

- OS awal: Windows 11 Pro 64-bit.
- Ubuntu LTS merupakan target kompatibilitas, bukan platform primer tahap awal.
- Perangkat server yang menjadi acuan saat ini: Intel Core i3 Gen 10, RAM 8 GB, NVMe 512 GB.
- RAM 16 GB direkomendasikan sebagai peningkatan awal.
- RAM 32 GB tidak menjadi kebutuhan wajib awal.
- Kebutuhan akhir harus diverifikasi dengan load test dan penggunaan aktual.
- Docker bukan persyaratan deployment awal.
- Installer native disediakan untuk aplikasi dan service.

### 3.4 Siklus hidup service

- Backend, database, MQTT Broker, Hardware Service, dan service pendukung berjalan sebagai service/process terkelola sesuai platform.
- Service inti dikonfigurasi auto-start.
- Kegagalan service harus menghasilkan log dan alert.
- Restart otomatis dapat dilakukan untuk service yang aman direstart, tetapi restart tidak boleh menggandakan transaksi atau perintah perangkat.
- Setelah restart, sistem menjalankan pemeriksaan kesehatan dan rekonsiliasi sebelum menerima transaksi baru yang bergantung pada komponen tersebut.

---

## 4. Arsitektur Database dan Akses Data

### 4.1 Prinsip database

- PostgreSQL menjadi satu-satunya database pusat untuk data operasional utama.
- Backend merupakan satu-satunya komponen aplikasi yang memiliki kewenangan akses bisnis ke database.
- Aplikasi Dashboard, Cashier, dan Hardware Service tidak boleh mengakses tabel bisnis secara langsung.
- Database transaction digunakan untuk operasi yang memerlukan konsistensi lintas entitas.
- Foreign key, unique constraint, check constraint, index, dan transaksi database digunakan untuk menjaga integritas.
- Data historis penting tidak dihapus untuk menyelesaikan konflik atau memperbaiki tampilan.

### 4.2 Akses data

- **EF Core** digunakan untuk pemetaan entitas, perubahan data terstruktur, dan kebutuhan transaksi yang sesuai.
- **Dapper** dapat digunakan untuk query terukur/kompleks yang membutuhkan kontrol SQL lebih langsung.
- **Npgsql** menjadi provider PostgreSQL.
- Semua akses tetap melalui lapisan repository/service Backend yang terdefinisi.
- Hindari query database langsung dari UI atau perangkat.
- Migration harus memiliki versi, dapat ditinjau, dan diuji pada salinan database sebelum deployment.

### 4.3 Integritas transaksi

- Operasi yang mengubah transaksi parkir, pembayaran, refund, shift, dan perintah gate harus menggunakan transaction boundary yang jelas.
- Idempotency key atau identifier unik digunakan pada endpoint dan proses yang berpotensi diulang.
- Nomor transaksi/tiket dibuat menggunakan sequence PostgreSQL atau mekanisme atomic counter yang aman terhadap konkurensi.
- Unique constraint menjadi perlindungan terakhir terhadap duplikasi.
- Status transaksi dan pembayaran tidak boleh disimpulkan hanya dari tampilan klien.
- Konflik data harus menghasilkan status/review yang dapat ditindaklanjuti, bukan overwrite diam-diam.

### 4.4 Aturan data bisnis penting

1. **Tariff snapshot:** snapshot tarif kanonis disimpan pada entitas/tabel snapshot tersendiri. `parking_transactions.tariff_snapshot_id` mengacu ke snapshot tersebut.
2. **Total transaksi:** total pada transaksi adalah ringkasan nilai terkini. Riwayat kalkulasi disimpan secara immutable.
3. **Exemption snapshot:** informasi pembebasan/privilege dicatat sebagai snapshot; nilai yang dibebaskan bersifat informasional dan bukan pendapatan.
4. **Membership:** masa berlaku diperiksa saat kendaraan keluar. Snapshot saat masuk mencatat konteks/policy, bukan jaminan hak berlaku sampai keluar.
5. **Payment allocation:** struktur alokasi pembayaran dipertahankan. Mixed tender tidak diaktifkan sebelum kebijakan dan pengujian disetujui.
6. **Refund:** data refund dan approval dipisahkan secara struktural. Refund tidak berstatus selesai sampai settlement aktual diverifikasi.
7. **Shift:** shift tidak boleh ditutup jika masih ada transaksi atau pembayaran yang tidak aman/belum selesai.
8. **Backup:** status VERIFIED hanya diberikan setelah proses verifikasi berhasil.
9. **Retention:** data historis dipertahankan sesuai kebijakan retensi; jangan melakukan penghapusan historis otomatis tanpa kebijakan dan persetujuan.
10. **Monitoring retention:** retensi data monitoring harus ditetapkan sebelum produksi.

### 4.5 Concurrency dan penguncian

- Operasi sensitif harus mencegah dua proses mengubah objek bisnis yang sama secara tidak konsisten.
- Gunakan unique constraint, optimistic concurrency/version, row locking, atau mekanisme atomic sesuai kasus.
- Proses pembayaran, refund, penutupan shift, penggunaan tiket, dan otorisasi gate harus dirancang terhadap request paralel.
- Pengulangan request setelah timeout harus dapat mengembalikan hasil operasi sebelumnya atau status yang dapat direkonsiliasi.

---

## 5. Backend API dan Komunikasi Antar-Aplikasi

### 5.1 Prinsip API

- Prefix versi API: `/api/v1/`.
- REST API digunakan untuk transaksi, pembayaran, refund, konfigurasi, pengguna, laporan, dan query.
- WebSocket digunakan untuk pembaruan realtime pada Dashboard/Cashier, termasuk status perangkat, alert, dan perubahan transaksi yang relevan.
- MQTT digunakan untuk komunikasi perangkat yang memang memerlukan pola publish/subscribe.
- Kontrak API memiliki validasi input, response/error konsisten, authorization, audit, correlation ID, dan idempotency jika relevan.
- Perubahan kontrak yang tidak kompatibel memerlukan versi API baru atau strategi migrasi yang terdokumentasi.

### 5.2 Backend sebagai otoritas

Backend adalah otoritas tunggal untuk:
- validasi tiket dan transaksi;
- kalkulasi tarif dan penerapan snapshot;
- validasi membership dan exemption;
- verifikasi status pembayaran;
- otorisasi refund dan approval;
- validasi hak akses;
- keputusan boleh/tidaknya perintah pembukaan gate dikirim;
- rekonsiliasi status perintah dan transaksi.

Klien tidak boleh mengirim nilai final yang dipercaya begitu saja, misalnya total tarif atau status pembayaran selesai.

### 5.3 Idempotency

Idempotency wajib dipertimbangkan pada:
- pembuatan transaksi/tiket;
- pencatatan pembayaran;
- refund;
- permintaan pembukaan gate;
- pengiriman event perangkat;
- proses retry setelah timeout atau koneksi terputus.

Setiap operasi menggunakan identifier unik yang dapat ditelusuri. Retry tidak boleh menciptakan transaksi, pembayaran, refund, atau perintah gate duplikat.

### 5.4 Komunikasi realtime

- WebSocket untuk status yang perlu ditampilkan segera.
- Koneksi ulang harus memuat ulang state dari Backend, bukan menganggap event yang terlewat pasti diterima.
- Event realtime adalah pemberitahuan perubahan, bukan sumber kebenaran permanen.
- Klien harus dapat meminta snapshot status terkini setelah reconnect.

### 5.5 Penanganan error

- Error API menggunakan struktur konsisten dan correlation ID.
- Bedakan validation error, authorization error, conflict, dependency unavailable, timeout, dan internal error.
- Jangan mengirim stack trace atau informasi rahasia ke klien.
- Kondisi tidak pasti pada pembayaran atau perintah gate harus menghasilkan status yang dapat direkonsiliasi, bukan asumsi berhasil/gagal.

---

## 6. Logika Bisnis Parkir dan Alur Transaksi

### 6.1 Status transaksi

Status bisnis utama:
- `ACTIVE`
- `CANCELLED`
- `COMPLETED`

Status tambahan untuk pemulihan/rekonsiliasi dapat digunakan sesuai model database, termasuk `RECOVERY_REVIEW` untuk kondisi yang belum dapat dipastikan.

### 6.2 Alur kerja Gate In

1. Sensor mendeteksi kendaraan.
2. Tombol tiket diaktifkan selama kondisi deteksi valid.
3. Backend membuat transaksi dan identitas tiket unik.
4. Sistem mengirim perintah cetak ke printer.
5. Hasil cetak fisik harus dikonfirmasi sejauh didukung perangkat.
6. Jika hasil cetak belum pasti, transaksi masuk status penanganan `PRINT_STATUS_UNKNOWN`; sistem tidak boleh melakukan cetak ulang buta atau membuat tiket baru.
7. Gate hanya mendapat otorisasi buka setelah tiket berhasil dicetak.
8. Controller menjalankan interlock dan siklus mekanis lokal.
9. Sensor 2 bekerja secara independen untuk keselamatan/penutupan.
10. Status gate dan transaksi direkonsiliasi.

Aturan wajib: **No Successful Ticket = No Automatic Gate Opening.**

### 6.3 Alur kerja Gate Out

1. Kasir memindai barcode tiket.
2. Backend memvalidasi tiket dan status transaksi.
3. Kasir memasukkan/mengonfirmasi plat kendaraan.
4. ANPR dapat membantu; ketidakcocokan plat memberi peringatan dan tidak otomatis membatalkan tiket.
5. Kamera keluar mengambil foto sesuai kemampuan perangkat; kebijakan ketika kamera gagal masih TBD.
6. Backend menghitung tarif dari snapshot dan aturan yang berlaku.
7. Backend mengevaluasi membership dan exemption.
8. Kasir memilih metode pembayaran yang tersedia.
9. Backend memverifikasi pembayaran.
10. Gate hanya dapat dibuka setelah pembayaran sah/terverifikasi atau pengecualian yang diotorisasi.
11. Backend mengotorisasi perintah gate dan mengirimkannya melalui Hardware Service.
12. Hardware Service/controller mengembalikan status penerimaan dan eksekusi.
13. Backend merekonsiliasi status perangkat dengan transaksi.
14. Tiket yang telah digunakan tidak dapat dipakai kembali.

### 6.4 Siklus hidup command Gate

Status command yang digunakan untuk melacak siklus:
`CREATED → AUTHORIZED → SENT → RECEIVED → ACCEPTED → EXECUTED`

Status alternatif:
- `REJECTED`
- `FAILED`
- `EXPIRED`
- `UNKNOWN`

Status MQTT delivery/QoS tidak membuktikan gate secara fisik telah terbuka. Bukti eksekusi harus berasal dari feedback/status controller atau mekanisme verifikasi perangkat yang disepakati.

### 6.5 Pemulihan dan retry

Jika koneksi terputus atau respons command tidak diterima:
1. Jangan langsung mengirim ulang.
2. Cari status command berdasarkan Command ID.
3. Periksa apakah controller menerima, menerima untuk dieksekusi, atau telah mengeksekusi command.
4. Jika sudah diterima/dieksekusi, rekonsiliasi hasil ke transaksi tanpa mengirim ulang.
5. Jika belum diterima/dieksekusi, Backend melakukan validasi ulang sebelum retry.
6. Jika keadaan tetap tidak pasti, tahan proses dan tampilkan status untuk pemeriksaan operator berwenang.

### 6.6 Tarif dan membership

- Tarif progresif/bertingkat dan kebijakan grace period mengikuti PRD serta snapshot tarif transaksi.
- Daily cap dihitung dalam periode 24 jam sejak waktu masuk, bukan pergantian tanggal kalender.
- Lifetime cap dan detail formula tetap mengikuti keputusan konfigurasi yang disetujui.
- Snapshot tarif saat masuk menjadi dasar rekonstruksi perhitungan.
- Membership diperiksa saat keluar; expiry ketika kendaraan sedang parkir mengikuti kebijakan yang disepakati pada PRD.
- Satu anggota dapat memiliki beberapa kendaraan, tetapi hanya satu sesi parkir membership aktif lintas kendaraannya.
- QR/RFID/ANPR/manual lookup adalah metode identifikasi; QR dapat bersifat statis/dinamis sesuai konfigurasi.

### 6.7 Pembayaran dan pengembalian dana

- Cash wajib tersedia.
- QRIS/e-wallet/debit/kartu kredit/EDC dapat ditambahkan sesuai integrasi dan verifikasi.
- Internet outage tidak menghalangi pembayaran tunai.
- Pembayaran non-tunai hanya dianggap sah jika provider/perangkat memberi verifikasi yang memadai.
- Status tidak diketahui tidak boleh membuka gate.
- Kasir memasukkan uang diterima; Backend menghitung kembalian.
- Refund memiliki alasan, requester, approver, metode asli, metode aktual, jumlah, waktu, dan status settlement.
- Kebijakan penggunaan metode refund ditentukan Admin.
- Refund tidak dianggap selesai sampai settlement aktual diverifikasi.

---

## 7. Integrasi Perangkat Keras dan Kendali Perangkat

### 7.1 Prinsip umum

- Integrasi hardware dilakukan melalui adapter/abstraction layer (HAL) dan Hardware Service sesuai jenis perangkat.
- Tidak menjanjikan kompatibilitas semua model sebelum pengujian fisik.
- Setiap perangkat memiliki identitas, konfigurasi, status, health check, dan log.
- Perintah perangkat harus memiliki ID unik, timestamp, correlation ID, dan status yang dapat direkonsiliasi.
- Controller menerapkan interlock keselamatan lokal; backend tidak menggantikan proteksi fisik.

### 7.2 Gate In

- Gate In Controller berkomunikasi langsung dengan Local Server melalui jaringan kabel.
- Tidak memerlukan komputer kasir khusus di Gate In.
- Printer tiket terhubung ke Local Server melalui USB atau Ethernet sesuai model.
- Kamera IP berada di LAN dan dikelola Camera Service.
- Sensor 1 mendeteksi keberadaan kendaraan untuk mengaktifkan tombol tiket.
- Sensor 2 adalah modul/controller terpisah dan independen untuk fungsi keselamatan/penutupan.
- Model controller, printer, sensor, barrier, dan protokol final masih perlu diuji dan ditetapkan.

### 7.3 Gate Out

- Setiap komputer kasir menjalankan Cashier Application dan Gate Out Hardware Service lokal.
- Hardware Service berkomunikasi dengan controller dan perangkat yang terhubung ke komputer kasir.
- Cashier Application tidak mengendalikan perangkat secara langsung tanpa jalur service yang disetujui.
- Jika Hardware Service terputus, controller menyelesaikan command yang telah diterima sesuai safety design, lalu menolak command baru sampai komunikasi pulih.
- Gate Out controller tidak boleh membuka gate hanya berdasarkan instruksi UI; otorisasi berasal dari Backend.

### 7.4 Printer

- Printer thermal 80mm menjadi baseline perangkat cetak tiket.
- Sistem memantau paper out, cover open, error, dan status koneksi jika didukung.
- Status READY tidak sama dengan bukti tiket tercetak secara fisik.
- Metode konfirmasi hasil cetak harus diverifikasi terhadap model printer/SDK/driver yang dipilih.
- Jika hasil cetak tidak pasti, gunakan rekonsiliasi; hindari duplikasi tiket.

### 7.5 Kamera dan ANPR

- Kamera IP dikelola Camera Service.
- Foto kendaraan menjadi bukti operasional dan disimpan di Local File Storage.
- Database menyimpan metadata, waktu, identitas kamera, transaksi terkait, dan path/referensi file.
- ANPR bersifat opsional dan tidak menjadi satu-satunya metode identifikasi.
- Kegagalan kamera Gate Out dan kebijakan transaksi saat kamera tidak tersedia masih TBD.
- Retensi foto dan bukti harus ditetapkan pada kebijakan operasional/retensi.

### 7.6 Sensor dan keselamatan

- Sensor 2 memiliki controller independen.
- Penutupan barrier tidak boleh dilakukan jika sensor/interlock lokal menunjukkan area belum aman.
- Hilangnya koneksi aplikasi tidak boleh menonaktifkan proteksi keselamatan lokal.
- Prosedur emergency opening dan normal manual opening mengikuti otorisasi dan audit yang ditetapkan PRD.
- Pengujian keselamatan fisik wajib dilakukan sebelum gate dioperasikan.

### 7.7 MQTT

- Broker: Eclipse Mosquitto.
- MQTT hanya digunakan untuk perangkat yang sesuai; tidak semua perangkat wajib menggunakan MQTT.
- Gunakan autentikasi, ACL, identitas unik tiap Hardware Service/perangkat, dan pembatasan topic.
- Pesan memiliki message ID, timestamp, correlation ID, serta mekanisme deduplikasi.
- QoS/acknowledgement MQTT tidak dianggap bukti bahwa tindakan fisik telah terjadi.
- Detail topic, payload, QoS, retain, expiry, dan mekanisme provisioning perangkat ditetapkan dalam dokumen integrasi perangkat.

---

## 8. Arsitektur Keamanan, Autentikasi, dan Otorisasi

### 8.1 Autentikasi

- ASP.NET Core Identity Hybrid menjadi dasar autentikasi.
- Web menggunakan secure cookie dan perlindungan CSRF.
- Desktop menggunakan token sesuai flow yang ditetapkan.
- Service/perangkat menggunakan identitas unik dan Device Token; mTLS digunakan jika didukung dan sesuai deployment.
- Password disimpan menggunakan BCrypt password hashing.
- Rahasia/token tidak boleh ditulis ke log.

### 8.2 Sesi

- Satu sesi user aktif per komputer.
- Timeout default 10 menit.
- Peringatan pada menit ke-9.
- Pengguna dapat memilih “Tetap Login”.
- Admin dapat mencabut sesi.
- Timeout sesi tidak diterapkan ketika transaksi aktif masih berada dalam proses yang memerlukan penyelesaian aman.
- Timeout transaksi aktif default 15 menit, peringatan pada menit ke-14; Admin dapat mengatur nilai sesuai kebijakan.
- Transaksi tidak dihapus otomatis karena timeout; transaksi masuk proses pemulihan/review bila perlu.

### 8.3 Otorisasi

Role baseline:
- Super Admin
- Admin
- Supervisor
- Cashier
- Operator
- Maintenance Technician

- Pemeriksaan permission wajib di Backend.
- UI hanya menyembunyikan/membatasi kontrol sebagai kemudahan, bukan sebagai mekanisme keamanan.
- Matriks permission rinci perlu ditetapkan dan diuji sebelum produksi.
- Tindakan sensitif memerlukan approval sesuai role/policy, termasuk alasan dan pencatatan requester/approver.
- Normal manual gate opening memerlukan permintaan Cashier dan persetujuan Supervisor/Admin.
- Emergency opening mengikuti prosedur darurat; Operator dapat menjalankan sesuai konfigurasi dan wajib ditinjau Supervisor/Admin setelah kondisi pulih.
- Semua manual opening diaudit.

### 8.4 Identitas perangkat/workstation

- Workstation dan Hardware Service memiliki identitas terdaftar.
- Device Token bersifat unik, dapat dicabut, dan tidak digunakan bersama.
- mTLS diterapkan jika didukung oleh perangkat dan deployment.
- Proses provisioning, rotasi, dan revokasi token masih memerlukan spesifikasi rinci.

### 8.5 Jejak audit

Audit untuk tindakan sensitif dan perubahan penting mencakup:
- actor/user atau identitas service;
- action;
- resource/record;
- nilai sebelum dan sesudah jika relevan;
- reason;
- source/device;
- timestamp;
- result/status;
- correlation ID.

Audit bisnis bersifat permanen dan tidak dapat diubah melalui alur normal aplikasi. Log aplikasi dan audit bisnis dipisahkan.

### 8.6 Proteksi komunikasi dan aplikasi

- Gunakan HTTPS/TLS untuk komunikasi yang relevan.
- Batasi port dan akses jaringan sesuai peran komponen.
- Validasi input pada Backend.
- Terapkan rate limiting pada endpoint autentikasi dan endpoint sensitif.
- Cegah CSRF untuk autentikasi cookie.
- Error ke klien tidak boleh membocorkan stack trace, secret, atau detail internal.
- Terapkan least privilege pada akun OS, database, broker, dan service.

---

## 9. Backup, Pemulihan, Pemulihan Bencana, dan Keberlangsungan Bisnis

### 9.1 Sasaran pemulihan

- **RPO:** maksimal 15 menit.
- **RTO:** maksimal 24 jam.

Sasaran tersebut harus dibuktikan melalui pengujian restore dan simulasi pemulihan, bukan hanya konfigurasi.

### 9.2 Strategi backup

- Logical backup PostgreSQL menggunakan `pg_dump`/`pg_restore`.
- Physical backup dan WAL/PITR menjadi bagian rancangan pemulihan.
- Tool dan otomasi physical backup/WAL masih TBD.
- Backup disimpan pada Local Server dan salinan eksternal seperti HDD/SSD eksternal atau NAS.
- Cloud backup dapat dipertimbangkan kemudian sebagai opsi tambahan, bukan ketergantungan operasi inti.

### 9.3 Retensi baseline

- Backup harian: retensi 30 hari.
- Backup bulanan: retensi 12 bulan.
- Backup penting dapat dipertahankan permanen sesuai kebijakan.
- Kebijakan final harus mempertimbangkan kapasitas media dan uji pemulihan.

### 9.4 Verifikasi backup

Status backup hanya menjadi `VERIFIED` setelah pemeriksaan integritas/validasi yang ditentukan berhasil. File yang sekadar selesai disalin tidak otomatis dianggap backup valid.

### 9.5 Pemulihan dan pemulihan bencana

- Restore diuji pada database/lingkungan terpisah sebelum digunakan untuk menggantikan produksi.
- Catat waktu, sumber backup, checksum/hasil verifikasi, versi schema, hasil restore, dan pelaksana.
- Setelah restore, validasi transaksi, pembayaran, shift, command gate, konfigurasi, dan file terkait.
- Sistem tidak boleh menerima transaksi normal sebelum health check dan rekonsiliasi selesai.
- Prosedur pemulihan harus mencakup kegagalan disk, database, server, dan kehilangan file bukti.

### 9.6 Keberlangsungan bisnis

- Internet tidak dibutuhkan untuk transaksi lokal inti.
- Kegagalan server pusat/database/backend menghentikan transaksi baru pada semua gate.
- Kegagalan satu perangkat/gate diisolasi pada area terdampak selama aman.
- Tidak ada transaksi offline pada komputer kasir ketika server pusat tidak tersedia.
- Prosedur manual darurat harus ditetapkan terpisah, diawasi, dan diaudit; prosedur tersebut bukan mode transaksi otomatis offline.

---

## 10. Logging, Pemantauan, Notifikasi, dan Pengelolaan Insiden

### 10.1 Pencatatan log

- Serilog digunakan untuk structured logging.
- Format JSON digunakan untuk log terstruktur.
- Log aplikasi dan audit bisnis disimpan terpisah.
- Log aplikasi mencakup timestamp, level, service, environment, correlation ID, event, dan konteks teknis yang relevan.
- Secret, password, token, dan data sensitif yang tidak diperlukan tidak boleh dicatat.
- Retensi log harus ditetapkan berdasarkan jenis log, kebutuhan audit, kapasitas, dan aturan operasional.

### 10.2 Pemantauan

- Monitoring awal menggunakan layanan .NET dan Windows Performance Counters secara hybrid.
- Monitor status Backend, PostgreSQL, MQTT Broker, Hardware Service, controller, printer, kamera, konektivitas, storage, CPU, RAM, dan disk.
- Health state sistem:
  - `HEALTHY`
  - `DEGRADED`
  - `RECOVERY_MODE`
  - `CRITICAL`
- Riwayat perubahan health state disimpan permanen.
- Tidak menggunakan satu angka Device Health Score agregat pada baseline awal.

### 10.3 Peringatan dan insiden

Severity:
- `INFO`
- `WARNING`
- `ERROR`
- `CRITICAL`

Lifecycle alert:
- `NEW`
- `ACKNOWLEDGED`
- `RESOLVED`

- Acknowledge tidak sama dengan resolve.
- ERROR/CRITICAL tetap aktif sampai akar masalah diperbaiki dan penyelesaian diverifikasi Supervisor/Admin dengan bukti.
- Incident aktif yang sama dideduplikasi.
- Jika masalah muncul kembali setelah resolved, buat incident baru yang terhubung ke riwayat sebelumnya.
- Penerima notifikasi dan preferensi user dikelola terpisah.
- Incident mencatat waktu mulai, acknowledge, resolve, penyebab, dampak, tindakan, dan pihak yang menangani.
- Analitik MTTR dan downtime dapat dihitung dari data incident.

### 10.4 Notifikasi

- CRITICAL harus memiliki penerima yang berwenang dan dikonfigurasi.
- Alert penting tampil di aplikasi.
- Bunyi notifikasi untuk Admin/Supervisor, bukan Cashier.
- Acknowledge/mute tidak menghapus incident.
- Notifikasi dapat dikirim ke Telegram/WhatsApp jika internet dan provider tersedia.
- Pengiriman, kegagalan, retry, dan acknowledgement notifikasi dicatat.
- Jika Admin PC tidak aktif, status incident tetap tersimpan di Local Server.

---

## 11. Kinerja, Skalabilitas, dan Keandalan

### 11.1 Prinsip

- Target numerik performa tidak boleh dibuat tanpa dasar pengukuran.
- Baseline hardware server saat ini adalah i3 Gen 10, RAM 8 GB, NVMe 512 GB; RAM 16 GB direkomendasikan.
- Uji beban harus merepresentasikan jumlah gate, kasir, transaksi, perangkat, laporan, dan beban monitoring yang realistis.
- Bottleneck harus diukur pada Backend, PostgreSQL, jaringan, disk, dan perangkat.

### 11.2 Keandalan

- Semua operasi yang dapat diulang harus idempotent.
- Status tidak pasti harus direkonsiliasi.
- Service penting memiliki auto-start dan mekanisme recovery.
- Database constraint melindungi integritas dari request paralel.
- Controller mempertahankan safety interlock lokal.
- Kegagalan komponen harus menghasilkan alert dan status yang terlihat.
- Tidak boleh ada pembukaan gate hanya karena timeout dianggap berhasil.

### 11.3 Skalabilitas

- Sistem awal ditujukan untuk satu lokasi.
- Jumlah Gate In/Out dapat dikonfigurasi sesuai kapasitas deployment.
- Penambahan gate/perangkat memerlukan registrasi identitas, konfigurasi, pengujian, dan health check.
- Arsitektur modular memungkinkan pengembangan, tetapi tidak mengasumsikan skala multi-lokasi pada versi awal.

### 11.4 Pengujian wajib

- Functional test alur Gate In dan Gate Out.
- Concurrent request dan idempotency test.
- Payment/refund state test.
- Gate command recovery test.
- Printer outcome unknown/reconciliation test.
- Database backup/restore test.
- Service restart dan server reboot recovery test.
- Hardware-in-the-loop test pada model perangkat aktual.
- Load test dengan skenario operasional yang disetujui.

---

## 12. Pembaruan Aplikasi, Konfigurasi, dan Pengelolaan Deployment

### 12.1 Pembaruan aplikasi

- Update tidak berjalan otomatis tanpa persetujuan Admin.
- Sistem memberi notifikasi ketersediaan versi baru.
- Sebelum update, lakukan backup dan verifikasi.
- Update dijalankan ketika tidak ada transaksi aktif yang belum aman diselesaikan.
- Migration database harus diuji dan memiliki strategi rollback/forward recovery.
- Setelah update, jalankan health check terhadap Backend, database, service, aplikasi, dan perangkat.
- Jika validasi gagal, lakukan rollback sesuai prosedur.
- Update tidak boleh menghapus data atau konfigurasi operasional.

### 12.2 Pengelolaan konfigurasi

- Konfigurasi memiliki sumber kebenaran yang jelas per kelompok.
- Hindari duplikasi konfigurasi yang dapat menghasilkan nilai berbeda antar aplikasi.
- Perubahan konfigurasi sensitif diaudit.
- Konfigurasi gate/perangkat harus memiliki identitas dan status aktif/nonaktif.
- Gate/perangkat dinonaktifkan, bukan dihapus, jika masih memiliki histori terkait.

### 12.3 Deployment

- Deployment awal menggunakan installer native.
- Docker bukan prasyarat.
- Konfigurasi service OS, firewall, port, database, broker, file storage, dan backup harus didokumentasikan.
- Instalasi/upgrade harus memeriksa dependency dan kompatibilitas.
- Lingkungan staging dan production dipisahkan jika memungkinkan.
- Perubahan production harus melalui backup, approval, deployment, health check, dan pencatatan hasil.

---

## 13. Risiko Teknis, Batasan, dan Keputusan Terbuka

Item berikut tetap TBD dan tidak boleh dianggap telah diputuskan hanya karena dokumen ini memuat rancangan umum.

| ID | Area | Hal yang masih perlu diputuskan/diverifikasi |
|---|---|---|
| TBD-01 | Hardware | Model final ESP32/Arduino, controller, barrier, sensor, dan wiring |
| TBD-02 | Printer | Model printer, driver/SDK, dan metode konfirmasi cetak fisik |
| TBD-03 | Camera | Model kamera IP, protokol, penyimpanan, dan kebijakan kegagalan kamera Gate Out |
| TBD-04 | Sensor 2 | Model controller independen, wiring, fail-safe, dan prosedur uji keselamatan |
| TBD-05 | Gate protocol | Protokol, payload, timeout, feedback, dan command reconciliation final |
| TBD-06 | MQTT | Topic, payload, QoS, retain, expiry, provisioning, rotasi credential |
| TBD-07 | .NET | Versi .NET LTS dan jadwal upgrade |
| TBD-08 | Authentication | Detail token flow Desktop dan service |
| TBD-09 | mTLS | Cakupan dan mekanisme sertifikat perangkat |
| TBD-10 | RBAC | Matriks permission lengkap per role dan aksi |
| TBD-11 | Tariff | Formula final, pembulatan, contoh uji, dan edge cases |
| TBD-12 | Membership | QR ditetapkan pada level member atau kendaraan |
| TBD-13 | Payment | Provider/gateway/EDC dan metode verifikasi tiap metode non-tunai |
| TBD-14 | Refund | Integrasi settlement dan prosedur verifikasi metode aktual |
| TBD-15 | Backup | Tool physical backup, WAL/PITR, otomasi, dan uji berkala |
| TBD-16 | Retention | Retensi log, monitoring, foto, bukti, dan data operasional |
| TBD-17 | Performance | Target latency/throughput berdasarkan load test |
| TBD-18 | Camera failure | Kebijakan Gate Out saat kamera gagal |
| TBD-19 | Print confirmation | Bukti fisik cetak dan prosedur `PRINT_STATUS_UNKNOWN` per model |
| TBD-20 | Deployment | Topologi jaringan, IP plan, firewall, dan hardening server final |

### 13.1 Risiko utama

- Hardware yang belum diuji dapat memiliki perilaku/protokol berbeda dari asumsi.
- Printer dapat melaporkan READY walaupun tiket tidak tercetak secara fisik.
- Putus komunikasi dapat menyebabkan status command tidak pasti.
- Perangkat keselamatan yang tidak independen berisiko membahayakan kendaraan/orang.
- Backup yang belum diuji restore tidak dapat dianggap dapat dipulihkan.
- Kapasitas server aktual harus divalidasi melalui pengujian beban.
- Integrasi pembayaran non-tunai bergantung pada kemampuan verifikasi provider/perangkat.

### 13.2 Kriteria sebelum produksi

Sebelum sistem dinyatakan siap produksi, minimal:
1. Model hardware aktual telah diuji dan dicatat.
2. Safety interlock gate dan Sensor 2 lulus pengujian fisik.
3. Print confirmation dan skenario hasil cetak tidak pasti telah diuji.
4. Payment, refund, dan gate command reconciliation lulus uji.
5. RBAC dan approval matrix telah disetujui.
6. Backup dan restore terbukti memenuhi RPO/RTO.
7. Monitoring retention dan audit retention ditetapkan.
8. Load test mewakili jumlah gate dan kasir yang direncanakan.
9. Prosedur recovery, emergency, dan maintenance telah diuji.
10. Semua TBD yang kritis terhadap keselamatan, integritas transaksi, atau keamanan telah diselesaikan.

---

## 14. Tata Kelola Baseline

1. Dokumen ini merupakan rekonstruksi naskah teknis berdasarkan keputusan yang tersedia.
2. Baseline teknis v1.0 sebelumnya telah disetujui pengguna; rekonstruksi ini tidak menggantikan file asli sebagai bukti verbatim.
3. Perubahan terhadap keputusan yang telah dikunci memerlukan persetujuan eksplisit.
4. TBD harus tetap terlihat sampai diputuskan melalui pembahasan dan dicatat.
5. Setiap perubahan harus menyebut alasan, dampak terhadap PRD/DATABASE-SCHEMA/API-SPEC, serta versi dokumen.
6. Jika terjadi konflik antardokumen, hentikan asumsi implementasi dan lakukan consistency review.
7. PRD menetapkan kebutuhan produk; TECHNICAL-SPEC menetapkan rancangan teknis; DATABASE-SCHEMA menetapkan struktur data; API-SPEC menetapkan kontrak antarmuka.
