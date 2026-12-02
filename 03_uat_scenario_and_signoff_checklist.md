# Skenario User Acceptance Testing (UAT) & Lembar Sign-off - Edutopia Nexus

- **Dokumen ID:** `UAT-EDU-2026-01`
- **Proyek:** Aplikasi Kolaborasi Belajar *Edutopia Nexus* (Laravel 10, Vue.js 3, Inertia.js, MySQL 3NF)
- **Disusun oleh:** Yesyurun Nitaneel Rasi, S.Kom. (BA/SA & QA Tester)
- **Kejujuran Status:** Dokumen ini adalah **templat & matriks skenario UAT siap pakai** yang diturunkan langsung dari kebutuhan bisnis (*BRS* & `70` skenario *Black-Box Alpha Testing* terverifikasi lokal pada Bab 4 Skripsi). Kolom persetujuan (*Sign-off*) disediakan kosong sebagai format standar penerimaan pemangku kepentingan (*bukan* klaim tanda tangan produksi live).

---

## 1. Tujuan UAT & Pemetaan Pemangku Kepentingan

Berbeda dengan *Black-Box Testing* teknis per tombol, **UAT** memvalidasi apakah **alur bisnis ujung-ke-ujung (*End-to-End*)** benar-benar menjawab masalah operasional pengguna (rendahnya partisipasi diskusi 120 siswa SMA ~15% aktif, keterlacakan presensi ruang belajar, dan akuntabilitas poin *Edu-Coin*).

| Peran Reviewer UAT | Fokus Validasi Bisnis | Modul Terkait |
| :--- | :--- | :--- |
| **Koordinator Akademik (Business Owner)** | Kesesuaian kebijakan belajar, transparansi royalti & poin, kemudahan rekap laporan siswa. | `M10`, `M16`, `M18`, `M20`, `M22` |
| **Guru / Mentor (Operational User)** | Kemudahan manajemen kelas, buka/tutup sesi kolaborasi, presensi, dan persetujuan konten. | `M11`–`M19` |
| **Siswa Perwakilan (End User)** | Kecepatan *onboarding*, kemudahan scan QR/PIN masuk ruang, transaksi *Edu-Coin*, dan *Dispute*. | `M01`–`M09` |
| **Admin Sistem (IT/Ops Owner)** | Keamanan provisioning/suspend akun Guru, ekspor mutasi koin, dan parameter makro sistem. | `M20`–`M22` |

---

## 2. Matriks `12` Skenario UAT End-to-End (`UAT-01` – `UAT-12`)

