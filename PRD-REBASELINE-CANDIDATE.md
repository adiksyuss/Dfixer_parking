# D’FIXER PARKING — PRD KANDIDAT REBASELINE

**Status:** KANDIDAT — BELUM DISETUJUI — BELUM DIKUNCI\
**Sumber:** PRD.md (rekonstruksi repositori; bukan salinan verbatim yang terverifikasi)\
**Cakupan crosswalk:** RBL-PRD-001 sampai RBL-PRD-096

> Dokumen ini membawa seluruh materi dan kebutuhan dari PRD rekonstruksi agar tidak ada kebutuhan yang hilang. Status persetujuan atau penguncian di dalam naskah sumber merupakan klaim historis, bukan bukti bahwa file ini adalah baseline asli. Gunakan REBASELINE-CROSSWALK.md untuk provenance dan cakupan persetujuan tiap keputusan. Materi di bawah adalah kandidat dan belum otomatis menjadi kebutuhan yang disetujui.

---

# D’FIXER PARKING — DOKUMEN KEBUTUHAN PRODUK
## Dokumen Konsolidasi — Draft Audit v0.1

> **STATUS DOKUMEN KONSOLIDASI: DRAFT UNTUK AUDIT — BELUM DIKUNCI.**

> **CHANGE-001 berlaku:** Seluruh bagian operasional PRD yang masih menyebut saldo/deposit member, top-up, debit, ledger, insufficient-balance policy, atau refund deposit telah digantikan. Membership bulanan/tahunan dan pembayaran perusahaan untuk pendaftaran/perpanjangan tetap berlaku. Saldo kasir/kas shift adalah domain kas operasional yang berbeda dan tetap ada.
> Paket ini merupakan penyusunan ulang dari artefak Library dan keputusan yang tercatat dalam history percakapan. Ini bukan salinan verbatim dokumen asli yang pernah disetujui. Baseline PRD v1.0, TECHNICAL-SPEC v1.0, dan DATABASE-SCHEMA v1.0 tetap menjadi acuan keputusan sampai rekonsiliasi dan persetujuan konsolidasi selesai.
> Keputusan APPROVED dipertahankan; PROPOSED dan TBD tidak dinaikkan statusnya. Tidak ada migrasi database, perubahan kode, atau deployment yang dilakukan oleh paket dokumentasi ini.

# D’FIXER PARKING
## Dokumen Kebutuhan Produk (PRD)
### Versi 1.0 — Baseline Resmi Terkunci

**Status:** APPROVED / BASELINE LOCKED\
**Dokumen:** `PRD.md`\
**Produk:** D’FIXER PARKING\
**Versi:** 1.0\
**Bahasa:** Indonesia

> **Catatan rekonstruksi:** Dokumen ini disusun kembali berdasarkan keputusan yang telah disetujui dan konteks percakapan perancangan D’FIXER PARKING. Ini adalah rekonstruksi baseline, bukan salinan verbatim dari file asli. Rumusan yang tidak tersedia secara verbatim ditulis ulang tanpa mengubah keputusan yang telah dikunci. Item yang belum diputuskan tetap ditandai sebagai TBD/Open Decision.

---

# 1. Ringkasan Produk

## 1.1. Gambaran Umum

D’FIXER PARKING adalah sistem manajemen dan operasional parkir untuk satu lokasi parkir dengan konsep **semi-manless**. Sistem menggabungkan aplikasi pengelolaan parkir, komputer kasir, server lokal, controller perangkat, sensor, printer tiket, kamera, dan barrier gate.

Sistem dirancang dengan pendekatan **Local-first / Offline-first pada jaringan lokal**. Operasional inti tidak bergantung pada koneksi internet selama Local Server, Backend API, PostgreSQL, LAN, dan perangkat lokal berfungsi.

Sistem pada tahap awal hanya mencakup satu lokasi fisik. Jumlah Gate In dan Gate Out dapat dikembangkan sesuai kebutuhan lokasi, tetapi pengelolaan multi-lokasi bukan bagian dari ruang lingkup versi awal.

## 1.2. Tujuan Produk

1. Mengelola proses kendaraan masuk dan keluar secara terstruktur.
2. Mengurangi ketergantungan pada pencatatan manual.
3. Menghitung tarif parkir secara otomatis dan konsisten.
4. Mengelola membership dan hak bebas biaya kendaraan.
5. Memastikan pembayaran tervalidasi sebelum kendaraan keluar.
6. Menyediakan laporan operasional dan keuangan.
7. Memantau kondisi gate, perangkat, server, dan aktivitas operasional.
8. Menjaga integritas transaksi, pembayaran, audit, dan data historis.
9. Menjaga keselamatan perangkat gate meskipun aplikasi atau komunikasi mengalami gangguan.
10. Memungkinkan pengembangan perangkat dan gate tambahan tanpa mengubah prinsip arsitektur utama.

## 1.3. Sasaran Pengguna

- Super Admin
- Admin
- Supervisor
- Cashier
- Operator
- Maintenance Technician

## 1.4. Prinsip Dasar Produk

- Local-first; server lokal menjadi pusat data dan proses bisnis.
- Backend merupakan satu-satunya otoritas logika bisnis.
- PostgreSQL menjadi sumber data utama.
- Controller tetap menjalankan interlock keselamatan fisik secara lokal.
- Tidak ada pembukaan gate otomatis tanpa otorisasi Backend yang sah.
- Tidak boleh ada transaksi atau pembayaran ganda akibat retry atau gangguan komunikasi.
- Data transaksi, pembayaran, dan audit historis harus dipertahankan.
- Kegagalan satu perangkat/periferal sedapat mungkin hanya memengaruhi gate/perangkat terkait.
- Keputusan yang belum ditetapkan dicatat sebagai TBD dan tidak boleh diasumsikan.

# 2. Ruang Lingkup Produk

## 2.1. Termasuk dalam Ruang Lingkup

1. Operasional kendaraan masuk (Gate In).
2. Operasional kendaraan keluar (Gate Out).
3. Pengelolaan transaksi dan tiket parkir.
4. Pengelolaan kategori kendaraan dan tarif.
5. Progressive tariff, grace period, daily cap, dan lifetime cap.
6. Membership berlangganan bulanan/tahunan dan special membership tanpa saldo/deposit.
7. Hak bebas biaya kendaraan terdaftar.
8. Pembebasan biaya satu kali dan pengecualian darurat.
9. Pembayaran tunai dan metode non-tunai yang diaktifkan.
10. Pengelolaan shift kasir.
11. Pengelolaan kas operasional dan pengeluaran.
12. Laporan operasional, keuangan, dan rekonsiliasi.
13. Dashboard dan monitoring real-time pada LAN.
14. Manajemen pengguna, role, dan permission.
15. Pengelolaan lokasi dan gate untuk satu lokasi.
16. Integrasi hardware dan monitoring perangkat.
17. Preventive maintenance dan work order.
18. Keamanan aplikasi, audit trail, backup, restore, dan recovery.
19. Pengaturan sistem dan pengelolaan data.
20. Aplikasi Server, Dashboard, dan Cashier.

