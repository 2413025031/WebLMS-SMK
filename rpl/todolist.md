# SIMP Web - Todo List

> **Sistem Informasi Manajemen Pembelajaran Berbasis Web**
> SMA/SMK — Admin, Guru, Siswa
> Design System: **Academic Precision** (#1A73E8 primary, Inter font, Material Symbols)

---

## Legend

| Status | Arti |
|--------|------|
| ⬜ **TODO** | Belum dikerjakan |
| 🔵 **IN PROGRESS** | Sedang dikerjakan |
| ✅ **DONE** | Selesai |
| ❌ **CANCELLED** | Dibatalkan |

---

## Fase 0: Inisialisasi Proyek

- [x] ✅ Buat dokumen rancangan `rancangan/rancangan-simp-web.md`
- [x] ✅ Setup MCP servers global (sequential-thinking, context7, superpowers)
- [x] ✅ Baca semua 14 UI/UX screen mockups
- [x] ✅ Baca Academic Precision design system (`DESIGN.md`)
- [x] ✅ Buat `todolist.md` untuk tracking progres
- [x] ✅ Buat struktur folder proyek `simp-web/` di `D:\rpl\code\`

---

## Fase 1: Database & Konfigurasi

- [x] ✅ Buat `sql/simp_web.sql` (8 tabel: users, kelas, kelas_siswa, materi, tugas, pengumpulan_tugas, absensi, absensi_detail + seed admin)
- [x] ✅ Buat `config/database.php` (koneksi PDO)
- [x] ✅ Buat `config/app.php` (konstanta: BASE_URL, ROLE_, upload path, file types, size limit)

---

## Fase 2: Entry Point & Auth

- [x] ✅ Buat `index.php` (redirect ke dashboard sesuai role, atau login)
- [x] ✅ Buat `auth/login.php` (form login + proses auth + session)
- [x] ✅ Buat `auth/logout.php` (destroy session & redirect)

---

## Fase 3: Layout & Navigasi (Includes)

- [x] ✅ Buat `includes/header.php` (navbar + session check + head HTML + Tailwind config + flex wrapper)
- [x] ✅ Buat `includes/sidebar.php` (navigasi per role, active state, profile card, logout, mobile drawer)
- [x] ✅ Buat `includes/footer.php` (closing tags, bottom nav mobile, JS toggle sidebar, date formatter)
- [x] ✅ Buat `includes/colors.json` (Academic Precision color tokens)

---

## Fase 4: Halaman Admin (4 halaman)

- [x] ✅ `pages/admin/dashboard.php` — Statistik real-time (guru, siswa, kelas, materi) + aktivitas terbaru + quick actions
- [x] ✅ `pages/admin/kelola_kelas.php` — CRUD kelas (card grid) + assign wali kelas + assign siswa (checkbox) + modal
- [x] ✅ `pages/admin/kelola_pengguna.php` — CRUD akun + tab Guru/Siswa + search filter + modal tambah/edit
- [x] ✅ `pages/admin/laporan.php` — Filter kelas + rekap nilai (avg/max/min) + rekap absensi (progress bar)

---

## Fase 5: Halaman Guru (6 halaman)

- [x] ✅ `pages/guru/dashboard.php` — Menu cepat, tugas aktif, notifikasi kumpul tugas
- [x] ✅ `pages/guru/upload_materi.php` — Upload file + daftar materi (edit/hapus)
- [x] ✅ `pages/guru/kelola_tugas.php` — Buat/edit/hapus tugas + deadline
- [x] ✅ `pages/guru/input_nilai.php` — Pilih tugas, input nilai per siswa
- [x] ✅ `pages/guru/absensi.php` — Pilih kelas & tanggal, toggle status (Hadir/Izin/Sakit/Alfa)
- [x] ✅ `pages/guru/laporan.php` — Rekap nilai & absensi per kelas + grafik

---

## Fase 6: Halaman Siswa (4 halaman)

- [x] ✅ `pages/siswa/dashboard.php` — Materi terbaru, tugas aktif, nilai terkini
- [x] ✅ `pages/siswa/lihat_materi.php` — Daftar materi + download
- [x] ✅ `pages/siswa/kumpul_tugas.php` — Upload jawaban, validasi deadline
- [x] ✅ `pages/siswa/lihat_nilai.php` — Tabel nilai & status pengumpulan

---

## Fase 7: Assets

- [x] ✅ `assets/css/style.css` — Custom styling (shadows, skeleton, line-clamp, animations, scrollbar, print, reduced motion)
- [x] ✅ `assets/js/main.js` — Fungsi global JS (SIMP namespace: sidebar, modal, file input, toast, auto-dismiss, date format, fetch wrapper)
- [x] ✅ Link CSS di `includes/header.php` (setelah inline style)
- [x] ✅ Link JS di `includes/footer.php` (sebelum inline script)

---

## Fase 8: Design System Integration (Academic Precision) ✅

- [x] ✅ Terapkan token warna: primary `#005bbf`, surface `#f8f9fd`, error `#ba1a1a`, dll — via `includes/colors.json` (49 token, terorganisir per kelompok)
- [x] ✅ Terapkan tipografi: Inter (body 14px/16px), label-sm (12px), headline (20px) — Tailwind config, konsisten semua halaman
- [x] ✅ Terapkan spacing: 8px grid, container max 1440px, sidebar 256px — Tailwind config
- [x] ✅ Terapkan elevation: soft shadow `0 2px 8px rgba(0,0,0,0.08)`, hover `0 4px 12px` — `style.css` (duplikasi di header.php dihapus)
- [x] ✅ Terapkan rounded: `sm=2px`, `DEFAULT=4px` (button/input), `md=6px`, `lg=8px` (card), `xl=12px`, `full=9999px` (pill/avatar) — Tailwind config + 14 halaman
- [x] ✅ Terapkan navigasi: sidebar vertikal, icon 24px + body-md, active indicator 4px bar — `sidebar.php`
- [x] ✅ Terapkan icon: Material Symbols Outlined — CDN + konsisten di semua halaman

---

## Fase 9: Testing & Validasi ✅

- [x] ✅ Test login (valid credentials, invalid email, wrong password)
- [x] ✅ Test role-based access (admin/guru/siswa page restrictions)
- [x] ✅ Test CRUD kelas (tambah, edit, hapus, assign siswa)
- [x] ✅ Test CRUD akun (tambah guru, tambah siswa, edit, reset password)
- [x] ✅ Test upload materi (validasi tipe file, ukuran, download)
- [x] ✅ Test kelola tugas (buat, edit, hapus, deadline)
- [x] ✅ Test kumpul tugas (upload file, replace file, validasi deadline)
- [x] ✅ Test input nilai (status berubah, tampil di siswa)
- [x] ✅ Test absensi (buat sesi, toggle status, edit sesi existing)
- [x] ✅ Test laporan (filter kelas, periode, tampil data)
- [x] ✅ Test logout (session destroyed, redirect)

> **Bugs fixed during Fase 9:** (1) Variable shadowing `$password` di `database.php` → login gagal; (2) Role-based access control di 14 halaman; (3) CSRF protection di 13 form + 8 handler; (4) Direktori upload writability check; (5) `catatan_guru` di schema SQL; (6) `debug_post.php` dihapus. Semua sudah diverifikasi via HTTP test.

---

## Fase 10: Finalisasi

- [ ] ⬜ Review semua halaman vs UI mockup (14 screens)
- [ ] ⬜ Cek keamanan: prepared statement semua query, role check tiap halaman
- [ ] ⬜ Cek konsistensi design system di semua halaman
- [ ] ⬜ Update `todolist.md` — tandai semua selesai
