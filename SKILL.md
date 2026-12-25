---
name: prd-to-task
description: >-
  Breaks down a finalized, clear PRD (and optional features.md or design
  references) into atomic, token-friendly implementation task files saved under
  docs/tasks/<order-number>-<task-name>.md (e.g., 001-prepare-workspace.md).
  Splits any broad task into smaller sequential tasks automatically. Refuses
  to generate tasks if the PRD is missing, incomplete, inconsistent, or still
  has unresolved open questions or pending confirmations. Use when the user
  asks to break a PRD or features spec into small implementation tasks or
  docs/tasks files.
---

# PRD to Task

Skill ini memecah dokumen PRD yang **sudah final dan jelas** (beserta `features.md` atau referensi desain bila tersedia) menjadi file task-task **sekecil mungkin** di `docs/tasks/<order-number>-<task-name>.md` (contoh: `001-prepare-workspace.md`). Dirancang umum dan *self-contained* untuk proyek apa pun (desktop, web, mobile, CLI, atau backend).

## Referensi & Template Bawaan

Semua aturan dan template sudah tersimpan di dalam skill ini (tidak membutuhkan referensi eksternal):

- Template file task wajib: [task-template.md](./resources/task-template.md)
- Panduan pemecahan atomik & audit kesiapan PRD: [task-splitting-rules.md](./references/task-splitting-rules.md)

## Prasyarat Wajib & Gate Kesiapan PRD

Sebelum membuat folder `docs/tasks/` atau menulis file task apa pun, **wajib lolos seluruh pemeriksaan berikut**:

1. **Temukan PRD sumber:** cek referensi eksplisit dari user (`@file`, path, atau teks spesifikasi). Jika tidak disebut, cari kandidat umum seperti `docs/PRD.md`, `PRD.md`, `docs/prd.md`, atau dokumen spesifikasi setara.
   - Cek juga referensi pelengkap bila ada (`docs/features.md`, file desain UI, daftar aset `public/` / `assets/`).
   - Jika ada lebih dari satu kandidat PRD yang ambigu, tanyakan dulu kepada user.
2. **Tolak jika PRD tidak ada atau kosong:**
   - **Berhenti.** Jangan membuat `docs/tasks/` atau mengarang task dari nama folder, kode, atau riwayat git.
   - Balas user bahwa skill `prd-to-task` membutuhkan dokumen PRD final terlebih dahulu.
3. **Audit kejelasan & kelengkapan PRD** (pakai daftar periksa di [task-splitting-rules.md](./references/task-splitting-rules.md)):
   - Apakah ada penanda belum final: `TBD`, `TBC`, `TODO`, `WIP`, `Draft`, `???`, `belum diputuskan`, `perlu konfirmasi`, `open questions` yang masih terbuka?
   - Apakah ada keputusan inti yang bertentangan (mis. dua platform/framework/arsitektur berbeda tanpa keputusan akhir) atau bagian penting yang belum jelas (cakupan/non-tujuan, kebutuhan fungsional utama, target platform/runtime, aturan keamanan/data utama, kriteria selesai)?
   - Apakah `features.md` (bila ada) bertentangan dengan PRD?
4. **Jika PRD belum final, tidak sesuai, masih perlu konfirmasi, atau memiliki pertanyaan terbuka:**
   - **Tolak pembuatan task.** Jangan membuat `docs/tasks/` atau file task sebagian.
   - Sampaikan daftar konkret setiap item yang belum jelas/bertentangan/perlu konfirmasi beserta lokasi bagian/barisnya.
   - Minta user menyelesaikan dan mengonfirmasi PRD terlebih dahulu sebelum menjalankan ulang `prd-to-task`.

## Aturan Ukuran Task (Wajib Sekecil Mungkin)

Tujuan utama pemecahan ini adalah agar **setiap task mudah dikerjakan satu per satu dan tidak menumpuk menghabiskan banyak token konteks**.

