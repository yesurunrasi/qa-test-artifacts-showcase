# Test Plan - Aplikasi Kolaborasi Belajar "Edutopia Nexus"

- **Dokumen ID:** `TP-EDU-2026-01`
- **Versi:** `1.0` (Selaras dengan Bab 4 Naskah Skripsi Edutopia Nexus, 2026)
- **Disusun oleh:** Yesyurun Nitaneel Rasi, S.Kom.
- **Status Pengujian:** Alpha Testing (Local Server) - `70/70` Skenario Unik Lulus

---

## 1. Tujuan Pengujian (*Test Objectives*)

Memastikan seluruh fitur fungsional utama pada aplikasi **Edutopia Nexus** berjalan sesuai *Business Requirement Statement (BRS)* hasil wawancara kebutuhan dengan Koordinator Akademik Bimbel Edutopia, sebelum sistem diserahkan untuk evaluasi penerimaan pengguna (*User Acceptance Testing / UAT*).

## 2. Ruang Lingkup (*Scope*)

### Termasuk dalam Lingkup (*In-Scope*)
1. **Modul Siswa (`M01`–`M09` - `40` skenario):** Autentikasi (valid, salah sandi, kosong, *first login*, *suspended*), Beranda Siswa, Ruang Kolaborasi (6 ruang QR/PIN, diskusi, *Dispute Center*), *Quest* (misi & kuis harian), *Library* (catatan pelajaran), *Leaderboard*, *Reward Center*, *Transaction EDC*, dan Profil Siswa.
2. **Modul Guru (`M10`–`M19` - `25` skenario unik):** Dashboard & *Broadcast* pengumuman, Kelola Siswa, Kelola Kelas, Sesi Kolaborasi Guru, Presensi Siswa, *Approval Center*, *Student Monitoring*, *Reports*, dan *Settings* Guru.
3. **Modul Admin (`M20`–`M22` - `5` skenario):** *Dashboard & Analytics* (termasuk ekspor mutasi koin), *User Management* (provisioning & ban/unban akun Guru), dan *System Settings* (tarif royalti global perpustakaan).

### Di Luar Lingkup (*Out-of-Scope* - Keterbatasan Jujur)
- Uji beban/kinerja skala besar (*Load/Stress Testing* dengan JMeter/k6 pada server produksi).
- Uji penetrasi otomatis (*Penetration Testing*) pada infrastruktur cloud publik.
- Pengujian lintas-perangkat mobile native (aplikasi berupa web responsif berbasis browser).

## 3. Strategi & Teknik Pengujian (*Test Approach*)

| Jenis Pengujian | Teknik yang Diterapkan | Bukti Artefak |
| :--- | :--- | :--- |
| **Functional Black-Box Testing** | *Positive Path* (alur normal) & *Negative Path* (input kosong, kredensial salah, akun *suspended*, saldo/izin tidak memadai). | [`02_blackbox_test_cases_70.csv`](02_blackbox_test_cases_70.csv) |
| **Role-Based Access Validation** | Verifikasi pemisahan hak akses antar 3 peran (*Siswa*, *Guru*, *Admin*) melalui *Laravel Sanctum* & *middleware* rute. | `TC-001`–`TC-005`, `TC-068`–`TC-069` |
| **Data Integrity & Ledger Check** | Validasi skema relasional **MySQL 3NF** (15 entitas inti / 28 migrasi) serta ketertiban mutasi *Edu-Coin penahanan saldo sementara*. | `TC-006`–`TC-038`, `TC-067` |
| **User Acceptance Testing (UAT)** | Validasi skenario bisnis *End-to-End* berdasarkan daftar kebutuhan pemangku kepentingan (*BRS*). | [`03_uat_scenario_and_signoff_checklist.md`](03_uat_scenario_and_signoff_checklist.md) |

## 4. Lingkungan Pengujian (*Test Environment*)

- **Runtime Lokal:** Laragon (Apache/Nginx lokal), PHP `8.1+`, Laravel `10`, Vue.js `3`, Inertia.js, Tailwind CSS.
- **Basis Data:** MySQL (skema ternormalisasi 3NF, data uji sintetis bebas data pribadi siswa asli).
- **Browser Uji:** Google Chrome versi desktop terbaru.
- **Manajemen Versi & Artefak:** Git & GitHub (`github.com/yesurunrasi/edutopia-nexus`).

## 5. Kriteria Masuk & Keluar (*Entry & Exit Criteria*)

- **Entry Criteria:**
  1. Seluruh migrasi basis data (`28` migrasi) dan *seeder* akun uji 3 peran berjalan tanpa galat.
  2. Seluruh layar utama (`40` layar web) dapat diakses tanpa *HTTP 500*.
  3. Daftar skenario *Black-Box* telah dipetakan ke dokumen *BRS* & *Use Case*.
- **Exit Criteria (Alpha Local):**
  1. `100%` skenario kritis (*Critical/High*) pada autentikasi, ruang kolaborasi QR/PIN, mutasi *Edu-Coin*, dan persetujuan Guru telah dieksekusi dan lulus.
  2. `0` cacat berstatus *Blocker/Critical* yang belum teratasi pada alur utama.
  3. Dokumentasi hasil uji (`70` skenario) dan *Manual Book* (`69` halaman) tersedia untuk tahap UAT.

## 6. Klasifikasi Tingkat Keparahan (*Severity*) & Prioritas (*Priority*)

| Level | Definisi *Severity* (Dampak Teknis) | Definisi *Priority* (Urgensi Perbaikan) |
| :--- | :--- | :--- |
| **Critical / P1** | Sistem lumpuh (*crash*), celah autentikasi/otorisasi lintas peran, atau selisih/korupsi saldo *Edu-Coin penahanan saldo sementara*. | Harus diperbaiki segera sebelum rilis/UAT dilanjutkan. |
| **High / P2** | Fitur utama (scan QR/PIN, *Approval Center*, ekspor laporan) gagal tanpa jalan pintas (*workaround*). | Wajib diperbaiki dalam iterasi/sprint berjalan. |
| **Medium / P3** | Fitur berfungsi namun validasi pesan galat kurang jelas atau ada anomali tampilan minor dengan *workaround*. | Dijadwalkan pada siklus perbaikan berikutnya. |
| **Low / P4** | Kesalahan ketik (*typo*), perataan visual kecil, atau saran peningkatan kenyamanan (*usability*). | Diperbaiki bila waktu rilis memungkinkan. |
