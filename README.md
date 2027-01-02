# Project Guidelines

Kumpulan pedoman umum untuk membantu merencanakan, mengembangkan, memverifikasi,
mendokumentasikan, dan memelihara proyek perangkat lunak.

Repository ini bersifat publik dan dikembangkan sebagai referensi yang dapat
digunakan lintas proyek. Pedoman di dalamnya bukan aturan mutlak: setiap proyek
dapat memilih tingkat penerapan dan mencatat penyimpangan yang beralasan.

## Isi repository

| Lokasi | Isi |
|---|---|
| `guidelines/repository-management/` | Aturan pengelolaan dan tata kelola repository ini |
| `guidelines/software-development/` | Coding and Git Guidelines serta Software and Tool Versioning Guidelines |
| `guidelines/ui-ux-design/` | Prinsip universal dan standar desain UI/UX |
| `guidelines/native-desktop/` | Pedoman implementasi teknis aplikasi desktop native lintas platform |
| `guidelines/ai-development/` | Pedoman pengembangan AI Skills dan workflow berbantuan AI |

## Mulai menggunakan

1. Baca [Repository Governance Guidelines](guidelines/repository-management/REPOSITORY-GOVERNANCE-GUIDELINES.md)
   untuk memahami struktur, penamaan, versi, dan kebijakan kontribusi.
2. Baca [Coding and Git Guidelines](guidelines/software-development/CODING-AND-GIT-GUIDELINES.md).
3. Untuk memilih dan mengelola versi aplikasi, tool, API, library, serta format data,
   gunakan [Software and Tool Versioning Guidelines](guidelines/software-development/SOFTWARE-AND-TOOL-VERSIONING-GUIDELINES.md) sebagai acuan versioning lintas proyek. Dokumen versi 0.1.0 berstatus aktif — baseline awal.
4. Untuk perancangan antarmuka, gunakan [UI/UX Design Guidelines](guidelines/ui-ux-design/UI-UX-DESIGN-GUIDELINES.md)
   sebagai acuan prinsip universal.
5. Untuk implementasi aplikasi desktop native, gunakan [Native Desktop Implementation Guidelines](guidelines/native-desktop/NATIVE-DESKTOP-IMPLEMENTATION-GUIDELINES.md) sebagai acuan teknis lintas platform (Windows, macOS, dan Linux). Dokumen versi 0.1.0 berstatus aktif — baseline awal.
6. Untuk merancang dan mengembangkan AI Skills, gunakan [AI Skills Development Guidelines](guidelines/ai-development/AI-SKILLS-DEVELOPMENT-GUIDELINES.md). Dokumen versi 0.1.0 berstatus aktif — baseline awal.
7. Pilih tingkat penerapan yang sesuai dengan risiko dan ukuran proyek.
8. Catat keputusan atau penyimpangan khusus proyek di dokumen acuan proyek itu sendiri.

## Versi dan rilis

Setiap dokumen memiliki nomor versi sendiri di dalam dokumen. Nomor tersebut tidak
harus sama dengan versi rilis repository.

Tag rilis repository menggunakan CalVer:

`vYYYY.MM.PATCH`

Rilis publik pertama repository telah diterbitkan menggunakan tag `v2026.12.0`.

## Bahasa

Bahasa utama dokumentasi repository ini adalah Bahasa Indonesia. Nama file,
identifier, dan istilah teknis dapat menggunakan bahasa Inggris bila lebih jelas
atau merupakan istilah baku.

## Lisensi

Kecuali dinyatakan lain pada file atau direktori tertentu, dokumentasi asli di
repository ini dilisensikan di bawah **Creative Commons Attribution 4.0
International (CC BY 4.0)**.

- [Ringkasan lisensi CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.id)
- [Teks lisensi lengkap](https://creativecommons.org/licenses/by/4.0/legalcode.id)

### Atribusi

Nama **Project Guidelines** adalah nama publikasi/repository. Identitas atribusi
publik yang digunakan untuk dokumentasi asli repository ini adalah **MatryoshX**.
Gunakan identitas tersebut secara konsisten pada pemberitahuan hak cipta dan
panduan atribusi.

Format atribusi yang disarankan ketika menggunakan kembali suatu dokumen:

> **Judul:** [judul dokumen], versi [versi].\
> **Pencipta/atribusi:** MatryoshX.\
> **Sumber:** [tautan ke dokumen asli].\
> **Lisensi:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).\
> **Perubahan:** [tidak ada perubahan / jelaskan perubahan yang dilakukan].

Jika dokumen diterjemahkan, diringkas, diadaptasi, atau digabungkan dengan materi
lain, pengguna ulang harus menyatakan bahwa perubahan dilakukan dan tidak boleh
menyiratkan bahwa pencipta asli mendukung atau mengesahkan hasil adaptasi tersebut.
Atribusi dapat disesuaikan dengan media dan konteks penggunaan, tetapi informasi
asal, lisensi, serta perubahan harus tetap dapat diketahui.

Materi pihak ketiga tidak otomatis tercakup oleh lisensi repository ini dan tetap
mengikuti lisensi atau ketentuan pemilik aslinya. Jangan menghapus atribusi atau
pemberitahuan lisensi dari materi tersebut.

## Kontribusi dan koreksi

Sebelum mengusulkan atau menambahkan dokumen, baca kebijakan tata kelola repository.
Perubahan substantif pada pedoman harus memperbarui versi dokumen dan dicatat di
`CHANGELOG.md`.

## Status

Repository ini telah diinisialisasi dan rilis publik pertamanya telah
diterbitkan. Repository kini menyediakan pedoman tata kelola, coding dan Git,
versioning software dan tools, prinsip desain UI/UX, implementasi native desktop,
serta pengembangan AI Skills. Baseline awal Native Desktop Implementation,
AI Skills Development, dan Software and Tool Versioning Guidelines versi 0.1.0
telah tersedia di branch `main`.