- Satu file task = **satu unit kerja atomik** yang memiliki satu tujuan jelas, dependensi eksplisit, dan kriteria selesai yang bisa diverifikasi sendiri.
- **Wajib pecah** menjadi beberapa file task berurutan jika sebuah kandidat task melampaui batas wajar (lihat pemicu lengkap di [task-splitting-rules.md](./references/task-splitting-rules.md)), misalnya:
  - Mencampur lebih dari 1 lapisan berbeda (mis. schema data + backend/OS layer + GUI penuh sekaligus).
  - Menyatukan beberapa layar/dialog besar atau lebih dari 1 fitur utama dalam satu task.
  - Ruang lingkup memerlukan terlalu banyak checklist besar atau estimasi perubahan sangat luas.
- Lebih baik menghasilkan banyak task kecil yang rapi daripada sedikit task gemuk.

## Batasan Ketat

- **Dilarang** mengubah PRD sumber, `features.md`, atau kode aplikasi.
- **Dilarang** mengarang fitur, teknologi, crate/package, nilai default, atau requirement yang tidak tertulis/tersirat jelas di PRD/referensi.
- **Dilarang** memulai implementasi task saat menjalankan skill ini.
- Ikuti bahasa PRD/permintaan user untuk isi task (nama file tetap huruf kecil kebab-case dengan awalan nomor urut 3 digit, contoh `001-prepare-workspace.md`).

## Langkah Kerja

1. **Jalankan gate prasyarat & audit kesiapan PRD** dari awal hingga akhir (jangan hanya membaca bagian ringkasan). Jika gagal gate, **tolak dan berhenti**.
2. **Baca referensi bawaan:** [task-template.md](./resources/task-template.md) dan [task-splitting-rules.md](./references/task-splitting-rules.md).
3. **Inventaris semua requirement** dari PRD (kebutuhan fungsional, non-fungsional, arsitektur, keamanan, UI/aset, pengujian, rilis/milestone) dan `features.md`/referensi desain bila ada.
4. **Rancang daftar task berurutan** mengikuti urutan milestone & dependensi (`001`, `002`, ...):
   - Urutkan fondasi terlebih dahulu (setup repo/workspace, CI, konfigurasi/utilitas inti, domain model).
   - Terapkan uji ukuran dari [task-splitting-rules.md](./references/task-splitting-rules.md) pada setiap kandidat task; pecah setiap task yang terlihat besar sebelum mulai menulis file.
   - Pastikan tidak ada dependensi melingkar (*circular*) dan tidak ada requirement PRD yang terlewat.
5. **Tulis setiap task** sebagai satu file terpisah di `docs/tasks/<order-number>-<task-name>.md` (3 digit nol di depan: `001-...md`, `002-...md`, ...) mengikuti pola [task-template.md](./resources/task-template.md).
   - Jangan gabungkan semua task ke dalam satu file besar.
   - Jangan menaruh index ekstra di `docs/tasks/` kecuali diminta user (ringkasan cukup diberikan di balasan akhir).
6. **Validasi hasil di `docs/tasks/`:**
   - [ ] Semua file cocok pola `^\d{3}-[a-z0-9-]+\.md$`.
   - [ ] Nomor urut berurutan tanpa celah atau duplikat, dan tidak ada file kosong.
   - [ ] Setiap task kecil, fokus, memiliki dependensi valid (hanya merujuk nomor lebih kecil), dan kriteria selesai yang dapat diuji.
   - [ ] Seluruh requirement PRD/features yang ada di cakupan terpetakan ke minimal satu task (dan *out-of-scope* tetap di luar task).
   - [ ] Tidak ada placeholder `<...>` yang tertinggal dan tidak ada file di luar `docs/tasks/` yang diubah.
7. **Kirim ringkasan singkat ke user:** total file task, tabel ringkas per milestone/kelompok (rentang nomor, jumlah, fokus utama), tautan ke folder `docs/tasks/` dan task pertama (`001-...md`), serta hasil verifikasi penamaan. Jangan lanjut mengerjakan task kecuali diminta.