## 2.2. Di Luar Ruang Lingkup Versi Awal

- Multi-location / multi-branch management.
- Arsitektur cloud-first atau ketergantungan internet untuk transaksi inti.
- Aplikasi mobile khusus pengunjung/member.
- Portal mandiri anggota untuk registrasi, pembayaran, atau perpanjangan.
- Perpanjangan membership otomatis.
- Mode Limited Offline pada komputer kasir dengan antrean transaksi lokal.
- Pengoperasian transaksi baru ketika layanan pusat yang wajib tersedia gagal.
- Sistem refund otomatis kompleks atau integrasi otomatis refund ke seluruh payment gateway.
- Pengelolaan inventaris/spare-part lengkap.
- Device Health Score numerik.
- Prometheus/Grafana sebagai kebutuhan awal.
- Microservices, Kubernetes, atau Docker sebagai prasyarat deployment awal.

## 2.3. Batas Operasional saat Gangguan

- Gangguan internet saja tidak menghentikan operasional inti selama layanan lokal sehat.
- Jika Local Server, Backend API, PostgreSQL, atau LAN pusat gagal sehingga layanan pusat tidak tersedia, seluruh gate menghentikan penerimaan transaksi baru.
- Controller boleh menyelesaikan siklus fisik yang sebelumnya telah diterima dan divalidasi, dengan tetap menjalankan keselamatan lokal.
- Kegagalan satu periferal, satu komputer kasir, Hardware Service, atau controller mengisolasi gate/perangkat terkait apabila layanan pusat masih sehat.
- Tidak ada antrean transaksi offline pada komputer kasir sebagai pengganti Backend pusat.

# 3. Arsitektur Produk dan Aplikasi

## 3.1. Arsitektur Tingkat Tinggi

Sistem menggunakan arsitektur **Centralized Local-first** dengan satu Local Server dan satu PostgreSQL pusat.

Komponen utama:
- Server Application.
- Backend API.
- PostgreSQL.
- Dashboard Application.
- Cashier Application.
- Hardware Service pada setiap komputer kasir Gate Out.
- Controller ESP32/Arduino.
- Sensor, printer tiket, kamera, RFID, dan barrier.
- MQTT Broker Eclipse Mosquitto untuk perangkat yang mendukung komunikasi MQTT.

Backend adalah otoritas tunggal untuk aturan bisnis, transaksi, tarif, pembayaran, dan otorisasi pembukaan gate. Controller bertanggung jawab atas eksekusi perangkat dan keselamatan fisik lokal.

## 3.2. Tiga Aplikasi

### A. Aplikasi Server
Aplikasi desktop untuk konfigurasi dan pengelolaan server, database, service, hardware, backup, log, dan jaringan. Backend, database, dan service harus tetap berjalan sebagai layanan sistem operasi meskipun GUI Server Application ditutup.

Mendukung konsep:
- Desktop Mode.
- Headless Mode.

### B. Aplikasi Dashboard
Digunakan Admin, Supervisor, dan role lain sesuai permission untuk:
- Monitoring operasional.
- Manajemen pengguna.
- Manajemen kategori dan tarif.
- Membership dan fee exemption.
- Laporan dan rekonsiliasi.
- Pengelolaan gate dan hardware.
- Maintenance.
- Konfigurasi, backup, dan audit.

Dashboard tersedia dalam Web dan Desktop.

### C. Aplikasi Kasir
Digunakan untuk proses kendaraan keluar, pemindaian tiket, input nomor polisi, perhitungan tarif, pembayaran, dan proses gate exit.

Cashier tersedia dalam Web dan Desktop. Setiap komputer kasir Gate Out menjalankan Hardware Service lokal untuk komunikasi dengan controller/perangkat Gate Out.

## 3.3. Topologi Perangkat

### Gate In
- ESP32/Arduino terhubung ke Local Server melalui Ethernet kabel.
- Controller menangani Sensor 1, tombol tiket, barrier, dan interlock keselamatan lokal.
- Sensor 2 menggunakan modul/controller terpisah dan bekerja mandiri untuk deteksi lintasan serta perilaku penutupan barrier.
- Printer tiket 80 mm terhubung ke Local Server melalui USB atau Ethernet.
- IP camera terhubung ke LAN dan dikelola Camera Service di Local Server.
- Gate In tidak memerlukan komputer kasir tersendiri.

### Gate Out
- Setiap Gate Out memiliki komputer kasir.
- Cashier Application dan Hardware Service berjalan pada komputer tersebut.
- Controller Gate Out terhubung langsung ke komputer kasir terkait.
- Hardware Service menjadi gateway perangkat lokal dan bukan otoritas bisnis.

## 3.4. Teknologi Baseline

- Backend: ASP.NET Core / C#.
- Server Desktop: Avalonia UI.
- Dashboard/Cashier: React + TypeScript.
- Desktop wrapper Dashboard/Cashier: Electron.
- Build frontend: Vite.
- UI: Tailwind CSS dan shadcn/ui.
- Database: PostgreSQL.
- Data access: EF Core, Dapper, Npgsql.
- Hardware Service: .NET Worker Service.
- MQTT Broker: Eclipse Mosquitto.
- Komunikasi: REST API, WebSocket, MQTT sesuai kebutuhan perangkat.
- Logging aplikasi: Serilog.
- OS server awal: Windows 11 Pro 64-bit.
- Deployment awal menggunakan installer native; Docker bukan prasyarat.

## 3.5. Jaringan

- LAN kabel dengan topologi star.
- Gigabit switch disarankan.
- Local Server menggunakan IP statis.
- Komputer kasir dan controller menggunakan IP statis atau DHCP reservation.
- Database tidak boleh terekspos ke jaringan publik.
- Akses database bisnis hanya melalui Backend API.

# 4. Kebutuhan Fungsional

## 4.1. Modul 01 — Kendaraan Masuk (Gate In)

