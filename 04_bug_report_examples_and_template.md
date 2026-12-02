# Templat & Contoh Dokumentasi Bug Report - Edutopia Nexus

- **Tujuan:** Menunjukkan standar pelaporan cacat (*Defect Reporting*) yang ringkas, terukur, mudah direproduksi oleh tim developer, serta siap dipindahkan ke **Jira**, **Trello**, atau **GitHub Issues**.
- **Catatan Kejujuran Penting:** Pada pengujian *Alpha* lokal akhir di Skripsi *Edutopia Nexus*, `70/70` skenario fungsional lulus. Oleh karena itu, 4 contoh di bawah diberi label tegas **`[CONTOH TEMPLAT DOKUMENTASI - SKENARIO BATAS / EDGE CASE NON-PRODUKSI]`** untuk mendemonstrasikan format penulisan *Bug Report* yang tepat bagi rekruter QA tanpa mengarang insiden produksi.

---

## 1. Templat Baku Bug Report (Siap Jira / Trello / GitHub Issues)

```markdown
### [BUG-XXX] <Judul Singkat: Modul - Perilaku Salah - Kondisi Pemicu>
- **Modul / Fitur:** <Nama Modul, mis. M03 Ruang Collaboration>
- **Lingkungan (Environment):** <OS, Browser, Versi App, Local/Staging/Prod>
- **Peran Akun Uji:** <Siswa / Guru / Admin>
- **Severity / Priority:** <Critical|High|Medium|Low> / <P1|P2|P3|P4>
- **Referensi Test Case / UAT:** <TC-XXX / UAT-XX>
- **Prasyarat (Preconditions):** <Kondisi data awal sebelum pengujian>

**Langkah Reproduksi (Steps to Reproduce):**
1. ...
2. ...
3. ...

**Hasil yang Diharapkan (Expected Result):**
...

**Hasil Aktual (Actual Result):**
...

**Bukti (Evidence):** <Screenshot / Network HTTP Status / Console Log / Query SQL>
**Dugaan Akar Masalah / Catatan Teknis:** <Opsional - temuan HTTP/DB>
```

---

## 2. Empat Contoh Dokumentasi Bug Report (`[CONTOH TEMPLAT - BUKAN BUG PRODUKSI]`)

### `[BUG-REF-01]` Transaction EDC - Pengurangan Saldo Ganda Saat Klik Cepat Tombol Klaim Reward *(Contoh Templat)*
- **Modul / Fitur:** `M07 Reward Center` & `M08 Transaction EDC` (`wallet_transactions`)
- **Lingkungan:** Local Laragon, Chrome Desktop, Laravel 10 + MySQL 3NF
- **Peran Akun Uji:** Siswa (`student_demo@example.com`, saldo awal `500` Edu-Coin)
- **Severity / Priority:** **Critical** / **P1** *(menyangkut konsistensi saldo poin)*
- **Referensi:** `TC-035`, `UAT-07`
- **Prasyarat:** Akun siswa memiliki saldo `500` Edu-Coin; item hadiah bernilai `400` Edu-Coin tersedia.
- **Langkah Reproduksi:**
  1. Login sebagai Siswa dan buka halaman **Reward Center**.
  2. Pilih hadiah bernilai `400` Edu-Coin.
  3. Klik tombol **"Tukar Sekarang"** dua kali secara sangat cepat (`< 200 ms`) sebelum respons selesai.
- **Hasil yang Diharapkan:** Hanya `1` permintaan diproses berkat validasi transaksi atomik di server dan penonaktifan tombol saat proses kirim; saldo akhir `100` Edu-Coin.
- **Hasil Aktual *(Skenario Simulasi Uji)*:** Dua baris penukaran sempat terbentuk bersamaan sehingga saldo menjadi `-300` Edu-Coin.
- **Bukti & Rekomendasi Mitigasi:** Cek `POST /rewards/redeem` di Chrome DevTools Network (2 request paralel) + verifikasi blok transaksi database pada tabel saldo serta *idempotency/loading state* di komponen Vue.js.

---

