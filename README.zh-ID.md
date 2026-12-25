<div align="center">

<h1>prd-to-task</h1>

<p><strong>Pecah PRD yang sudah final menjadi task implementasi kecil dan hemat token.</strong></p>

<p>Agent Skill dengan gate kesiapan PRD yang ketat untuk menghasilkan file berurutan <code>docs/tasks/&lt;order&gt;-&lt;task-name&gt;.md</code> pada proyek perangkat lunak apa pun.</p>

<p>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-7c3aed?style=flat-square" alt="Lisensi MIT" /></a>
  <a href="./SKILL.md"><img src="https://img.shields.io/badge/format-Agent%20Skill-9230f6?style=flat-square" alt="Agent Skill" /></a>
  <a href="#prasyarat"><img src="https://img.shields.io/badge/requires-Finalized%20PRD-f59e0b?style=flat-square" alt="Membutuhkan PRD final" /></a>
  <a href="#ruang-lingkup-dan-batasan"><img src="https://img.shields.io/badge/output-docs%2Ftasks%2F-0f766e?style=flat-square" alt="Output docs/tasks/" /></a>
</p>

<p>
  <sub><a href="./README.md">English</a> · <strong>Bahasa Indonesia</strong></sub>
</p>

</div>

---

`prd-to-task` mengubah Product Requirements Document (PRD) yang sudah final (beserta `features.md` atau referensi desain bila tersedia) menjadi file-file task kecil, fokus, dan atomik di dalam `docs/tasks/`. Skill ini bersifat umum untuk berbagai jenis proyek—desktop, web, mobile, CLI, maupun backend—serta sudah menyertakan template dan aturan pemecahan internal tanpa dependensi eksternal.

## Prasyarat

> [!IMPORTANT]
> **PRD harus sudah final dan jelas sebelum satu pun file task dibuat.**

- Sebutkan path PRD secara eksplisit (misalnya `@docs/PRD.md`) atau sediakan file umum seperti `docs/PRD.md`, `PRD.md`, atau `docs/prd.md`.
- Dokumen pendukung opsional seperti `docs/features.md`, referensi desain UI, atau daftar aset akan ikut dibaca bila tersedia.
- Jika PRD tidak ada, kosong, tidak konsisten, atau masih memuat penanda belum final (`TBD`, `TBC`, `TODO`, `WIP`, `Draft`, `???`, pertanyaan terbuka, atau keputusan yang perlu dikonfirmasi), skill ini **menolak membuat `docs/tasks/`**, menampilkan setiap item yang belum jelas beserta bagian/barisnya, lalu meminta user menyelesaikannya terlebih dahulu.

## Hasil yang Dibuat

Setiap task disimpan sebagai satu file terpisah di `docs/tasks/<order-number>-<task-name>.md` (awalan 3 digit nol di depan, huruf kecil kebab-case, contoh: `001-prepare-workspace.md`) mengikuti template [`resources/task-template.md`](./resources/task-template.md):

| Bagian | Fungsi |
| --- | --- |
| **Tabel metadata** | `ID`, `Milestone`, `Prioritas`, `Dependensi`, `Acuan PRD`, serta `Acuan Features` dan `Acuan Desain` (opsional) |
| **Tujuan** | 1–2 kalimat yang merangkum hasil tunggal task |
| **Ruang Lingkup** | Checklist ringkas (umumnya 2–6 item konkret) untuk satu unit kerja atomik |
| **Di Luar Lingkup** | Pekerjaan berdekatan yang sengaja dipisah agar konteks tetap hemat token |
| **Kriteria Selesai** | Kondisi terukur dan dapat diverifikasi (test, lint, build, inspeksi visual) |
| **Catatan Teknis** | Detail yang berakar langsung dari PRD (API, default, batasan keamanan, edge case) |

## Mulai Cepat

### Opsi 1 — Instalasi per proyek (workspace)

```bash
npx skills add anggavb/prd-to-task
```

### Opsi 2 — Instalasi global

```bash
npx skills add anggavb/prd-to-task -g
```

Mulai ulang atau refresh sesi agen bila diperlukan agar skill yang baru dipasang terdeteksi.