### Alur utama
1. Sensor 1 mendeteksi kendaraan.
2. Tombol tiket aktif hanya ketika kendaraan terdeteksi.
3. Pengunjung menekan tombol tiket.
4. Backend membuat transaksi parkir dan kode tiket unik.
5. Sistem mengirim perintah cetak ke printer thermal 80 mm.
6. Sistem memverifikasi hasil cetak.
7. Gate hanya menerima otorisasi buka setelah tiket berhasil dicetak.
8. Controller menjalankan siklus barrier dengan keselamatan lokal.
9. Sensor 2 secara independen menangani deteksi kendaraan melewati gate dan perilaku penutupan.

### Aturan bisnis
- **No Successful Ticket = No Automatic Gate Opening.**
- Tiket harus memiliki kode unik/barcode.
- Transaksi dibuat dan disimpan sebelum otorisasi gate.
- Status `READY` printer tidak cukup untuk membuktikan tiket secara fisik telah tercetak.
- Jika status cetak tidak pasti, sistem tidak boleh langsung membuat atau mencetak tiket baru. Status harus direkonsiliasi.
- Jika tiket tercetak tetapi kendaraan tidak masuk, Operator berwenang dapat membatalkan tiket dengan alasan. Aktor, waktu, transaksi, dan tiket dicatat. Barcode menjadi tidak berlaku.
- Kegagalan ANPR tidak menghalangi kendaraan masuk.
- Kegagalan kamera Gate In dicatat sebagai fault dan tidak otomatis memblokir entry.
- Sensor 2 tetap menjalankan keselamatan secara independen dari aplikasi.

### Status transaksi bisnis
- `ACTIVE`
- `CANCELLED`
- `COMPLETED`

Status teknis pencetakan dan pemulihan dikelola terpisah.

## 4.2. Modul 02 — Kendaraan Keluar (Gate Out)

### Alur utama
1. Pengunjung menyerahkan tiket kepada Cashier.
2. Cashier memasukkan nomor polisi dan memindai barcode.
3. Backend memvalidasi tiket dan transaksi.
4. Sistem memeriksa data kendaraan dan memberi peringatan jika terdapat ketidaksesuaian ANPR/nomor polisi.
5. Kamera Gate Out mengambil foto kendaraan.
6. Backend menghitung tarif menggunakan snapshot tarif transaksi.
7. Backend memeriksa membership dan fee exemption.
8. Cashier memproses pembayaran.
9. Backend memastikan pembayaran telah terverifikasi atau terdapat pengecualian yang sah.
10. Backend mengotorisasi gate.
11. Hardware Service meneruskan perintah ke controller Gate Out.
12. Controller menjalankan siklus fisik dengan keselamatan lokal.
13. Hasil gate direkonsiliasi dan transaksi diselesaikan.

### Aturan bisnis
- Pembayaran harus terverifikasi sebelum gate dibuka.
- Jika pembayaran belum terverifikasi, gate tetap tertutup kecuali prosedur pengecualian yang sah telah dilakukan.
- Barcode yang sudah digunakan untuk menyelesaikan transaksi tidak boleh digunakan kembali.
- Ketidaksesuaian nomor polisi memberi peringatan, bukan pembatalan otomatis tiket.
- ANPR bersifat opsional; input manual tetap tersedia.
- Jika status perintah gate tidak diketahui, sistem harus merekonsiliasi status controller sebelum retry.
- Kebijakan kegagalan kamera Gate Out masih TBD.

## 4.3. Modul 03 — Arsitektur Sistem

- Satu Local Server dan satu database pusat.
- Backend API menjadi satu-satunya akses aplikasi ke database bisnis.
- Internet tidak menjadi dependensi transaksi inti.
- Tidak ada Limited Offline Mode atau antrean transaksi lokal kasir.
- Jika layanan pusat wajib gagal, transaksi baru dihentikan.
- Kegagalan periferal/komputer kasir yang terisolasi tidak boleh menghentikan gate lain jika layanan pusat sehat.
- Penambahan gate harus dapat dilakukan melalui konfigurasi tanpa mengubah prinsip arsitektur.

## 4.4. Modul 04 — Pengelolaan Pengguna dan Peran

Role:
1. **Super Admin** — kontrol sistem penuh.
2. **Admin** — pengelolaan operasional dan konfigurasi sesuai permission.
3. **Supervisor** — pengawasan operasional dan persetujuan tindakan tertentu.
4. **Cashier** — proses Gate Out dan pembayaran.
5. **Operator** — pengawasan Gate In dan penanganan tiket.
6. **Maintenance Technician** — akses terbatas untuk work order dan perangkat yang ditugaskan.

Kebutuhan:
- Akun individual, bukan akun bersama sebagai pola normal.
- Login menggunakan username dan password.
- Backend wajib memeriksa role dan permission.
- Admin dapat menonaktifkan akun.
- Login berhasil dan gagal dicatat.
- Tindakan sensitif memerlukan otorisasi sesuai kebijakan.
- Penghapusan atau perubahan sewenang-wenang atas histori transaksi tidak diperbolehkan.
- Matriks permission final masih TBD.

## 4.5. Modul 05 — Pengelolaan Lokasi dan Gate

- Versi awal mendukung satu lokasi fisik.
- Satu lokasi dapat mempunyai satu atau lebih Gate In dan Gate Out.
- Gate memiliki ID/kode unik dan jenis `IN` atau `OUT`.
- Gate dapat ditambahkan, dikonfigurasi, diaktifkan, atau dinonaktifkan.
- Gate historis tidak dihapus permanen.
- Konfigurasi gate mencakup controller, workstation, sensor, kamera, printer, barrier, dan status perangkat.
- Setiap transaksi mencatat gate sumber masuk dan gate keluar.
- Gangguan satu gate tidak otomatis menghentikan gate lain jika layanan pusat tetap sehat.

## 4.6. Modul 06 — Tarif Parkir

### Kategori dan konfigurasi
- Kategori kendaraan dikelola Admin secara dinamis.
- Tarif dikonfigurasi per kategori.
- Mendukung progressive tariff:
  - Repeating Progressive.
  - Tiered Progressive.
- Admin menentukan interval dan nominal tarif.

### Grace period
Terdapat dua grace period independen:
1. Entry Grace Period.
2. Billing Grace Period.

Masing-masing dapat diaktifkan/nonaktifkan, memiliki durasi, dan aturan penerapan:
- hanya pada awal transaksi; atau
- berulang setiap blok 24 jam.

