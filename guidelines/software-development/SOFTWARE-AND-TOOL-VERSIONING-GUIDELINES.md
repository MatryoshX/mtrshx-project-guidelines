# Software and Tool Versioning Guidelines

Versi 0.1.0 | 2 Januari 2027\
Status: Draf — dalam pengembangan\
Lisensi: CC BY 4.0, kecuali dinyatakan lain

## Tujuan dan cara menggunakan dokumen

Dokumen ini menetapkan prinsip dan aturan untuk memilih, menetapkan, mengelola,
serta memverifikasi nomor versi software dan tools. Pedoman ini dirancang agar
dapat diterapkan lintas bahasa pemrograman, platform, dan jenis proyek.

Pedoman ini bersifat universal. Proyek dapat menyesuaikan penerapannya
berdasarkan model distribusi, kontrak kompatibilitas, risiko, dan kebutuhan
pengguna. Setiap penyimpangan penting harus dicatat beserta alasan dan dampaknya
dalam dokumentasi acuan proyek.

## Daftar Isi

1. [Tujuan](#1-tujuan)
2. [Cakupan dan Penerapan](#2-cakupan-dan-penerapan)
3. [Terminologi dan Konsep](#3-terminologi-dan-konsep)
4. [Pemilihan Strategi Versioning](#4-pemilihan-strategi-versioning)
5. [Semantic Versioning](#5-semantic-versioning)
6. [Aturan Kenaikan Versi](#6-aturan-kenaikan-versi)
7. [Pre-release dan Build Metadata](#7-pre-release-dan-build-metadata)
8. [Versioning Selama Pengembangan](#8-versioning-selama-pengembangan)
9. [Versioning Aplikasi dan Produk](#9-versioning-aplikasi-dan-produk)
10. [Versioning API dan Library](#10-versioning-api-dan-library)
11. [Versioning Data dan Format File](#11-versioning-data-dan-format-file)
12. [Sumber Versi dan Konsistensi](#12-sumber-versi-dan-konsistensi)
13. [Changelog dan Manajemen Rilis](#13-changelog-dan-manajemen-rilis)
14. [Kompatibilitas dan Deprecation](#14-kompatibilitas-dan-deprecation)
15. [Otomasi dan Verifikasi](#15-otomasi-dan-verifikasi)
16. [Adopsi dan Pengecualian](#16-adopsi-dan-pengecualian)

## 1. Tujuan

Versioning menyediakan identitas yang konsisten untuk membedakan satu keadaan
software atau tool dari keadaan lainnya. Nomor versi juga membantu pengguna,
pengembang, operator, dan sistem distribusi memahami urutan rilis serta
ekspektasi kompatibilitas.

Pedoman ini bertujuan untuk:

1. Menetapkan prinsip pemilihan skema versioning berdasarkan karakteristik
   produk dan kontrak kompatibilitasnya.
2. Memberikan kriteria yang konsisten untuk menentukan kapan versi perlu
   dinaikkan dan bagian versi mana yang berubah.
3. Membedakan versi produk dari versi komponen, API, data, dan format file.
4. Menjaga agar versi yang diumumkan, metadata distribusi, changelog, tag,
   artefak, dan dokumentasi tidak saling bertentangan.
5. Membantu perubahan dan rilis ditelusuri serta diverifikasi.
6. Mengurangi ambiguitas bagi pengguna ketika menilai pembaruan, kompatibilitas,
   dukungan, dan kebutuhan migrasi.

Nomor versi adalah alat komunikasi dan identifikasi, bukan bukti otomatis bahwa
suatu rilis aman, stabil, berkualitas, kompatibel, atau telah diuji. Klaim
tersebut harus didukung oleh kebijakan dan hasil verifikasi yang terpisah.

## 2. Cakupan dan Penerapan

Pedoman ini berlaku untuk software dan tools yang memiliki siklus perubahan atau
distribusi versi, baik dikembangkan secara terbuka maupun tertutup. Cakupannya
meliputi, tetapi tidak terbatas pada:

- aplikasi desktop, mobile, web, dan layanan backend;
- aplikasi command-line, skrip, utilitas, dan tool pengembang;
- library, package, plugin, extension, dan SDK;
- API, protokol, serta kontrak integrasi;
- produk yang terdiri atas beberapa komponen dengan siklus rilis berbeda;
- database schema, struktur data persisten, dan format file yang memerlukan
  identifikasi versi tersendiri.

Pedoman ini membahas prinsip versioning dan hubungannya dengan kompatibilitas,
distribusi, dokumentasi, serta otomasi. Pedoman ini tidak menetapkan:

- nomor versi tertentu untuk suatu proyek;
- jadwal atau frekuensi rilis;
- kebijakan dukungan jangka panjang atau masa akhir dukungan;
- prosedur teknis migrasi untuk teknologi tertentu;
- format metadata atau manifest yang diwajibkan oleh semua ekosistem;
- kebijakan keamanan, kualitas, atau persetujuan rilis secara keseluruhan.

Hal-hal tersebut harus ditentukan oleh proyek sesuai kebutuhan dan dapat
didokumentasikan dalam pedoman proyek tersendiri.

### 2.1 Tingkat penerapan

Tingkat penerapan sebaiknya disesuaikan dengan dampak perubahan dan cara produk
digunakan:

| Konteks | Pertimbangan penerapan |
|---|---|
| Tool internal atau skrip sederhana | Gunakan identitas versi yang mudah ditelusuri; dokumentasikan perubahan yang berdampak pada pemakaian. |
| Aplikasi yang didistribusikan kepada pengguna | Tetapkan skema yang dapat dipahami pengguna dan konsisten pada metadata, artefak, serta catatan rilis. |
| Library, package, atau API untuk pihak lain | Definisikan kontrak kompatibilitas secara eksplisit dan gunakan aturan kenaikan versi yang mencerminkan perubahan kontrak. |
| Sistem dengan data persisten atau format file | Kelola versi data atau format secara terpisah bila siklus kompatibilitasnya tidak sama dengan versi aplikasi. |
| Produk multi-komponen | Tentukan apakah versi produk mengikuti satu nomor versi terpadu atau setiap komponen memiliki versi independen. |

Proyek boleh menerapkan bagian yang relevan saja. Namun, keputusan mengenai
skema versi, makna komponennya, sumber kebenaran, dan aturan kenaikannya harus
dinyatakan dengan jelas. Jika suatu proyek menyimpang dari rekomendasi dokumen
ini, catat alasan, cakupan, dan konsekuensi penyimpangannya.

## 3. Terminologi dan Konsep

Istilah berikut digunakan dengan makna khusus dalam pedoman ini.

| Istilah | Pengertian |
|---|---|
| **Version** | Identitas yang diberikan kepada keadaan atau rilis suatu produk, komponen, atau format. |
| **Versioning scheme** | Aturan untuk membentuk, membandingkan, dan menginterpretasikan nomor versi. |
| **Release** | Versi atau kumpulan artefak yang secara resmi diterbitkan atau disediakan untuk digunakan. |
| **Build** | Hasil proses kompilasi, pengemasan, atau pembuatan artefak dari sumber dan konfigurasi tertentu. Satu versi dapat memiliki beberapa build. |
| **Artifact** | Berkas atau paket hasil build yang didistribusikan, misalnya installer, executable, archive, atau package. |
| **Compatibility** | Kemampuan suatu versi untuk bekerja sesuai kontrak dengan pengguna, data, komponen, atau sistem lain. |
| **Breaking change** | Perubahan yang membuat penggunaan yang sebelumnya valid tidak lagi kompatibel menurut kontrak yang dinyatakan. |
| **Backward compatibility** | Versi baru tetap mendukung penggunaan atau input yang valid pada versi sebelumnya dalam batas kontrak yang ditentukan. |
| **Forward compatibility** | Versi atau konsumen yang lebih lama dapat menangani data atau interaksi dari versi lebih baru dalam batas yang ditentukan. Ini tidak boleh diasumsikan tanpa desain dan pengujian. |
| **Deprecation** | Pemberitahuan bahwa fitur, API, atau perilaku masih tersedia tetapi direncanakan untuk dihentikan atau tidak lagi direkomendasikan. |
| **End of support (EOL)** | Berakhirnya pemeliharaan atau dukungan untuk versi atau produk berdasarkan kebijakan yang diumumkan. |
| **Source of truth** | Lokasi atau metadata otoritatif yang menjadi acuan versi untuk suatu produk atau komponen. |
| **Prerelease** | Versi yang diterbitkan sebelum rilis stabil dengan penanda tahap seperti alpha, beta, atau release candidate. |
| **Build metadata** | Informasi tambahan untuk mengidentifikasi build yang tidak mengubah urutan precedence SemVer. |

### 3.1 Versi produk, komponen, dan artefak

Satu produk dapat memiliki beberapa identitas versi yang berbeda. Contohnya,
versi aplikasi tidak harus sama dengan versi API, library internal, database
schema, atau format file yang digunakannya.

Versi artefak juga tidak selalu merupakan skema versi yang terpisah. Installer
Windows dan paket Linux dapat menjadi dua artefak dari rilis produk yang sama.
Jika perbedaan platform memengaruhi kompatibilitas atau siklus rilis, proyek
dapat menetapkan versi komponen atau varian secara terpisah.

### 3.2 Versi dan identitas build

Nomor versi biasanya mengidentifikasi rilis atau keadaan produk menurut skema
yang dipilih. Nomor tersebut belum tentu mengidentifikasi satu hasil build
secara unik. Untuk kebutuhan reproduksibilitas dan penelusuran, proyek dapat
menambahkan identitas build seperti commit identifier, nomor pipeline, atau
digest artefak tanpa mengubah makna versi publik.

Jangan menggunakan metadata build sebagai pengganti nomor versi rilis apabila
pengguna memerlukan identitas versi yang stabil dan dapat dibandingkan.

## 4. Pemilihan Strategi Versioning

Tidak ada satu skema versioning yang tepat untuk semua produk. Pilih skema
berdasarkan informasi yang perlu disampaikan oleh nomor versi, kontrak
kompatibilitas, pola rilis, dan ekspektasi pengguna.

Sebelum menetapkan skema, jawab setidaknya pertanyaan berikut:

1. Apakah pengguna atau sistem lain bergantung pada API, format, atau perilaku
   yang harus dijaga kompatibilitasnya?
2. Apakah perubahan perlu diklasifikasikan sebagai breaking, penambahan yang
   kompatibel, atau perbaikan?
3. Apakah versi perlu menunjukkan urutan waktu atau periode rilis?
4. Apakah produk memiliki beberapa komponen yang dirilis secara independen?
5. Apakah versi digunakan oleh package manager atau sistem resolusi dependensi
   yang memiliki aturan perbandingan tertentu?
6. Apakah pengguna memerlukan penanda tahap pengembangan sebelum rilis stabil?

### 4.1 Semantic Versioning (SemVer)

Semantic Versioning cocok ketika produk memiliki kontrak publik yang dapat
digunakan untuk menentukan kompatibilitas. Skema ini menyampaikan tingkat
perubahan melalui tiga komponen numerik: MAJOR, MINOR, dan PATCH.

SemVer direkomendasikan sebagai pilihan awal untuk library, package, API, SDK,
dan software lain yang menyatakan kontrak kompatibilitas. Penggunaannya harus
disertai definisi yang jelas tentang apa yang termasuk API publik dan perubahan
apa yang dianggap kompatibel.

Menggunakan tiga angka dengan format serupa SemVer saja tidak cukup. Proyek
harus mengikuti aturan pembentukan, perbandingan, dan kenaikan versi SemVer
secara konsisten agar nomor tersebut memiliki makna.

### 4.2 Calendar Versioning (CalVer)

Calendar Versioning menggunakan unsur kalender, misalnya tahun, bulan, atau
tanggal, sebagai bagian dari nomor versi. CalVer dapat sesuai untuk produk yang
lebih mengutamakan waktu rilis, periode dukungan, atau keselarasan dengan
kalender daripada menyampaikan tingkat kompatibilitas melalui angka versi.

CalVer tidak dengan sendirinya menyatakan apakah suatu perubahan kompatibel.
Jika kompatibilitas penting, proyek harus mendokumentasikan kebijakan
kompatibilitas secara terpisah dan tidak mengharapkan pengguna menyimpulkannya
hanya dari nomor versi.

Format CalVer harus ditentukan secara eksplisit, termasuk arti setiap komponen,
aturan padding, urutan, dan perilaku ketika periode kalender berganti.

### 4.3 Skema lain dan versioning berbasis tahap

Sebagian ekosistem atau produk menggunakan skema lain, misalnya nomor versi
berurutan, identitas berbasis tanggal dan revisi, atau skema yang ditentukan
oleh platform distribusi. Skema tersebut dapat digunakan jika memiliki alasan
yang jelas dan aturan yang terdokumentasi.

Penanda tahap seperti alpha, beta, dan release candidate biasanya merupakan
bagian dari identitas prerelease, bukan pengganti kebijakan versioning utama.
Aturan tahap tersebut harus dijelaskan agar pengguna memahami tingkat
kesiapan dan batas penggunaan rilis.

### 4.4 Kriteria keputusan

| Kondisi utama | Pilihan yang dapat dipertimbangkan | Hal yang wajib dijelaskan |
|---|---|---|
| Kompatibilitas API atau package menjadi kontrak utama | SemVer | Definisi API publik dan kriteria breaking change. |
| Jadwal atau periode rilis menjadi informasi utama | CalVer | Format kalender dan kebijakan kompatibilitas terpisah. |
| Produk internal sederhana tanpa kontrak kompatibilitas eksternal | Skema sederhana yang terdokumentasi | Urutan versi, identitas build, dan cara menelusuri perubahan. |
| Komponen memiliki siklus rilis independen | Versi per komponen, atau skema terpadu dengan aturan pemetaan | Hubungan versi produk dan versi setiap komponen. |
| Format data harus tetap dapat dibaca lintas versi aplikasi | Skema versi format tersendiri | Aturan pembacaan, penolakan, dan migrasi format. |

### 4.5 Dokumentasi keputusan skema

Setiap proyek harus mencatat sekurang-kurangnya:

- skema dan format versi yang dipilih;
- alasan pemilihan dan alternatif yang dipertimbangkan;
- makna setiap komponen versi;
- aturan kenaikan versi;
- objek yang diberi versi secara independen;
- sumber kebenaran nomor versi;
- cara versi ditampilkan kepada pengguna dan dicantumkan pada artefak;
- kebijakan prerelease jika digunakan.

Jangan mencampur beberapa skema pada satu identitas versi tanpa aturan pemetaan
yang eksplisit. Jika skema berubah, tentukan cara transisi dan cara pengguna
membedakan versi lama dari versi baru.

## 5. Semantic Versioning

[Konten akan disusun pada Batch 2.]

## 6. Aturan Kenaikan Versi

[Konten akan disusun pada Batch 2.]

## 7. Pre-release dan Build Metadata

[Konten akan disusun pada Batch 2.]

## 8. Versioning Selama Pengembangan

[Konten akan disusun pada Batch 2.]

## 9. Versioning Aplikasi dan Produk

[Konten akan disusun pada Batch 3.]

## 10. Versioning API dan Library

[Konten akan disusun pada Batch 3.]

## 11. Versioning Data dan Format File

[Konten akan disusun pada Batch 3.]

## 12. Sumber Versi dan Konsistensi

[Konten akan disusun pada Batch 3.]

## 13. Changelog dan Manajemen Rilis

[Konten akan disusun pada Batch 4.]

## 14. Kompatibilitas dan Deprecation

[Konten akan disusun pada Batch 4.]

## 15. Otomasi dan Verifikasi

[Konten akan disusun pada Batch 4.]

## 16. Adopsi dan Pengecualian

[Konten akan disusun pada Batch 4.]

---

## Riwayat Perubahan

### Versi 0.1.0

- **Baru:** membuat kerangka awal pedoman versioning software dan tools.