| UAT ID | Referensi BRS / TC | Alur Bisnis End-to-End | Langkah Pengujian Ringkas oleh Pengguna | Kriteria Penerimaan (*Acceptance Criteria*) | Hasil UAT *(Pass/Fail)* |
| :-: | :-: | :--- | :--- | :--- | :---: |
| **`UAT-01`** | `TC-001`–`005` | **Onboarding & Proteksi Akses Pertama Kali** | Login akun siswa baru (`is_first_login = true`), uji akun *suspended*, dan uji salah kata sandi. | Siswa baru diarahkan ke alur pengenalan/ganti sandi; akun *suspended* ditolak dengan pesan jelas. | `[ ] Pass  [ ] Fail` |
| **`UAT-02`** | `TC-006`–`007` | **Keterbacaan Dashboard Siswa** | Siswa membuka Beranda setelah login dan memeriksa saldo *Edu-Coin*, progres *Quest*, serta jadwal. | Seluruh angka saldo, progres, dan notifikasi tampil dinamis sesuai basis data tanpa galat. | `[ ] Pass  [ ] Fail` |
| **`UAT-03`** | `TC-008`–`020` | **Masuk Ruang Kolaborasi via O2O Smart Scanner (QR/PIN)** | Guru membuka sesi pada salah satu dari 6 ruang belajar; siswa memindai QR atau input PIN sesi. | Siswa tercatat masuk ruang yang tepat; PIN/QR kadaluarsa atau tidak valid ditolak otomatis. | `[ ] Pass  [ ] Fail` |
| **`UAT-04`** | `TC-008`–`020` | **Alur Diskusi, Poin *penahanan saldo sementara*, & Penyelesaian *Dispute*** | Siswa membuka topik/bounty diskusi, terjadi sengketa jawaban, lalu mengajukan laporan di *Dispute Center*. | Saldo *Edu-Coin* tertahan rapi di *penahanan saldo sementara* hingga keputusan peninjauan selesai; tidak terjadi pemotongan ganda. | `[ ] Pass  [ ] Fail` |
| **`UAT-05`** | `TC-021`–`024` | **Penyelesaian Misi & Kuis Harian (*Quest*)** | Siswa menyelesaikan kuis/misi harian lalu mengklaim hadiah poin. | Status misi berubah menjadi selesai, saldo *Edu-Coin* bertambah tepat sesuai aturan, dan klaim ulang dicegah. | `[ ] Pass  [ ] Fail` |
| **`UAT-06`** | `TC-025`–`032` | **Unggah & Akses Catatan di *Library* + Royalti** | Siswa mengunggah catatan belajar (menunggu moderasi) lalu siswa lain membuka/membeli catatan yang disetujui. | Catatan baru masuk antrean persetujuan Guru; saat dibeli, royalti tercatat otomatis sesuai tarif makro. | `[ ] Pass  [ ] Fail` |
| **`UAT-07`** | `TC-033`–`038` | **Penukaran Hadiah (*Reward Center*) & Riwayat *Transaction EDC*** | Siswa menukarkan *Edu-Coin* dengan hadiah, lalu mengecek mutasi di *Transaction EDC* dan peringkat di *Leaderboard*. | Saldo berkurang akurat, transaksi muncul kronologis di riwayat EDC, dan saldo kurang ditolak sistem. | `[ ] Pass  [ ] Fail` |
| **`UAT-08`** | `TC-041`–`047` | **Siaran Pengumuman & Pengelolaan Kelas/Siswa oleh Guru** | Guru mengirim *broadcast* jadwal kelas, menambah/mengubah data kelas, dan mengelola daftar siswa. | Notifikasi broadcast diterima siswa target; perubahan keanggotaan kelas tersimpan konsisten. | `[ ] Pass  [ ] Fail` |
| **`UAT-09`** | `TC-048`–`053` | **Sesi Kolaborasi & Rekap Presensi Siswa** | Guru memantau sesi kolaborasi aktif lalu memverifikasi daftar hadir siswa pada modul Presensi. | Kehadiran siswa dari scan QR/PIN sinkron dengan tabel presensi tanpa duplikasi baris. | `[ ] Pass  [ ] Fail` |
| **`UAT-10`** | `TC-054`–`061` | **Moderasi *Approval Center* & *Student Monitoring*** | Guru menyetujui/menolak catatan perpustakaan atau klaim di *Approval Center*, lalu meninjau progres siswa. | Keputusan setuju/tolak langsung memperbarui status di sisi siswa beserta alasan penolakan. | `[ ] Pass  [ ] Fail` |
| **`UAT-11`** | `TC-062`–`065` | **Pembuatan Laporan Siswa (*Reports*) & Ekspor Mutasi Admin** | Guru mengunduh laporan keaktifan siswa; Admin mengekspor rekapitulasi mutasi koin sekolah. | Berkas laporan/ekspor berhasil dibuat dengan total mutasi cocok 100% terhadap tampilan layar. | `[ ] Pass  [ ] Fail` |
| **`UAT-12`** | `TC-068`–`070` | **Tata Kelola Akun Guru & Tarif Royalti Makro Admin** | Admin membuat akun Guru baru, menguji fitur *ban/unban*, dan mengubah persentase royalti global. | Akun Guru baru dapat login, akun *banned* diblokir seketika, dan perubahan tarif berlaku pada transaksi baru. | `[ ] Pass  [ ] Fail` |

---

## 3. Daftar Periksa Kesiapan Penerimaan (*UAT Acceptance Checklist*)

- [ ] Seluruh **`12/12` skenario UAT** (`UAT-01`–`UAT-12`) telah dijalankan langsung oleh perwakilan pengguna.
- [ ] **`0` cacat kategori *Critical / High*** berstatus terbuka (*Open*).
- [ ] Seluruh cacat *Medium / Low* (jika ada) telah dicatat dalam *Defect Log* beserta kesepakatan tanggal perbaikan.
- [ ] Dokumen panduan pengguna (*Manual Book* `69` halaman) mudah dipahami oleh Guru & Koordinator Akademik.
- [ ] Pemisahan hak akses antar peran (*Siswa*, *Guru*, *Admin*) terkonfirmasi aman tanpa kebocoran data lintas peran.

---

## 4. Lembar Persetujuan Resmi (*UAT Sign-off Form*)

> **Keputusan Akhir UAT:** `[ ] DITERIMA PENUH (Approved)` · `[ ] DITERIMA DENGAN CATATAN MINOR (Conditional)` · `[ ] DITOLAK / PERLU PERBAIKAN (Rejected)`

| Peran | Nama | Tanggal | Status Keputusan | Tanda Tangan |
| :--- | :--- | :---: | :---: | :---: |
| **QA / System Analyst** | Yesyurun Nitaneel Rasi, S.Kom. | `____ / ____ / 2026` | Siap UAT | `________________` |
| **Koordinator Akademik (Business Owner)** | *(Diisi saat UAT resmi)* | `____ / ____ / 2026` | `[ ] Setuju  [ ] Revisi` | `________________` |
| **Perwakilan Guru (Operational User)** | *(Diisi saat UAT resmi)* | `____ / ____ / 2026` | `[ ] Setuju  [ ] Revisi` | `________________` |
| **Admin Sistem (IT/Ops)** | *(Diisi saat UAT resmi)* | `____ / ____ / 2026` | `[ ] Setuju  [ ] Revisi` | `________________` |