### Daily cap dan lifetime cap
- Daily cap dihitung per blok 24 jam sejak waktu masuk, bukan berdasarkan pergantian tanggal kalender.
- Lifetime parking cap membatasi total biaya sepanjang transaksi parkir.
- Jika lifetime cap tercapai, total biaya dibekukan sesuai aturan konfigurasi.

### Perhitungan blok 24 jam
Admin dapat menentukan:
- Progressive tariff di-reset setiap 24 jam; atau
- Progressive tariff diteruskan tanpa reset, sementara daily cap tetap berlaku per blok.

Untuk blok terakhir yang tidak penuh, Admin memilih:
- menghitung berdasarkan waktu/interval aktual; atau
- langsung mengenakan tarif awal blok penuh.

### Snapshot dan histori
- Snapshot tarif dibuat ketika transaksi masuk.
- Perubahan konfigurasi tidak mengubah tarif transaksi aktif.
- Perubahan konfigurasi diaudit.
- Konfigurasi yang direferensikan transaksi historis tidak dihapus.
- Formula matematis, pembulatan, dan test vector final ditetapkan pada spesifikasi teknis/pengujian.

## 4.7. Modul 07 — Membership

Jenis membership:
- Bulanan.
- Tahunan.
- Special membership.
- Pengunjung umum tanpa membership.

Kebutuhan:
- Registrasi dan perpanjangan dilakukan Admin.
- Tidak ada perpanjangan otomatis.
- Anggota dapat memiliki beberapa kendaraan.
- Setiap kendaraan didaftarkan berdasarkan nomor polisi.
- Satu anggota hanya boleh memiliki satu sesi parkir aktif yang menggunakan membership pada satu waktu, walaupun memiliki beberapa kendaraan.
- Identifikasi dapat menggunakan static QR, dynamic QR, RFID, ANPR opsional, atau input nomor polisi manual.
- Jika QR/RFID tidak tersedia atau gagal, kendaraan tetap dapat diproses sebagai pengunjung umum dengan tiket biasa; Cashier dapat mencari membership melalui nomor polisi.
- QR dikelola Admin; Admin memilih static/dynamic, masa berlaku, dan pencabutan.
- Dynamic QR diterbitkan ulang secara manual oleh Admin; tidak berotasi otomatis. Penerbitan ulang mencabut token lama.
- Jika membership kedaluwarsa ketika kendaraan masih parkir, tarif umum berlaku ketika kendaraan keluar.
- Tidak ada saldo/deposit member; pembayaran pendaftaran/perpanjangan merupakan penerimaan perusahaan melalui domain payment biasa.
- Penempatan QR pada tingkat anggota atau kendaraan masih TBD.

## 4.8. Modul 08 — Pembebasan Biaya dan Hak Khusus Kendaraan

Dua jenis pembebasan:
1. Hak bebas biaya untuk kendaraan terdaftar.
2. Pembebasan biaya satu kali untuk transaksi tertentu.

### Kendaraan terdaftar
- Admin mengelola pemilik/organisasi dan kendaraan.
- Satu pemilik/organisasi dapat mempunyai beberapa kendaraan.
- Setiap kendaraan memiliki hak independen.
- Hak dapat berlaku tanpa batas waktu atau memiliki masa berlaku.
- Admin dapat menangguhkan atau mencabut hak.
- Perubahan tidak berlaku surut pada transaksi historis.
- Identifikasi dapat menggunakan nomor polisi, QR, RFID, atau ANPR opsional.
- Jika identifikasi otomatis gagal, Cashier dapat mencari/memasukkan nomor polisi secara manual.
- Kegagalan identifikasi tidak otomatis memberikan hak bebas biaya.

### Pembebasan satu kali
- Cashier mengajukan dengan alasan.
- Supervisor menyetujui atau menolak.
- Admin memiliki kewenangan penuh sesuai permission.
- Hasil dan aktor persetujuan dicatat.

### Pengecualian darurat
- Role, batas, dan kondisi dikonfigurasi Admin.
- Proses darurat wajib mencatat aktor, alasan, kendaraan, transaksi, gate, waktu, bukti, dan hasil review.
- Supervisor/Admin melakukan review setelah kejadian.
- Ketentuan darurat tidak boleh menghapus transaksi atau catatan kewajiban biaya.

### Prioritas membership dan pembebasan biaya
- Jika keduanya berlaku, prioritas ditentukan Admin.
- Kedua status dapat tetap tercatat.
- Hanya satu kebijakan diterapkan dalam transaksi.
- Tidak boleh ada pembebasan/diskon ganda.
- Kebijakan yang diterapkan dicatat.
- Perubahan prioritas berlaku untuk transaksi baru; transaksi berjalan mempertahankan snapshot kebijakan.

### Pencatatan finansial
- Tarif normal dan nilai pembebasan tetap dicatat.
- Nilai pembebasan bukan pendapatan.
- Pendapatan aktual transaksi yang sepenuhnya bebas biaya adalah Rp0.
- Jika kendaraan yang berhak sudah terlanjur membayar, Cashier dapat mengajukan koreksi/refund; Supervisor memeriksa dan Admin memiliki kewenangan penuh.
- Refund dicatat sebagai peristiwa finansial terpisah dan ditautkan ke pembayaran asli.
- Metode refund dapat diatur Admin; status selesai hanya setelah pengembalian benar-benar diverifikasi.
- Proses refund tetap sederhana dan manual, bukan integrasi refund otomatis kompleks.

## 4.9. Modul 09 — Pembayaran

### Metode pembayaran
- Tunai wajib tersedia.
- Non-tunai opsional: QRIS, e-wallet, debit, kredit, dan EDC.
- Integrasi dapat melalui gateway/perangkat terintegrasi atau perangkat/aplikasi eksternal dengan konfirmasi Cashier.

### Verifikasi pembayaran
- Pembayaran wajib terverifikasi sebelum gate terbuka.
- Ketika internet terputus, pembayaran tunai tetap dapat dilakukan selama sistem lokal sehat.
- Pembayaran non-tunai hanya dapat dianggap berhasil jika perangkat/provider dapat memverifikasi secara independen.
- Status pembayaran yang tidak diketahui harus ditahan dan direkonsiliasi; gate tidak dibuka.
- Cashier memasukkan uang diterima; sistem menghitung kembalian.
- Pembayaran tunai tidak dapat diselesaikan jika uang diterima kurang dari tagihan.
- Pembatalan pembayaran tunduk pada status dan permission; tindakan tertentu membutuhkan Supervisor/Admin.
- Pembatalan/koreksi mencatat alasan, aktor, approver, waktu, transaksi, dan audit.
- Jika gate sudah terbuka, koreksi tidak boleh menghapus histori pembayaran.