## Cara Penggunaan

```text
Gunakan prd-to-task untuk memecah @docs/PRD.md dan @docs/features.md menjadi task-task kecil di docs/tasks/.
```

```text
Cek apakah @docs/PRD.md sudah final lalu pecah menjadi task atomik di dalam docs/tasks/.
```

File task ditulis berurutan (`001-...md`, `002-...md`, ...) di dalam `docs/tasks/` tanpa file indeks tambahan kecuali diminta secara eksplisit.

## Cara Kerja

1. **Gate kesiapan** — Menemukan PRD (dan referensi pendukung) lalu menolak eksekusi bila PRD tidak ada, kosong, bertentangan, atau masih menyisakan pertanyaan terbuka.
2. **Muat referensi bawaan** — Membaca [`resources/task-template.md`](./resources/task-template.md) dan [`references/task-splitting-rules.md`](./references/task-splitting-rules.md).
3. **Inventaris kebutuhan** — Mengambil kebutuhan fungsional, non-fungsional, arsitektur, keamanan, UI/aset, pengujian, serta milestone.
4. **Pemecahan atomik** — Mengurutkan pekerjaan dari fondasi hingga rilis sambil memecah setiap task yang mencampur lapisan, fitur, atau terlalu besar untuk satu sesi.
5. **Tulis file task** — Menghasilkan satu file Markdown per task di `docs/tasks/001-<slug>.md`, `docs/tasks/002-<slug>.md`, dan seterusnya.
6. **Validasi dan ringkas** — Memastikan penamaan (`^\d{3}-[a-z0-9-]+\.md$`), urutan nomor tanpa celah, arah dependensi valid, dan cakupan penuh sebelum mengirim ringkasan milestone.

## Ruang Lingkup dan Batasan

| Diperbolehkan | Tidak diperbolehkan |
| --- | --- |
| Membaca PRD, `features.md`, catatan desain, dan daftar aset | Mengubah PRD sumber, `features.md`, atau kode aplikasi |
| Membuat `docs/tasks/<order>-<slug>.md` setelah lolos gate PRD | Membuat task sebagian saat PRD masih memiliki item terbuka |
| Memecah task besar menjadi beberapa task kecil berurutan | Mengarang fitur, dependensi, nilai default, atau requirement di luar PRD |
| Merangkum milestone dan hasil validasi pada balasan akhir | Langsung mulai mengimplementasikan task yang baru dibuat |

## Struktur Repositori

```text
prd-to-task/
├── SKILL.md                           # Manifest skill, aturan gate, dan alur kerja
├── references/
│   └── task-splitting-rules.md        # Audit kesiapan PRD dan aturan pemecahan atomik
├── resources/
│   └── task-template.md               # Template standar file task
├── README.md                          # Dokumentasi Bahasa Inggris (utama)
├── README.zh-ID.md                    # Dokumentasi Bahasa Indonesia
├── CODE_OF_CONDUCT.md                 # Kode etik komunitas
├── CONTRIBUTING.md                    # Panduan kontribusi
├── SECURITY.md                        # Kebijakan keamanan dan pelaporan kerentanan
└── LICENSE                            # Lisensi MIT
```

## Checklist Validasi

- Setiap nama file cocok pola `^\d{3}-[a-z0-9-]+\.md$` tanpa celah nomor, duplikat, atau file kosong.
- Kolom `Dependensi` hanya merujuk task bernomor lebih kecil (tanpa dependensi melingkar).
- Semua requirement dalam cakupan PRD terpetakan ke minimal satu task; item *out-of-scope* tetap di luar task.
- Tidak ada placeholder `<...>` yang tertinggal dan tidak ada file di luar `docs/tasks/` yang diubah.

## Dukungan dan Kontribusi

[Laporkan bug atau ajukan saran](https://github.com/anggavb/prd-to-task/issues) · [Panduan kontribusi](./CONTRIBUTING.md) · [Kode etik](./CODE_OF_CONDUCT.md) · [Kebijakan keamanan](./SECURITY.md)

## Lisensi

`prd-to-task` menggunakan [lisensi MIT](./LICENSE).
