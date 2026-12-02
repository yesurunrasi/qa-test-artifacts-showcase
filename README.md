# QA Test Case, Bug Report & UAT Sign-off Showcase - Edutopia Nexus

- **Penulis:** Yesyurun Nitaneel Rasi, S.Kom. (S1 Sistem Informasi - Universitas Bunda Mulia, IPK `3,45/4,00`)
- **Konteks Proyek:** Dokumentasi terstruktur *Software Quality Assurance (SQA)*, *Black-Box Testing*, *Bug Reporting*, dan *User Acceptance Testing (UAT)* berdasarkan proyek tugas akhir **Edutopia Nexus** (`github.com/yesurunrasi/edutopia-nexus`, PHP/Laravel 10, Vue.js 3, Inertia.js, MySQL 3NF) serta landasan kerangka pengujian dari MK *Software Quality Assurance* (Nilai **A**).
- **Kejujuran Lingkup (`Scope Integrity`):** Seluruh eksekusi `70/70` skenario *Black-Box* dilakukan pada tahap **Alpha Testing di lingkungan local server (`Laragon`)**, bukan uji beban produksi. Lembar *UAT Sign-off* dan contoh *Bug Report* di repositori ini disusun sebagai **templat & artefak dokumentasi standar industri** yang dipetakan langsung ke kebutuhan pemangku kepentingan (*Koordinator Akademik*, *Guru*, *Siswa*, *Admin*).

---

## Struktur Artefak Repositori

| Berkas | Deskripsi & Fungsi | Target Peran |
| :--- | :--- | :--- |
| [`01_test_plan_edutopia_nexus.md`](01_test_plan_edutopia_nexus.md) | Rencana Pengujian (*Test Plan*) terstruktur mengikuti alur STLC: ruang lingkup, lingkungan uji, peran pengguna, kriteria *Entry/Exit*, risiko, dan keterbatasan. | QA Manual, BA/SA |
| [`02_blackbox_test_cases_summary.md`](02_blackbox_test_cases_summary.md) | Ringkasan & tabel lengkap **`70` skenario unik *Black-Box Alpha Testing*** (`TC-001`–`TC-070`) hasil ekstraksi & deduplikasi dari `22` tabel pengujian (`72` baris asli) Bab 4 Skripsi. | QA Manual, Test Analyst |
| [`02_blackbox_test_cases_70.csv`](02_blackbox_test_cases_70.csv) | Data mentah `70` skenario uji format CSV UTF-8 siap impor ke Excel, Google Sheets, atau pelacak isu. | QA Manual, Ops |
| [`03_uat_scenario_and_signoff_checklist.md`](03_uat_scenario_and_signoff_checklist.md) | **`12` Skenario UAT (*User Acceptance Testing*)** berbasis alur bisnis ujung-ke-ujung (*End-to-End*) + Daftar Periksa Penerimaan & Lembar *UAT Sign-off*. | QA Manual, Business/Solution Analyst |
| [`UAT_Signoff_Checklist_Edutopia_Nexus.pdf`](UAT_Signoff_Checklist_Edutopia_Nexus.pdf) | Versi **PDF 1 halaman ringkas** dari Lembar Skenario & *UAT Sign-off Checklist* siap demo saat wawancara teknis. | Wawancara QA / BA / SA |
| [`04_bug_report_examples_and_template.md`](04_bug_report_examples_and_template.md) | Templat laporan cacat (*Bug Report*) standar Trello/GitHub Issues + `4` contoh dokumentasi skenario batas (*edge cases*) berlabel tegas non-produksi. | QA Manual, Developer Collaboration |

---

## Ringkasan Cakupan Pengujian (`Edutopia Nexus`)

- **Peran Pengguna Diuji:** `3` peran utama - **Siswa (`40` skenario)**, **Guru (`25` skenario)**, dan **Admin (`5` skenario)**.
- **Alur Kritis yang Divalidasi:**
  1. Autentikasi, *first-login onboarding*, dan proteksi akun ditangguhkan (*suspended*).
  2. Ruang Kolaborasi *O2O Smart Scanner* (6 ruang berbasis QR/PIN) & pencatatan presensi.
  3. Transaksi *Edu-Coin* (validasi saldo agar bebas transaksi ganda), *Bounty/Quest*, *Reward Center*, dan *Dispute Center*.
  4. Alur persetujuan Guru (*Approval Center*), pemantauan siswa (*Student Monitoring*), pelaporan (*Reports*), dan pengaturan royalti makro Admin.
- **Keterkaitan dengan API Testing:** Untuk pengujian endpoint REST API menggunakan **Postman**, lihat pula repositori [`athena-enterprise-soa-api`](https://github.com/yesurunrasi/athena-enterprise-soa-api) (`11` endpoint Python Flask) dan dokumentasi studi kasus di Portofolio PDF.