### Pengembalian dana
- Proses refund berupa pencatatan koreksi/pengembalian manual yang terhubung ke pembayaran asli.
- Tidak membangun otomasi refund gateway pada versi awal.
- Pengembalian tidak boleh dinyatakan selesai sebelum settlement aktual diverifikasi.

### Shift kasir
- Cashier membuka shift sebelum bekerja dan memasukkan saldo kas awal.
- Transaksi ditautkan ke shift.
- Cashier menutup shift.
- Sistem menghitung kas yang seharusnya dan ringkasan metode pembayaran.
- Cashier menghitung uang fisik dan memasukkan kas aktual.
- Sistem menghitung selisih.
- Supervisor memeriksa hasil penutupan.
- Shift tidak boleh ditutup jika masih ada transaksi/pembayaran tidak aman atau belum direkonsiliasi.

### Pengeluaran operasional
Mendukung dua sumber dana:
- Kas Shift: mengurangi saldo kas shift.
- Kas Operasional Perusahaan: dicatat terpisah dan tidak mengurangi kas shift.

Keduanya masuk laporan dan audit.

## 4.10. Modul 10 — Laporan Keuangan dan Rekonsiliasi

Kelompok laporan:
1. Pendapatan.
2. Pembayaran.
3. Shift kasir.
4. Kas operasional.
5. Membership.
6. Pengeluaran.
7. Rekonsiliasi.
8. Aktivitas audit.

Filter periode:
- Harian.
- Mingguan.
- Bulanan.
- Tahunan.
- Rentang khusus.

Format:
- Dashboard.
- PDF.
- XLSX.
- CSV.

Akses:
- Super Admin: seluruh laporan.
- Admin: seluruh laporan operasional/keuangan sesuai permission.
- Supervisor: operasional, shift, dan rekonsiliasi.
- Cashier: transaksi dan shift sendiri.
- Operator: aktivitas Gate In dan tiket sesuai permission.

Rekonsiliasi meliputi:
- Shift.
- Pembayaran non-tunai.
- Membership.
- Kas operasional.

Supervisor memeriksa selisih; Admin menjadi otoritas persetujuan/penyelesaian akhir.

Status rekonsiliasi:
- `PENDING`
- `UNDER_REVIEW`
- `WAITING_APPROVAL`
- `APPROVED`
- `REJECTED`
- `RESOLVED`

## 4.11. Modul 11 — Dashboard dan Pemantauan

Dashboard Admin menampilkan:
- Kendaraan aktif.
- Jumlah kendaraan masuk/keluar hari ini.
- Pendapatan hari ini.
- Ringkasan pembayaran.
- Status gate.
- Status perangkat.
- Status shift kasir.
- Peringatan dan insiden.

Ketentuan:
- Monitoring real-time berjalan melalui LAN.
- Tidak ada kebutuhan notifikasi mobile khusus dalam versi awal.
- Alert mencakup printer, sensor, kamera, controller, gate, pembayaran, shift, rekonsiliasi, dan server.
- Notifikasi menyimpan ID, jenis event, gate/perangkat, waktu, prioritas, deskripsi, status, handler, dan waktu penyelesaian.
- Prioritas: `INFO`, `WARNING`, `ERROR`, `CRITICAL`.
- Status: `NEW`, `ACKNOWLEDGED`, `RESOLVED`.
- Acknowledge tidak sama dengan resolve.
- ERROR/CRITICAL tetap aktif sampai penyebab diperbaiki.
- Penyelesaian ERROR/CRITICAL memerlukan verifikasi Supervisor/Admin dan bukti/test yang sesuai.
- Alert aktif yang sama dideduplikasi; kejadian ulang setelah resolved menjadi insiden baru yang dapat ditautkan ke insiden sebelumnya.
- Admin mengatur ambang eskalasi dan penerima; alert critical wajib memiliki penerima berwenang.
- Analitik insiden mencakup frekuensi, downtime, MTTR, dan kejadian berulang.
- Tidak ada Device Health Score numerik.

## 4.12. Modul 12 — Pengelolaan Perangkat Keras

Admin dapat:
- Mendaftarkan perangkat.
- Memetakan perangkat ke gate.
- Mengonfigurasi dan mengaktifkan/menonaktifkan perangkat.
- Melihat status dan histori fault.
- Menjalankan pengujian perangkat.

Status perangkat:
- `ONLINE`
- `OFFLINE`
- `WARNING`
- `ERROR`
- `DISABLED`
- `UNKNOWN`

Aturan gate:
- Gate In otomatis terbuka hanya setelah tiket berhasil dicetak.
- Gate Out otomatis terbuka hanya setelah pembayaran terverifikasi atau pengecualian yang sah.
- Semua perintah buka/tutup dicatat beserta hasil berhasil/gagal.
- Pembukaan manual normal: Cashier dapat meminta, Supervisor/Admin menyetujui sebelum gate dibuka.
- Pembukaan darurat: Operator dapat menjalankan prosedur yang dikonfigurasi; Supervisor/Admin melakukan review setelah pemulihan.
- Semua pembukaan manual diaudit.
- Controller harus mempunyai keselamatan lokal; keselamatan barrier tidak boleh bergantung hanya pada aplikasi/server.

Integrasi perangkat bersifat modular:
- Controller: Ethernet/MQTT/Serial sesuai perangkat.
- Sensor: GPIO melalui controller.
- Printer: USB/LAN.
- Kamera: RTSP/HTTP.
- ANPR: SDK/API lokal.
- RFID: USB HID/SDK/Serial.

Kompatibilitas model dan protokol tertentu harus diuji; tidak boleh diasumsikan semua perangkat kompatibel.

## 4.13. Modul 13 — Keamanan dan Cadangan

### Keamanan
- Akun individual dan password.
- Password disimpan dalam bentuk hash yang aman.
- Session timeout.
- Rate limiting login.
- Deaktivasi akun dan pencabutan session.
- RBAC dan permission backend.
- Komunikasi kasir-server diamankan.
- Database dibatasi pada jaringan/layanan yang berwenang.
- Secret tidak disimpan sebagai plaintext.
- Validasi input, perlindungan SQL injection/XSS/CSRF.
- Idempotency untuk mencegah pemrosesan ulang yang tidak sah.
- Tidak ada penghapusan permanen transaksi melalui aplikasi normal.
- Koreksi dilakukan melalui proses beralasan dan diaudit.