### `[BUG-REF-02]` Ruang Collaboration - PIN Sesi Kadaluarsa Masih Menampilkan Pesan Galat Generik 500 *(Contoh Templat)*
- **Modul / Fitur:** `M03 Ruang Collaboration` (*O2O Smart Scanner* 6 Ruang QR/PIN)
- **Lingkungan:** Local Laragon, Chrome Desktop
- **Peran Akun Uji:** Siswa
- **Severity / Priority:** **High** / **P2**
- **Referensi:** `TC-010`, `UAT-03`
- **Prasyarat:** Sesi ruang kolaborasi telah ditutup oleh Guru (`status = closed`).
- **Langkah Reproduksi:**
  1. Login sebagai Siswa dan buka **Ruang Collaboration**.
  2. Masukkan kode PIN dari sesi yang sudah ditutup Guru.
  3. Klik tombol **"Gabung Sesi"**.
- **Hasil yang Diharapkan:** Sistem menampilkan pesan validasi ramah pengguna (`HTTP 422`): *"Sesi kolaborasi sudah berakhir atau PIN tidak berlaku."*
- **Hasil Aktual *(Skenario Simulasi Uji)*:** Halaman mengembalikan *HTTP 500 Internal Server Error* karena objek sesi bernilai `null`.
- **Bukti & Rekomendasi Mitigasi:** Tangani `null check` pada controller sesi sebelum membaca properti ruangan dan kembalikan pesan validasi Inertia terstruktur.

---

### `[BUG-REF-03]` User Management - Akun Siswa Mencoba Mengakses URL Rute Admin Secara Langsung *(Contoh Templat)*
- **Modul / Fitur:** `M21 User Management` (Otorisasi RBAC)
- **Lingkungan:** Local Laragon, Chrome Desktop
- **Peran Akun Uji:** Siswa terautentikasi
- **Severity / Priority:** **Critical** / **P1** *(keamanan kontrol akses)*
- **Referensi:** `TC-001`, `TC-068`, `UAT-12`
- **Prasyarat:** Siswa dalam keadaan login aktif di browser.
- **Langkah Reproduksi:**
  1. Login menggunakan akun peran **Siswa**.
  2. Ketik langsung URL manajemen akun Admin (mis. `/admin/users`) pada *address bar* browser.
  3. Tekan `Enter`.
- **Hasil yang Diharapkan:** *Middleware* otorisasi menolak akses dengan status **`HTTP 403 Forbidden`** atau mengarahkan kembali ke dashboard Siswa tanpa memaparkan data Guru/Admin.
- **Hasil Aktual *(Skenario Simulasi Uji)*:** Rute tidak terlindungi *role middleware* sehingga daftar akun Guru tampil di sisi klien.
- **Bukti & Rekomendasi Mitigasi:** Pastikan grup rute `/admin/*` dilindungi `middleware(['auth', 'role:admin'])` di `routes/web.php` dan diuji ulang dengan *negative test case* di setiap peran.

---

### `[BUG-REF-04]` System Settings - Input Persentase Tarif Royalti Negatif atau Melebihi 100% *(Contoh Templat)*
- **Modul / Fitur:** `M22 System Settings` (Pengaturan Makro)
- **Lingkungan:** Local Laragon, Chrome Desktop
- **Peran Akun Uji:** Admin
- **Severity / Priority:** **Medium** / **P3** *(Boundary Value Analysis)*
- **Referensi:** `TC-070`, `UAT-12`
- **Prasyarat:** Admin membuka halaman **System Settings**.
- **Langkah Reproduksi:**
  1. Ubah kolom **"Persentase Tarif Royalti Global (%)"** menjadi `-10` atau `150`.
  2. Klik tombol **"Simpan Pengaturan"**.
- **Hasil yang Diharapkan:** Validasi *client-side* dan *server-side* (`numeric|min:0|max:100`) menolak penyimpanan dan menampilkan pesan batas nilai `0–100%`.
- **Hasil Aktual *(Skenario Simulasi Uji)*:** Nilai `-10` tersimpan ke basis data dan menyebabkan kalkulasi royalti bernilai minus.
- **Bukti & Rekomendasi Mitigasi:** Terapkan aturan validasi Laravel `required|numeric|between:0,100` dan uji nilai batas (*Boundary Value Analysis*: `-1, 0, 50, 100, 101`).
