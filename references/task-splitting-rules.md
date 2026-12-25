# Aturan Audit Kesiapan PRD & Pemecahan Task Atomik

Dokumen ini menjadi acuan internal skill `prd-to-task` agar setiap pemecahan PRD bersifat ketat, konsisten, dan hemat token untuk proyek perangkat lunak apa pun.

## 1. Daftar Periksa Kesiapan PRD (Wajib Lolos Semua)

Periksa seluruh dokumen PRD sebelum menulis satu pun file task:

- [ ] **Keberadaan & substansi:** dokumen PRD benar-benar ada, tidak kosong, dan berisi tujuan + ruang lingkup + kebutuhan fungsional yang konkret.
- [ ] **Status final / tidak ada item terbuka:** tidak terdapat `TBD`, `TBC`, `TODO`, `WIP`, `Draft`, `???`, *open questions* tanpa jawaban, atau kalimat seperti *"perlu dikonfirmasi"*, *"belum diputuskan"*, atau *"akan dipilih nanti"* pada keputusan yang memengaruhi desain/task inti.
  - *Pengecualian kecil:* catatan detail implementasi mikro yang memang sengaja ditunda ke milestone spesifik **dan** tidak memblokir fondasi/struktur task boleh dicatat dalam task terkait — **bukan** keputusan produk, platform, lisensi, arsitektur, keamanan, atau cakupan utama yang masih menggantung.
- [ ] **Konsistensi internal:** tidak ada dua bagian yang saling bertentangan (mis. tabel keputusan vs rincian teknis, cakupan vs non-tujuan, atau PRD vs `features.md`).
- [ ] **Batasan jelas:** ada pemisahan tegas antara fitur yang masuk cakupan dan *non-goals / out-of-scope*.
- [ ] **Strategi verifikasi ada:** terdapat kriteria selesai, target pengujian, atau indikator keberhasilan yang bisa dipakai menyusun `Kriteria Selesai` tiap task.

Jika **satu saja** item di atas gagal, **tolak pembuatan task**, laporkan temuan secara spesifik (kutip bagian/barisnya), dan minta konfirmasi/perbaikan PRD terlebih dahulu.

## 2. Target Ukuran Task Atomik

Buat setiap file task sekecil dan sefokus mungkin agar:
- Dapat diimplementasikan dalam satu sesi/PR kecil tanpa kehilangan konteks.
- Mudah diverifikasi sendiri melalui `Kriteria Selesai` yang spesifik.
- Tidak menumpuk terlalu banyak perubahan atau menghabiskan banyak token sekaligus.

Panduan ideal per task:
- **1 tujuan utama** yang bisa dijelaskan dalam 1–2 kalimat.
- **2–6 item checklist** di `Ruang Lingkup` (bukan 15 item campuran).
- **1–3 kriteria selesai** yang jelas dan dapat diverifikasi.
- **1 lapisan utama** (atau satu *vertical slice* sangat sempit bila keduanya kecil dan tidak bisa dipisah).
- **Ringkas:** umumnya ±1–2,5 KB teks markdown padat tanpa penjelasan bertele-tele.

## 3. Tanda Task Terlalu Besar (Wajib Dipecah)

Segera pecah sebuah kandidat task menjadi 2+ file task berurutan apabila salah satu kondisi berikut terpenuhi:

1. **Mencampur beberapa lapisan sekaligus:** mis. mendefinisikan model data + layer OS/database/API + halaman UI + integration test dalam 1 task.
   - *Pecah menjadi:* model/schema → akses platform/data → logika bisnis → integrasi UI → uji integrasi.
2. **Menangani lebih dari 1–2 fitur/layar/endpoint independen:** mis. "buat semua dialog CRUD" atau "buat seluruh REST API auth & billing".
   - *Pecah menjadi:* 1 layar/dialog kecil (atau maksimal 2 dialog yang berbagi pola sangat tipis) per task.
3. **Menyatukan logika inti dan kasus gagal/pemulihan kompleks:** mis. "mesin sinkronisasi + journal + crash recovery + uji simulasi kill".
   - *Pecah menjadi:* format journal → eksekutor inti → fixup/pemulihan → uji gangguan & UI resume.
4. **Checklist membengkak (> 7 langkah teknis berbeda)** atau butuh banyak keputusan/alat berbeda untuk memverifikasi.
5. **Menyatukan implementasi + matriks pengujian sistem/VM/hardware + dokumentasi rilis.**
   - *Pecah menjadi:* implementasi → uji otomatis unit/integrasi → uji sistem/manual → dokumentasi & rilis.

## 4. Urutan & Penomoran

- Gunakan awalan 3 digit berurutan: `001-<slug>.md`, `002-<slug>.md`, ... (jika > 999 task, gunakan 4 digit).
- Slug huruf kecil, angka, dan tanda hubung (`-`), deskriptif dan singkat (2–6 kata).
- Pastikan **urutan eksekusi = urutan dependensi**: setiap ID pada kolom `Dependensi` harus memiliki nomor urut lebih kecil dari task tersebut.
- Contoh alur urutan umum lintas jenis proyek:
  1. **Fondasi:** setup workspace/repo, CI/lint/audit, konfigurasi/runtime, logging, error/reporting, theme/shell awal.
  2. **Model & Kontrak Data:** tipe inti, validasi, aturan bisnis murni (tanpa I/O) + unit test.
  3. **Akses Data / Platform / API:** wrapper I/O, storage, integrasi eksternal, atau read-only query.
  4. **Fitur Inti (per irisan kecil):** pisahkan engine/service, pengujian, dan integrasi UI/endpoint.
  5. **Edge Cases, Keamanan & Pemulihan:** error states, retry/resume, backup/rollback, audit izin.
  6. **Integrasi Sistem & Uji E2E:** matriks pengujian menyeluruh, simulasi kegagalan.
  7. **Polishing & Rilis:** i18n/aksesibilitas/performa, dokumentasi pengguna, packaging/checksum/review keamanan.