### Cadangan
- Backup otomatis/terjadwal dan manual.
- Backup database serta file terkait dan konfigurasi yang diperlukan untuk pemulihan.
- Tujuan: Local Server dan media eksternal HDD/SSD atau NAS; cloud opsional di masa depan.
- Backup harian disimpan 30 hari.
- Backup bulanan disimpan 12 bulan.
- Backup penting dapat dipertahankan permanen.
- Backup dienkripsi dan integritasnya diverifikasi.
- Backup dilakukan sebelum perubahan besar.
- Restore membutuhkan permission dan konfirmasi.
- Sebelum overwrite, backup kondisi database saat ini jika memungkinkan.
- Restore dicatat: aktor, waktu, sumber, hasil.
- Setelah restore dilakukan pemeriksaan konsistensi transaksi, pembayaran, membership, shift, dan file.
- Mendukung pemulihan ke server pengganti.

Target:
- **RPO: maksimum 15 menit.**
- **RTO: maksimum 24 jam.**

Metode physical backup dan implementasi WAL/PITR final ditetapkan dalam spesifikasi teknis.

## 4.14. Modul 14 — Pengaturan Sistem

Pengaturan umum:
- Nama lokasi/perusahaan.
- Logo, alamat, telepon.
- Timezone.
- Format tanggal.
- Mata uang IDR.
- Bahasa Indonesia sebagai default.
- Format tiket dan nomor transaksi.

Pengaturan operasional:
- Jam operasional.
- Status buka/tutup.
- Kapasitas.
- Kategori kendaraan.
- Gate aktif.
- Aturan gate.
- Printer, kamera, ANPR, dan notifikasi.

Pengaturan jaringan/server:
- IP server.
- LAN.
- Database dan service.
- CPU/RAM/storage.
- Koneksi kasir dan controller.
- Integrasi cloud opsional.

Pengaturan integrasi:
- Payment gateway.
- EDC.
- ANPR.
- RFID.
- Printer.
- Kamera.
- MQTT.
- Cloud dan API.

Ketentuan:
- Integrasi opsional yang gagal tidak boleh menghentikan keseluruhan aplikasi jika fungsi inti masih dapat berjalan aman.
- Secret integrasi harus disimpan secara aman.
- Perubahan konfigurasi dicatat dengan nilai sebelum/sesudah, aktor, dan waktu.
- Perubahan tidak mengubah transaksi historis.

## 4.15. Modul 15 — Pengelolaan Data, Sesi, Pemulihan, dan Pemeliharaan

### Pengelolaan Data
Data meliputi:
- User dan permission.
- Kendaraan dan kategori.
- Transaksi dan tiket.
- Membership.
- Fee exemption.
- Pembayaran dan refund.
- Shift dan kas operasional.
- Tarif.
- Gate dan hardware.
- Notifikasi dan fault.
- Audit.
- Backup/recovery.

Pencarian/filter mencakup nomor tiket/barcode/transaksi, nomor polisi/kategori, member ID/nama/nomor polisi, payment ID/metode/status, cashier/shift, gate, hardware, audit actor/activity/date.

Retensi:
- Transaksi dan pembayaran permanen.
- Shift dan kas operasional permanen.
- Versi tarif dipertahankan.
- Audit permanen.
- Membership dan histori dipertahankan.
- Notifikasi dapat diarsipkan sesuai kebijakan.
- Histori konfigurasi dan fault hardware dipertahankan.
- Data historis tidak dihapus melalui operasi normal.

### Sesi
- Satu session aktif per user per komputer.
- Login pada komputer lain ditolak sampai logout/timeout, kecuali session lama dicabut Admin.
- Timeout default 10 menit.
- Peringatan pada menit ke-9 dengan tombol “Tetap Login”.
- Session timeout tidak boleh menghilangkan transaksi aktif.
- Saat transaksi aktif, timeout tidak mengganggu proses; setelah transaksi berada pada kondisi terminal/aman, idle timeout berlaku kembali.

### Batas waktu transaksi aktif
- Default 15 menit.
- Peringatan pada menit ke-14.
- Dapat dikonfigurasi Admin.
- Aksi setelah timeout dapat dikonfigurasi.
- Tidak boleh menghapus transaksi otomatis, menghilangkan pembayaran, atau membuka gate dari status tidak valid.

### Pemulihan setelah crash
- Sistem memulihkan transaksi aktif terakhir dan merekonsiliasi statusnya.
- Transaksi tidak konsisten masuk `RECOVERY_REVIEW`.
- Status pembayaran harus dipertahankan.
- Jika uang tunai diterima tetapi aplikasi crash sebelum konfirmasi, Cashier diminta mengonfirmasi kembali jumlah yang diterima; ketidaksesuaian masuk review.
- Jika PC crash saat gate terbuka, controller menyelesaikan siklus fisik secara mandiri dan mengirim hasil ketika koneksi pulih.
- Jika Hardware Service terputus, controller menyelesaikan perintah yang sudah diterima/divalidasi; perintah baru ditolak sampai koneksi pulih.
- Setelah Hardware Service restart, perangkat dan command direkonsiliasi; sistem tidak menganggap command berhasil tanpa konfirmasi.
- Service restart otomatis melalui service manager/OS.
- Setelah Local Server restart, layanan masuk `RECOVERY_MODE`, memeriksa database, transaksi, pembayaran, Hardware Service, controller, dan gate.
- Recovery otomatis berakhir jika pemeriksaan lolos; masalah yang tersisa ditangani pada komponen terkait dan tidak boleh memblokir komponen sehat tanpa alasan.

Status kesehatan sistem:
- `HEALTHY`
- `DEGRADED`
- `RECOVERY_MODE`
- `CRITICAL`

Perubahan status, penyebab, komponen, aktor, dan hasil recovery dicatat permanen.

### Notifikasi saat gangguan
- CRITICAL terlihat pada seluruh aplikasi.
- Alarm suara ditujukan untuk Admin/Supervisor, bukan Cashier.
- Alert dapat di-acknowledge/mute tetapi tidak dihapus.
- Jika PC Admin mati, alert tetap tersimpan lokal.
- Telegram/WhatsApp dapat menjadi integrasi opsional jika internet dan provider tersedia; provider masih TBD.
- Pengiriman, kegagalan, retry, dan acknowledgment dicatat.

### Pemeliharaan preventif
- Jadwal maintenance berkala.
- Checklist pemeriksaan.
- Reminder.
- Work order dan penugasan teknisi.
- Catatan pekerjaan dan komponen yang diganti.
- Planned downtime.
- Histori maintenance.
- Jadwal dapat berbasis kalender atau pemakaian.
- Teknisi memiliki akses terbatas ke work order/perangkat yang ditugaskan.
- Pemeriksaan rutin dapat ditutup teknisi.
- Perbaikan/penggantian komponen memerlukan verifikasi Supervisor.
- Gate diaktifkan kembali setelah uji keselamatan dan fungsi.
- Spare part dicatat sebagai komponen yang digunakan; tidak membangun inventory lengkap.
- Biaya maintenance mendukung kategori fleksibel, nominal, bukti, batas anggaran, dan approval bertingkat.
- Maintenance gate dapat dilakukan saat gate dinonaktifkan/diisolasi atau inspeksi ringan saat operasi jika aman.
- Registry aset perangkat mencakup nama/kode, brand/model/serial, gate, tanggal perolehan/instalasi, garansi, estimasi umur, vendor, serta histori perpindahan/penggantian.
- Tidak ada notifikasi otomatis kedaluwarsa garansi dan tidak ada repositori umum foto/dokumen perangkat; bukti work order tetap dapat dilampirkan.

# 5. Kebutuhan Non-Fungsional

## 5.1. Ketersediaan dan Ketahanan Operasional
- Operasional inti berjalan tanpa internet selama Local Server dan LAN sehat.
- Layanan backend/database berjalan sebagai service OS dan tidak bergantung pada GUI server.
- Perangkat yang sudah menerima perintah tervalidasi menyelesaikan siklus secara aman.
- Kegagalan periferal terisolasi sejauh memungkinkan.

## 5.2. Integritas Data
- Tidak boleh ada transaksi, tiket, pembayaran, refund, command, atau event ganda akibat retry.
- Gunakan idempotency key/unique identifier.
- Operasi terkait harus transaksional.
- Status yang tidak diketahui harus direkonsiliasi sebelum retry.
- Data historis dan audit dipertahankan.

## 5.3. Keamanan
- Backend wajib melakukan authorization.
- Password di-hash dengan algoritma yang sesuai.
- Komunikasi antar komponen diamankan sesuai kemampuan perangkat.
- Database tidak diakses langsung oleh aplikasi client.
- MQTT menggunakan autentikasi dan ACL.
- Device/Hardware Service memiliki identitas unik.
- Error response tidak membocorkan stack trace atau secret.
- Audit trail tidak dapat diubah melalui aplikasi normal.

## 5.4. Keselamatan
- Keselamatan barrier tidak boleh hanya bergantung pada Backend, LAN, atau aplikasi.
- Controller menjalankan interlock lokal.
- Gate tidak boleh membuka hanya karena command terkirim; hasil eksekusi harus dikonfirmasi.
- Gate In memerlukan tiket berhasil dicetak.
- Gate Out memerlukan pembayaran terverifikasi atau pengecualian sah.

## 5.5. Kinerja dan Kapasitas
Server awal yang menjadi acuan:
- CPU Intel Core i3 Gen 10.
- RAM 8 GB.
- Storage NVMe 512 GB.
- OS Windows 11 Pro 64-bit.

Upgrade RAM ke 16 GB direkomendasikan sebagai peningkatan pertama. RAM 32 GB bukan persyaratan awal.

Target numerik throughput/latency belum ditetapkan sebelum pengujian pada server aktual. Pengujian wajib mencakup concurrency gate/kasir, transaksi, laporan, backup, hardware, soak test, dan stress test.

## 5.6. Pemulihan
- RPO maksimum 15 menit.
- RTO maksimum 24 jam.
- Backup database dan file harus dapat dipulihkan.
- Recovery harus memeriksa konsistensi transaksi, tiket, pembayaran, membership, shift, file, dan perangkat.
- Pemulihan penuh ke server pengganti harus diuji.

## 5.7. Kemudahan Pemeliharaan dan Perluasan
- Modul bisnis terpisah secara logis dalam Modular Monolith.
- Penambahan gate/perangkat dilakukan secara modular.
- Hardware Abstraction Layer dan Hardware Service digunakan sesuai kebutuhan perangkat.
- Kompatibilitas hardware harus diuji pada model nyata.
- Perubahan aplikasi harus melalui backup, persetujuan Admin, pemeriksaan transaksi aktif, health check, dan prosedur rollback.

# 6. Aturan Bisnis Lintas Modul

1. Backend adalah otoritas tunggal untuk aturan bisnis dan otorisasi gate.
2. Controller mempunyai otoritas keselamatan fisik lokal, bukan otoritas bisnis.
3. Tidak ada tiket berhasil dicetak, tidak ada pembukaan Gate In otomatis.
4. Tidak ada pembayaran terverifikasi/pengecualian sah, tidak ada pembukaan Gate Out otomatis.
5. Internet outage sendiri tidak menghentikan core operation.
6. Gangguan layanan pusat wajib menghentikan transaksi baru.
7. Gangguan satu periferal tidak otomatis menghentikan gate lain yang sehat.
8. Semua retry atas operasi kritis harus idempotent.
9. Status command/perangkat yang tidak diketahui harus direkonsiliasi sebelum retry.
10. Snapshot tarif dan kebijakan transaksi tidak berubah karena konfigurasi baru.
11. Membership expiry dinilai pada waktu kendaraan keluar.
12. Satu anggota hanya boleh mempunyai satu sesi membership aktif pada satu waktu.
13. Membership dan fee exemption tidak boleh diterapkan ganda.
14. Nilai pembebasan biaya bukan pendapatan.
15. Refund merupakan peristiwa finansial terpisah dan tertaut ke pembayaran asli.
16. Shift tidak boleh ditutup jika transaksi/pembayaran masih tidak aman atau belum direkonsiliasi.
17. Tidak ada penghapusan permanen transaksi historis melalui aplikasi normal.
18. Tindakan sensitif dan perubahan konfigurasi diaudit.
19. Manual opening normal memerlukan persetujuan sebelum gate dibuka.
20. Emergency opening mengikuti prosedur dan wajib post-event review.
21. Acknowledge alert tidak sama dengan menyelesaikan insiden.
22. Gate/perangkat yang menjalani maintenance baru dapat diaktifkan kembali setelah verifikasi keselamatan/fungsi.
23. Keputusan yang masih TBD tidak boleh dianggap telah disetujui.

# 7. Kriteria Penerimaan Tingkat Produk

Produk dapat dipertimbangkan siap produksi setelah seluruh kelompok pengujian berikut lulus dan bukti tersedia:

## 7.1. Operasional
- Gate In mencetak tiket dengan kode unik dan tidak membuka gate sebelum keberhasilan cetak diverifikasi.
- Gate Out memvalidasi tiket, tarif, dan pembayaran.
- Barcode yang telah digunakan tidak dapat dipakai ulang.
- Kegagalan ANPR tidak menghilangkan jalur input manual.

## 7.2. Keuangan
- Perhitungan tarif menggunakan snapshot.
- Pembayaran tidak dapat digandakan oleh retry.
- Shift dan rekonsiliasi menghitung selisih secara konsisten.
- Refund tertaut ke pembayaran asli dan tidak selesai sebelum diverifikasi.

## 7.3. Keamanan dan Audit
- Role/permission diperiksa di Backend.
- Tindakan sensitif diaudit.
- Tidak ada penghapusan transaksi historis melalui aplikasi normal.
- Tidak ada unresolved critical security vulnerability yang belum diterima risikonya secara formal.

## 7.4. Perangkat Keras dan Keselamatan
- Interlock keselamatan controller diuji secara fisik.
- Gate tidak terbuka tanpa otorisasi Backend.
- Command yang tidak diketahui direkonsiliasi sebelum retry.
- Kegagalan perangkat satu gate tidak merusak operasi gate lain yang sehat.

## 7.5. Pemulihan
- Backup dan restore database serta file berhasil diuji.
- RPO ≤15 menit dan RTO ≤24 jam dibuktikan melalui pengujian.
- Tidak ada transaksi/pembayaran ganda setelah crash atau restart.
- Recovery mode memeriksa konsistensi sebelum operasi normal dilanjutkan.

## 7.6. Dokumentasi dan Persetujuan Risiko
- Hasil pengujian terdokumentasi.
- Risiko yang belum diselesaikan dicatat.
- Risiko produksi yang belum selesai harus disetujui secara formal oleh pihak berwenang.

# 8. Daftar Keputusan Terbuka / TBD

Item berikut belum dianggap sebagai keputusan final dan harus diselesaikan pada dokumen desain atau implementasi yang relevan:

## 8.1. Tarif
- Formula matematis final repeating dan tiered progressive.
- Aturan pembulatan dan satuan interval.
- Urutan penerapan entry grace, billing grace, progressive, dan cap.
- Detail perhitungan ketika transaksi melewati beberapa blok 24 jam.
- Test vector tarif.

## 8.2. Membership dan Pembebasan Biaya
- Penempatan QR pada tingkat anggota atau kendaraan.
- Detail protokol/format RFID.
- Batas dan kondisi pengecualian darurat.
- Detail bukti untuk review pengecualian darurat.

## 8.3. Pembayaran dan Keuangan
- Detail integrasi payment gateway/EDC yang benar-benar digunakan.
- Prosedur verifikasi non-tunai per provider.
- Detail otorisasi pembatalan pembayaran.
- Detail metode dan bukti refund manual.
- Format rekonsiliasi final.

## 8.4. Perangkat Keras
- Model printer dan metode konfirmasi fisik hasil cetak.
- Model controller dan firmware.
- Model sensor, barrier, dan wiring.
- Model kamera dan protokol.
- Kebijakan ketika kamera Gate Out gagal.
- Model ANPR/RFID dan integrasi.
- Detail timeout/retry dan rekonsiliasi perangkat.

## 8.5. Keamanan dan Akses
- Matriks permission final.
- Password policy.
- Masa berlaku access token dan refresh token.
- Penyimpanan token desktop.
- Penerapan mTLS/certificate.
- Rate limit final.
- Mekanisme pemulihan Super Admin.
- Kebijakan approval per tindakan sensitif.

## 8.6. Cadangan, Pemantauan, dan Operasi
- Tool physical backup PostgreSQL.
- Implementasi WAL archiving/PITR.
- Retensi dan rotasi application log.
- Threshold CPU/RAM/storage.
- Ambang eskalasi notifikasi.
- Provider Telegram/WhatsApp jika digunakan.
- Jadwal uji restore.
- Kapasitas media backup eksternal.

## 8.7. Kinerja dan Penerapan (deployment)
- Target latency dan throughput berdasarkan hasil load test.
- Batas concurrency operasional yang tervalidasi.
- Versi .NET LTS yang dipilih saat implementasi.
- Strategi installer, update, dan rollback final.
- Pengujian pada hardware server aktual.

# 9. Tata Kelola Baseline dan Perubahan

1. `PRD.md v1.0` merupakan baseline kebutuhan produk yang telah disetujui.
2. Scope, kebutuhan, aturan bisnis, dan keputusan yang telah dikunci tidak boleh diubah secara sepihak.
3. Perubahan terhadap baseline harus dijelaskan dampaknya dan mendapat persetujuan eksplisit pengguna.
4. Item TBD tetap terbuka sampai diputuskan.
5. Dokumen teknis berikutnya harus konsisten dengan PRD.
6. Jika ditemukan konflik antardokumen, konflik dicatat dan diajukan untuk keputusan; tidak boleh diam-diam mengubah baseline.
7. Implementasi kode dilakukan setelah dokumen desain dan keputusan yang diperlukan disetujui.

---

## Status Dokumen

**PRD.md v1.0 — APPROVED / BASELINE LOCKED**

Dokumen ini merepresentasikan baseline kebutuhan D’FIXER PARKING yang telah disetujui. Rekonstruksi ini mempertahankan keputusan yang tersedia dalam konteks proyek dan menandai area yang belum memiliki keputusan final sebagai TBD.


---

# Addendum Konsolidasi — CHANGE-001 (Disetujui 29 November 2026)

Perubahan ini berlaku sebagai perubahan ruang lingkup yang telah disetujui dan harus diterapkan pada seluruh dokumen konsolidasi:

- Hapus fitur saldo/deposit member.
- Tidak ada akun saldo member, top-up, debit saldo, ledger saldo, balance adjustment, maupun refund/koreksi deposit.
- Membership bulanan/tahunan tetap ada.
- Pendaftaran dan perpanjangan membership dikelola Admin.
- QR/RFID, banyak kendaraan per member, dan satu sesi parkir aktif per member lintas kendaraan tetap dipertahankan.
- Expiry membership diperiksa saat Gate Out.
- Jika membership kedaluwarsa saat kendaraan masih parkir, tarif publik berlaku sesuai aturan baseline.

**Catatan audit:** Bagian lama pada naskah rekonstruksi yang masih menyebut saldo/deposit harus dianggap superseded oleh addendum ini. Naskah baseline asli tetap diarsipkan; addendum ini tidak mengubah keputusan lain.
