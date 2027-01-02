# Software and Tool Versioning Guidelines

Versi 0.1.0 | 2 Januari 2027\
Status: Aktif — baseline awal\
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
- kebijakan keamanan, kualitas, atau persetujuan rilis secara keseluruhan;
- versioning dokumen pedoman dan versi/tag rilis repository, yang diatur oleh
  Repository Governance Guidelines.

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

Semantic Versioning (SemVer) 2.0.0 menggunakan format:

```
MAJOR.MINOR.PATCH
```

Ketiga komponen harus berupa bilangan bulat non-negatif tanpa leading zero.
Contoh versi stabil yang valid adalah `1.0.0`, `2.4.1`, dan `10.12.3`.
Versi inti tidak boleh memuat huruf atau tanda selain pemisah titik.

SemVer hanya bermakna jika proyek mendefinisikan dan memelihara kontrak
kompatibilitas yang menjadi dasar penentuan perubahan. Kontrak tersebut dapat
berupa API publik, perilaku CLI, format konfigurasi, protokol, atau antarmuka
lain yang secara resmi dijanjikan kepada konsumen.

### 5.1 Makna komponen versi

| Komponen | Kenaikan digunakan ketika |
|---|---|
| **MAJOR** | Ada perubahan tidak kompatibel pada kontrak publik. |
| **MINOR** | Ada kemampuan atau fungsionalitas baru yang kompatibel dengan versi sebelumnya. |
| **PATCH** | Ada perbaikan yang kompatibel dan tidak menambahkan perubahan kontrak yang memerlukan MINOR. |

Untuk versi stabil `1.0.0` dan sesudahnya, perubahan harus dinilai berdasarkan
kontrak kompatibilitas yang dinyatakan. Perbaikan bug yang mengubah perilaku
yang sebelumnya dijanjikan kepada konsumen dapat menjadi breaking change,
meskipun perubahan kode terlihat kecil.

### 5.2 Versi sebelum 1.0.0

Versi `0.y.z` menandakan pengembangan awal ketika API atau kontrak publik belum
dianggap stabil. Spesifikasi SemVer menyatakan bahwa apa pun dapat berubah
selama fase ini dan API publik belum seharusnya dianggap stabil. Proyek dapat
melakukan perubahan tidak kompatibel pada MINOR, tetapi harus
mengomunikasikannya dengan jelas.

Untuk menghindari ambiguitas, proyek sebaiknya menetapkan kebijakan kenaikan
0.x secara eksplisit. Salah satu konvensi yang dapat dipilih adalah menaikkan
MINOR untuk perubahan yang berpotensi tidak kompatibel dan PATCH untuk
perbaikan yang tetap kompatibel. Konvensi ini merupakan kebijakan proyek,
bukan jaminan kompatibilitas yang diberikan oleh SemVer pada fase 0.x.

Status 0.x bukan alasan untuk mengabaikan disiplin versioning. Proyek tetap
harus menjaga urutan versi, mencatat perubahan penting, dan menjelaskan risiko
ketidakstabilan. Penetapan `1.0.0` sebaiknya dilakukan ketika produk telah
memiliki kontrak publik yang ingin diperlakukan sebagai stabil, bukan sekadar
karena durasi pengembangan atau jumlah fitur tertentu.

### 5.3 Aturan kompatibilitas

SemVer mengasumsikan bahwa konsumen mengandalkan kontrak publik yang
didefinisikan proyek. Karena itu:

- API atau perilaku yang tidak didokumentasikan sebagai publik tidak otomatis
  menjadi bagian dari kontrak kompatibilitas.
- Perubahan implementasi internal yang tidak mengubah kontrak publik tidak
  otomatis memerlukan kenaikan MAJOR atau MINOR.
- Perubahan yang memperketat validasi, mengubah default, menghapus opsi, atau
  mengubah format keluaran harus diperiksa dampaknya terhadap konsumen.
- Proyek harus mempertimbangkan perilaku aktual yang telah digunakan secara
  luas, bukan hanya dokumentasi formal, ketika menilai risiko perubahan.
- Kenaikan MAJOR tidak menghapus kewajiban untuk menyediakan catatan migrasi
  yang memadai.

### 5.4 Perbandingan dan validitas

Versi SemVer dibandingkan berdasarkan MAJOR, MINOR, PATCH, kemudian aturan
precedence prerelease. Build metadata tidak memengaruhi precedence.

Contoh:
- `1.2.0` memiliki precedence lebih tinggi daripada `1.1.9`.
- `2.0.0` memiliki precedence lebih tinggi daripada `1.99.99`.
- `1.0.0` memiliki precedence lebih tinggi daripada `1.0.0-rc.1`.
- `1.0.0+build.8` dan `1.0.0+build.9` memiliki precedence yang sama.

Proyek yang memilih SemVer harus mengikuti spesifikasi SemVer 2.0.0, termasuk
aturan identifier prerelease, build metadata, dan precedence. Jangan
mengandalkan perbandingan string leksikografis biasa untuk menentukan versi
terbaru; gunakan parser dan comparator yang sesuai dengan skema tersebut.

## 6. Aturan Kenaikan Versi

Kenaikan versi harus didasarkan pada dampak perubahan terhadap kontrak dan
pengguna, bukan pada jumlah commit, ukuran perubahan kode, atau lama waktu
pengembangan. Penilaian dilakukan terhadap keseluruhan perubahan sejak rilis
stabil sebelumnya.

### 6.1 Aturan kenaikan SemVer

Untuk produk yang menggunakan SemVer setelah mencapai `1.0.0`, terapkan aturan
berikut:

1. Naikkan **MAJOR** ketika perubahan merusak kompatibilitas kontrak publik.
   MINOR dan PATCH direset menjadi `0`.
2. Naikkan **MINOR** ketika menambahkan fungsionalitas yang kompatibel.
   PATCH direset menjadi `0`.
3. Naikkan **PATCH** untuk perbaikan yang kompatibel, seperti perbaikan bug,
   koreksi keamanan yang tidak mengubah kontrak, atau penyempurnaan internal.
4. Jika satu rilis memuat beberapa kategori perubahan, gunakan tingkat kenaikan
   tertinggi yang berlaku.
5. Jangan menurunkan nomor versi atau menggunakan kembali nomor versi rilis
   yang pernah diterbitkan untuk isi yang berbeda.

Contoh urutan:

| Perubahan | Versi sebelumnya | Versi berikutnya |
|---|---:|---:|
| Perbaikan kompatibel | 2.4.3 | 2.4.4 |
| Fitur baru yang kompatibel | 2.4.4 | 2.5.0 |
| Breaking change | 2.5.0 | 3.0.0 |

### 6.2 Menilai breaking change

Perubahan berpotensi breaking apabila konsumen yang sebelumnya valid perlu
mengubah integrasi atau penggunaan agar tetap berfungsi. Contohnya:

- menghapus atau mengganti API, command, opsi, atau field publik;
- mengubah signature, tipe, atau makna parameter dan nilai keluaran;
- mengubah perilaku default yang menjadi bagian dari kontrak;
- menaikkan persyaratan runtime atau dependensi sehingga lingkungan yang
  sebelumnya didukung tidak lagi dapat digunakan;
- mengubah format data atau protokol tanpa mekanisme kompatibilitas;
- mengubah aturan autentikasi, otorisasi, atau validasi dengan dampak yang
  memutus penggunaan yang sebelumnya valid.

Daftar tersebut merupakan indikator, bukan klasifikasi otomatis. Evaluasi harus
mempertimbangkan kontrak yang dinyatakan, perilaku nyata, lingkungan yang
didukung, dan dampak terhadap konsumen.

### 6.3 Perubahan dependensi dan platform

Pembaruan dependensi tidak otomatis menentukan tingkat kenaikan versi. Nilai
dampaknya berdasarkan perubahan kontrak produk sendiri. Pembaruan dependensi
yang memaksa perubahan tidak kompatibel pada persyaratan runtime atau perilaku
publik dapat memerlukan kenaikan MAJOR.

Perubahan dukungan platform juga perlu dinilai sebagai bagian dari kontrak.
Menghentikan dukungan untuk sistem operasi, arsitektur, atau runtime yang
sebelumnya dijanjikan dapat menjadi breaking change bagi pengguna yang
terdampak.

### 6.4 Aturan untuk skema non-SemVer

Untuk CalVer atau skema lain, proyek harus menetapkan aturan kenaikan yang
setara jelasnya. Dokumentasikan apakah nomor versi berubah berdasarkan
kalender, rilis, revisi, kompatibilitas, atau kombinasi faktor tersebut.
Jangan mengasumsikan bahwa urutan versi CalVer menyampaikan tingkat
kompatibilitas.

## 7. Pre-release dan Build Metadata

Prerelease digunakan untuk mengidentifikasi versi yang diterbitkan sebelum
rilis stabil. Build metadata digunakan untuk menambahkan informasi identitas
build tanpa mengubah precedence SemVer.

### 7.1 Identifier prerelease

Dalam SemVer, prerelease ditambahkan setelah versi inti dengan tanda hubung,
misalnya:

```
1.4.0-alpha.1
1.4.0-beta.2
1.4.0-rc.1
```

Identifier prerelease dapat terdiri atas satu atau beberapa bagian yang
dipisahkan titik. Identifier numerik tidak boleh memiliki leading zero.
Identifier non-numerik boleh menggunakan huruf, angka, dan tanda hubung ASCII.

Urutan tahap yang lazim adalah alpha, beta, lalu release candidate, tetapi
SemVer membandingkan identifier berdasarkan aturan formal, bukan berdasarkan
pemahaman semantik nama tahap. Proyek harus menetapkan kosakata dan alur tahap
yang digunakan agar konsisten.

### 7.2 Precedence prerelease

Untuk MAJOR, MINOR, dan PATCH yang sama, versi prerelease memiliki precedence
lebih rendah daripada versi stabil. Sebagai contoh:

```
1.0.0-alpha < 1.0.0-beta < 1.0.0-rc.1 < 1.0.0
```

Perbandingan identifier mengikuti aturan SemVer: identifier numerik dibandingkan
secara numerik; identifier non-numerik dibandingkan secara leksikal ASCII;
identifier numerik memiliki precedence lebih rendah daripada identifier
non-numerik; dan jika seluruh identifier yang dibandingkan sama sampai satu
rangkaian berakhir, rangkaian yang lebih panjang memiliki precedence lebih
tinggi.

### 7.3 Build metadata

Build metadata ditambahkan setelah tanda plus, misalnya:

```
1.4.0+build.125
1.4.0-rc.1+commit.a1b2c3d
```

Metadata dapat memuat nomor pipeline, commit identifier, atau informasi build
lain yang tidak sensitif. Metadata tidak boleh digunakan untuk menyatakan
tingkat kompatibilitas atau urutan rilis karena tidak memengaruhi precedence
SemVer.

Hindari memasukkan informasi rahasia, token, path lokal, nama pengguna, atau
informasi internal yang tidak seharusnya dipublikasikan ke dalam metadata.

### 7.4 Kebijakan prerelease

Proyek yang menerbitkan prerelease harus mendokumentasikan:

- tujuan setiap tahap dan kriteria untuk berpindah ke tahap berikutnya;
- siapa yang menjadi sasaran pengujian dan bagaimana umpan balik dikumpulkan;
- apakah prerelease boleh digunakan pada lingkungan produksi;
- cara membedakan artefak prerelease dari rilis stabil;
- bagaimana perubahan atau perbaikan selama prerelease dicatat;
- kondisi pembatalan, penggantian, atau promosi menjadi rilis stabil.

Jangan mengubah isi artefak secara diam-diam sambil mempertahankan identitas
versi yang sama. Jika artefak perlu dibangun ulang dengan isi berbeda, berikan
identitas build yang dapat dibedakan dan pastikan kebijakan distribusi tidak
membuat konsumen menganggap dua artefak berbeda sebagai artefak identik.

## 8. Versioning Selama Pengembangan

Versioning selama pengembangan harus membedakan pekerjaan yang belum dirilis
dari rilis yang telah dipublikasikan. Tujuannya adalah menjaga penelusuran
tanpa membuat nomor versi sementara disalahartikan sebagai rilis stabil.

### 8.1 Versi pengembangan

Proyek dapat menggunakan penanda development atau prerelease untuk build yang
dibuat dari perubahan yang belum dirilis. Jika menggunakan SemVer, contoh
penanda yang dapat dipilih adalah:

```
1.3.0-dev.4
1.3.0-alpha.2
1.3.0-rc.1
```

Nama dan pola penanda harus konsisten. Hindari mengubah format secara
sembarangan antar-build karena dapat mengganggu perbandingan versi, resolusi
dependensi, atau proses pembaruan.

Versi pengembangan tidak boleh dipromosikan sebagai rilis stabil hanya dengan
menghapus suffix apabila isi, pengujian, atau proses persetujuan rilis belum
memenuhi kriteria rilis stabil.

### 8.2 Identitas build pengembangan

Setiap build pengembangan yang perlu ditelusuri sebaiknya dapat dikaitkan
dengan sumber yang tepat, misalnya commit, pipeline, atau revisi sumber.
Informasi tersebut dapat disimpan sebagai build metadata, properti artefak,
atau manifest terpisah sesuai kemampuan ekosistem.

Identitas build harus memungkinkan tim menjawab setidaknya:
- sumber kode atau revisi apa yang digunakan;
- konfigurasi dan target build apa yang diterapkan;
- dependensi atau toolchain penting apa yang digunakan;
- apakah artefak berasal dari proses CI yang dapat ditelusuri.

Jangan menganggap nomor build internal sebagai pengganti versi produk jika
keduanya memiliki tujuan berbeda.

### 8.3 Build dari branch dan pull request

Build dari branch fitur, pull request, atau commit yang belum menjadi bagian
rilis resmi harus ditandai sebagai build non-release. Jangan menerbitkannya ke
saluran distribusi stabil dengan identitas yang sama seperti rilis resmi.

Jika beberapa branch menghasilkan build yang dapat diakses pengguna atau
penguji, gunakan penanda yang membedakan sumbernya. Hindari skema yang
menghasilkan identifier ambigu atau tidak dapat dibandingkan secara konsisten.

### 8.4 Transisi menuju rilis

Sebelum rilis stabil:
1. Tentukan tingkat kenaikan versi berdasarkan seluruh perubahan yang akan
   disertakan.
2. Pastikan penanda prerelease dan metadata sementara ditangani sesuai skema.
3. Verifikasi bahwa versi pada sumber, metadata paket, artefak, dan catatan
   rilis konsisten.
4. Pastikan kandidat rilis yang disetujui dapat diidentifikasi dan ditelusuri.
5. Terbitkan rilis stabil menggunakan identitas versi yang belum pernah
   digunakan untuk isi berbeda.

Proyek harus mendefinisikan apakah kandidat rilis yang lolos verifikasi
dipromosikan tanpa rebuild atau dibangun ulang. Jika rebuild dilakukan, jaga
keterlacakan dan verifikasi bahwa perubahan input tidak menghasilkan artefak
yang berbeda secara tidak disengaja.

## 9. Versioning Aplikasi dan Produk

Aplikasi dan produk dapat memiliki satu versi yang ditampilkan kepada pengguna
meskipun terdiri atas beberapa komponen, layanan, atau artefak. Proyek harus
menjelaskan apa yang diidentifikasi oleh versi produk dan bagaimana versi itu
berhubungan dengan versi komponen di dalamnya.

### 9.1 Versi produk dan versi komponen

Versi produk sebaiknya merepresentasikan rilis yang dikenali pengguna, sedangkan
versi komponen dapat dikelola secara independen jika komponen memiliki siklus
rilis, kontrak, atau kebutuhan kompatibilitas tersendiri.

Proyek harus memilih dan mendokumentasikan salah satu pendekatan berikut:

- **Versi terpadu:** semua komponen mengikuti satu versi produk ketika dirilis
  sebagai satu kesatuan.
- **Versi independen:** setiap komponen memiliki versi sendiri dan dapat dirilis
  tanpa menaikkan versi komponen lain.
- **Pendekatan gabungan:** produk memiliki versi rilis, sementara komponen
  penting tetap memiliki versi independen.

Jangan menganggap nomor versi komponen harus sama dengan versi produk. Jika
versi terpadu digunakan, jelaskan apakah setiap perubahan komponen selalu
menghasilkan rilis produk baru.

### 9.2 Aplikasi yang didistribusikan

Untuk aplikasi yang didistribusikan melalui installer, app store, package
manager, atau kanal lain, versi yang terlihat oleh pengguna harus dapat
ditelusuri ke rilis dan artefak yang tepat.

Proyek perlu membedakan:
- versi produk yang ditampilkan kepada pengguna;
- versi atau revisi internal yang dipakai selama pengembangan;
- identitas build yang membedakan hasil build;
- versi atau kode versi yang diwajibkan oleh platform distribusi.

Jika platform mewajibkan format atau nomor tambahan, dokumentasikan pemetaan
antara versi produk dan metadata platform. Jangan membiarkan nomor platform
menjadi satu-satunya sumber yang menjelaskan kompatibilitas produk.

### 9.3 Produk multi-platform dan multi-komponen

Aplikasi untuk beberapa sistem operasi atau arsitektur dapat menggunakan satu
versi produk jika seluruh artefak merupakan bagian dari rilis yang sama.
Perbedaan artefak seperti installer, arsitektur, atau paket distribusi tidak
dengan sendirinya memerlukan nomor versi produk terpisah.

Jika suatu platform menerima fitur, perbaikan, atau jadwal rilis berbeda,
tentukan apakah perbedaan itu dikelola melalui versi komponen, kanal rilis,
atau kebijakan versi produk yang berbeda. Hubungan antarversi harus dapat
dipahami pengguna dan operator.

### 9.4 Produk yang bergantung pada layanan

Jika aplikasi klien bergantung pada layanan backend yang dirilis secara
independen, jangan menyamakan versi klien dengan versi layanan tanpa alasan
teknis yang jelas. Catat rentang atau kombinasi versi yang didukung apabila
kompatibilitas lintas versi menjadi persyaratan.

Informasi kompatibilitas tersebut harus tersedia pada dokumentasi rilis atau
dokumentasi integrasi, bukan hanya tersirat dari nomor versi.


## 10. Versioning API dan Library

API dan library yang digunakan oleh konsumen lain memiliki kontrak yang perlu
dikelola secara eksplisit. Versioning harus membantu konsumen mengetahui
perubahan kontrak, memilih dependensi yang sesuai, dan merencanakan migrasi.

### 10.1 API publik dan kontrak

Proyek harus mengidentifikasi permukaan API yang dianggap publik, termasuk
endpoint, operasi, skema request dan response, kode kesalahan, autentikasi,
perilaku, serta batasan yang dijanjikan kepada konsumen.

Perubahan pada implementasi internal tidak otomatis menjadi perubahan API.
Sebaliknya, perubahan perilaku yang dapat diamati konsumen dapat memengaruhi
kompatibilitas meskipun signature atau struktur endpoint tidak berubah.

Untuk API yang menggunakan SemVer, tentukan bagaimana versi diterapkan:
- pada keseluruhan API;
- pada kelompok resource atau layanan;
- pada kontrak atau skema tertentu.

Hindari beberapa mekanisme versioning yang tumpang tindih tanpa menjelaskan
prioritas dan hubungan kompatibilitasnya.

### 10.2 API yang diakses melalui jaringan

Versi API dapat dinyatakan melalui path, header, media type, atau mekanisme
negosiasi lain. Pilih mekanisme yang sesuai dengan protokol dan ekosistem,
kemudian dokumentasikan cara klien memilih versi dan cara server menangani
versi yang tidak didukung.

Jangan mengasumsikan bahwa versi API yang tercantum pada URL selalu sama
dengan versi rilis aplikasi server. Server dapat mendukung beberapa versi
kontrak API secara bersamaan.

### 10.3 Library, package, plugin, dan SDK

Library dan package yang didistribusikan sebagai dependensi sebaiknya
menggunakan skema yang didukung package manager dan ekosistemnya. Jika
menggunakan SemVer, definisikan API publik, termasuk perilaku yang dijanjikan,
extension point, dan batas kompatibilitas.

Perubahan pada dependensi transitif, persyaratan runtime, atau toolchain perlu
dinilai berdasarkan dampaknya terhadap konsumen. Jangan menaikkan versi MAJOR
hanya karena nomor versi dependensi utama berubah; tentukan apakah kontrak
library sendiri menjadi tidak kompatibel.

Plugin dan extension juga harus mendokumentasikan rentang versi host yang
didukung. Versi plugin tidak menggantikan deklarasi kompatibilitas terhadap
aplikasi host.

### 10.4 Banyak versi API atau library yang didukung

Jika beberapa versi dipelihara bersamaan, dokumentasikan:
- versi yang masih aktif dan menerima perbaikan;
- rentang kompatibilitas klien, server, atau dependensi;
- perbedaan kemampuan atau batasan antarversi;
- kebijakan penghentian dan tanggal akhir dukungan jika telah ditetapkan;
- jalur migrasi dari versi yang akan dihentikan.

Jangan menghapus versi API atau package yang masih dijanjikan dukungannya
tanpa proses pemberitahuan dan transisi yang ditetapkan proyek.


## 11. Versioning Data dan Format File

Data persisten, database schema, konfigurasi, protokol penyimpanan, dan format
file dapat memiliki siklus kompatibilitas yang berbeda dari aplikasi yang
membaca atau menulisnya. Karena itu, versi data atau format harus dikelola
secara terpisah ketika perubahan struktur atau semantiknya perlu dikenali.

### 11.1 Kapan versi data diperlukan

Tetapkan versi tersendiri apabila aplikasi perlu membedakan struktur atau
semantik data antar-generasi, menentukan cara membaca data lama, atau menolak
data yang tidak didukung.

Versi format tidak harus dinaikkan untuk setiap perubahan isi data. Perubahan
record atau nilai yang masih sesuai dengan skema yang sama biasanya bukan
perubahan versi format. Sebaliknya, perubahan struktur, encoding, aturan
validasi, atau makna field dapat memerlukan evaluasi kenaikan versi.

### 11.2 Database schema

Database schema sebaiknya memiliki urutan migrasi yang dapat ditelusuri.
Proyek harus menentukan bagaimana versi schema saat ini disimpan, bagaimana
migrasi diurutkan, dan bagaimana aplikasi mengenali database yang lebih baru
atau tidak didukung.

Versi schema tidak harus sama dengan versi aplikasi. Satu versi aplikasi dapat
mendukung beberapa versi schema, dan beberapa versi aplikasi dapat berbagi
versi schema yang sama.

Migrasi harus mempertimbangkan backup, kegagalan di tengah proses, pengulangan
yang aman bila diperlukan, serta kemungkinan rollback. Detail implementasi
migrasi ditentukan dalam pedoman teknis proyek.

### 11.3 Format file dan data yang dipertukarkan

Format file yang perlu bertahan lintas versi aplikasi sebaiknya menyertakan
identitas format yang dapat dibaca mesin, misalnya field versi pada header
atau metadata yang ditentukan format. Dokumentasikan aturan untuk:
- mengenali versi format;
- membaca versi lama yang masih didukung;
- menolak versi yang lebih baru atau tidak dikenal dengan aman;
- menulis versi format yang dipilih;
- melakukan upgrade atau konversi tanpa kehilangan data yang tidak
  terkomunikasikan.

Jangan menyimpulkan versi format hanya dari versi aplikasi pembuat file.
File dapat berpindah antarperangkat atau digunakan oleh aplikasi dengan
versi yang berbeda.

### 11.4 Kompatibilitas pembacaan dan penulisan

Proyek harus menjelaskan apakah pembaca mendukung format lama, apakah format
baru dapat dibaca oleh aplikasi lama, dan apakah proses penyimpanan dapat
mengubah format secara permanen.

Jika aplikasi lama tidak dapat membaca format baru, berikan penanganan yang
jelas dan hindari menimpa data yang belum dapat dipahami. Jika konversi
dilakukan, dokumentasikan apakah konversi bersifat satu arah, dapat dibatalkan,
atau mempertahankan salinan sumber.

### 11.5 Versi protokol dan skema pertukaran

Skema pesan, protokol komunikasi, dan format ekspor-impor perlu memiliki
aturan kompatibilitas yang eksplisit. Perubahan nama field, tipe, nilai enum,
encoding, atau semantik harus dinilai dari kemampuan konsumen lama dan baru
untuk memproses data.

Jangan menganggap penambahan field selalu kompatibel. Konsumen yang menolak
field tidak dikenal, atau produsen yang mengasumsikan field selalu tersedia,
dapat membuat perubahan tersebut bersifat breaking.


## 12. Sumber Versi dan Konsistensi

Setiap produk atau komponen harus memiliki sumber kebenaran (source of truth)
yang jelas untuk nomor versinya. Informasi versi dapat disalin ke banyak
berkas dan sistem, tetapi nilai otoritatif dan aturan sinkronisasinya harus
ditetapkan agar tidak terjadi perbedaan yang membingungkan.

### 12.1 Menetapkan sumber kebenaran

Sumber kebenaran dapat berupa berkas konfigurasi proyek, manifest package,
metadata aplikasi, deklarasi build, atau mekanisme lain yang sesuai dengan
ekosistem. Pilih satu sumber otoritatif untuk setiap objek yang diberi versi.

Jika versi produk dan versi komponen dikelola terpisah, masing-masing dapat
memiliki sumber kebenaran sendiri. Dokumentasikan lokasi, format, pemilik,
serta proses perubahan nilainya.

Jangan mengandalkan nilai versi yang tersebar di beberapa tempat sebagai
sumber independen. Nilai turunan sebaiknya dihasilkan atau diverifikasi
terhadap sumber otoritatif.

### 12.2 Konsistensi lintas artefak dan kanal

Versi yang diumumkan harus konsisten pada seluruh representasi yang relevan,
termasuk:
- antarmuka aplikasi atau output perintah versi;
- metadata package dan installer;
- nama atau metadata artefak distribusi;
- release dan tag sumber;
- dokumentasi serta catatan rilis;
- informasi versi yang digunakan sistem pembaruan.

Perbedaan format yang diwajibkan platform diperbolehkan jika pemetaannya
terdokumentasi dan tidak mengubah makna versi produk secara ambigu.

### 12.3 Identitas sumber dan build

Untuk setiap artefak rilis, simpan informasi yang memungkinkan artefak
ditelusuri ke sumber dan proses build yang tepat. Informasi tersebut dapat
mencakup commit atau revision identifier, versi toolchain, konfigurasi build,
dan digest artefak.

Informasi ini melengkapi nomor versi; bukan penggantinya. Hindari menyatakan
bahwa dua artefak identik hanya karena nomor versi tampilannya sama.

### 12.4 Penanganan ketidaksesuaian

Jika ditemukan perbedaan versi antara sumber, metadata, dokumentasi, atau
artefak:
1. Tahan publikasi atau distribusi jika perbedaan dapat menyesatkan pengguna
   atau memengaruhi pemilihan pembaruan.
2. Tentukan sumber kebenaran dan identifikasi representasi yang keliru.
3. Perbaiki sumber atau proses pembentukan nilai turunan.
4. Bangun ulang dan verifikasi artefak jika metadata artefaknya tidak dapat
   diperbaiki dengan aman.
5. Catat koreksi jika versi yang keliru telah dipublikasikan.

Jangan diam-diam mengganti isi artefak yang telah diterbitkan dengan artefak
berbeda di bawah identitas versi yang sama. Ikuti kebijakan koreksi rilis
proyek dan komunikasikan dampaknya kepada pengguna.


## 13. Changelog dan Manajemen Rilis

Changelog dan catatan rilis membantu pengguna memahami perubahan yang
terkandung dalam suatu versi. Keduanya harus menggunakan nomor versi yang
konsisten dengan artefak yang diterbitkan, tetapi memiliki tujuan dan tingkat
detail yang dapat berbeda.

### 13.1 Changelog

Changelog adalah catatan terstruktur mengenai perubahan yang terjadi sepanjang
riwayat proyek. Changelog sebaiknya:
- disusun berdasarkan versi atau rilis yang dapat diidentifikasi;
- mencatat perubahan yang relevan bagi pengguna atau pemelihara;
- membedakan kategori perubahan bila hal itu membantu pemahaman;
- menyebutkan perubahan tidak kompatibel dan tindakan yang diperlukan;
- menghindari klaim yang tidak didukung oleh perubahan aktual.

Kategori seperti Added, Changed, Fixed, Deprecated, Removed, dan Security dapat
digunakan bila sesuai. Proyek boleh memakai kategori lain, tetapi maknanya
harus konsisten. Catatan internal yang sangat teknis dapat dipisahkan dari
ringkasan yang ditujukan kepada pengguna.

### 13.2 Catatan rilis

Catatan rilis menjelaskan isi dan dampak satu rilis tertentu. Selain ringkasan
perubahan, catatan rilis perlu mencantumkan bila relevan:
- nomor versi dan tanggal penerbitan;
- fitur atau perbaikan utama;
- breaking changes dan perubahan perilaku penting;
- persyaratan baru atau perubahan platform yang didukung;
- tindakan migrasi atau konfigurasi yang diperlukan;
- masalah yang diketahui dan batasan penting;
- tautan ke artefak resmi dan dokumentasi terkait.

Jangan hanya menyalin daftar commit mentah sebagai catatan rilis apabila
informasi tersebut tidak menjelaskan dampaknya kepada pengguna.

### 13.3 Hubungan versi dan rilis

Setiap rilis resmi harus merujuk pada satu identitas versi yang jelas. Changelog,
catatan rilis, tag sumber, metadata distribusi, dan artefak harus mengacu pada
versi yang sama atau menjelaskan pemetaan jika formatnya berbeda.

Versi yang telah diterbitkan tidak boleh digunakan kembali untuk isi yang
berbeda. Jika rilis harus ditarik atau diganti, terbitkan koreksi yang dapat
ditelusuri sesuai kebijakan proyek; jangan menimpa artefak secara diam-diam.

### 13.4 Pemeliharaan catatan perubahan

Catatan perubahan sebaiknya disiapkan selama pengembangan, bukan direkonstruksi
hanya setelah rilis. Proyek dapat menggunakan entri changelog per perubahan,
label pull request, metadata commit, atau mekanisme lain sebagai bahan
penyusunan.

Sebelum rilis, tinjau apakah seluruh perubahan yang disertakan telah
direpresentasikan secara akurat. Pastikan catatan tidak menghilangkan breaking
changes, persyaratan baru, atau tindakan yang perlu dilakukan pengguna.

### 13.5 Konsistensi dan koreksi

Jika ditemukan kesalahan pada changelog atau catatan rilis, koreksi harus
mempertahankan keterlacakan terhadap rilis yang dimaksud. Jika kesalahan
menyangkut nomor versi, kompatibilitas, atau instruksi migrasi, komunikasikan
koreksi secara jelas melalui kanal distribusi yang relevan.

Catatan rilis tidak menggantikan dokumentasi teknis, kebijakan dukungan, atau
panduan migrasi. Tautkan dokumen tersebut ketika pengguna memerlukan detail
lebih lanjut.


## 14. Kompatibilitas dan Deprecation

Nomor versi hanya membantu konsumen jika hubungan kompatibilitas antarversi
dijelaskan secara konsisten. Proyek harus menyatakan kontrak yang dijaga,
perubahan yang dapat memutus kompatibilitas, serta masa transisi ketika fitur
atau versi akan dihentikan.

### 14.1 Kontrak kompatibilitas

Tentukan permukaan yang termasuk kontrak kompatibilitas, misalnya API publik,
format konfigurasi, format file, protokol, perilaku CLI, atau persyaratan
runtime. Jelaskan lingkungan dan rentang versi yang didukung.

Klaim backward compatibility atau forward compatibility harus menyebutkan
cakupannya. Jangan menyatakan kompatibilitas secara umum jika hanya berlaku
untuk subset fitur, jenis data, atau kombinasi versi tertentu.

### 14.2 Kebijakan perubahan tidak kompatibel

Breaking change harus:
- diidentifikasi sebelum rilis;
- diklasifikasikan sesuai skema versioning yang digunakan;
- dijelaskan dampaknya terhadap konsumen;
- disertai langkah migrasi atau alternatif jika diperlukan;
- diuji terhadap kombinasi versi yang dinyatakan didukung.

Kenaikan versi MAJOR pada SemVer mengomunikasikan perubahan kontrak, tetapi
tidak menggantikan kebutuhan dokumentasi migrasi. Untuk skema non-SemVer,
proyek harus menyediakan mekanisme komunikasi yang sama jelasnya.

### 14.3 Deprecation

Deprecation menandakan bahwa fitur atau antarmuka masih tersedia tetapi tidak
lagi direkomendasikan dan dapat dihapus pada masa mendatang. Pemberitahuan
deprecation sebaiknya mencakup:
- fitur, API, atau perilaku yang terdampak;
- alasan penghentian;
- alternatif yang direkomendasikan;
- versi ketika deprecation diumumkan;
- perkiraan waktu atau kriteria penghapusan jika telah ditentukan;
- panduan migrasi dan dampak bagi konsumen.

Jangan menandai fitur sebagai deprecated tanpa menyediakan informasi yang
cukup agar konsumen dapat mengambil tindakan. Jika tidak ada alternatif,
jelaskan kondisi dan alasan tersebut.

### 14.4 Penghapusan dan akhir dukungan

Penghapusan fitur deprecated harus mengikuti kebijakan kompatibilitas dan
versioning proyek. Jika tanggal penghapusan belum dapat dipastikan, jangan
menjanjikan tanggal tertentu; nyatakan kriteria atau mekanisme pemberitahuan
yang akan digunakan.

Akhir dukungan (EOL) berbeda dari deprecation. Deprecation berkaitan dengan
fitur atau antarmuka, sedangkan EOL berkaitan dengan berakhirnya pemeliharaan
atau dukungan suatu versi atau produk. Pengumuman EOL harus menjelaskan
cakupan, tanggal efektif, konsekuensi, dan jalur peningkatan jika tersedia.

### 14.5 Matriks kompatibilitas

Produk yang melibatkan beberapa komponen, klien, server, plugin, atau format
data sebaiknya menyediakan matriks kompatibilitas apabila kombinasi versi
tidak dapat disimpulkan secara sederhana. Matriks harus menyebutkan kombinasi
yang didukung, tidak didukung, atau belum diverifikasi.

Jangan mengklaim kombinasi versi didukung hanya karena masing-masing komponen
berhasil berjalan secara terpisah. Verifikasi integrasi diperlukan jika
kompatibilitas antar-komponen merupakan bagian dari kontrak.


## 15. Otomasi dan Verifikasi

Otomasi dapat mengurangi kesalahan penetapan versi dan menjaga konsistensi
antara sumber, metadata, artefak, serta catatan rilis. Otomasi harus
menerapkan kebijakan proyek yang telah ditetapkan, bukan menjadi pengganti
keputusan kompatibilitas yang memerlukan penilaian manusia.

### 15.1 Validasi format versi

Jika memungkinkan, gunakan parser atau validator yang sesuai dengan skema
yang dipilih. Validasi setidaknya harus memeriksa:
- format dan karakter yang diizinkan;
- jumlah dan jenis komponen;
- aturan leading zero dan identifier;
- validitas prerelease serta build metadata;
- aturan perbandingan dan urutan versi.

Jangan memvalidasi SemVer hanya dengan pola teks yang memeriksa tiga kelompok
angka. Implementasi harus menangani aturan SemVer 2.0.0 secara lengkap.

### 15.2 Pemeriksaan konsistensi

Pipeline build atau release sebaiknya memeriksa kesesuaian versi pada sumber
kebenaran, manifest, metadata aplikasi, paket, artefak, tag, dan catatan rilis
yang relevan. Pemetaan format khusus platform harus diverifikasi sesuai aturan
yang didokumentasikan.

Pemeriksaan juga dapat memastikan bahwa:
- versi rilis belum pernah digunakan untuk isi yang berbeda;
- versi baru memenuhi aturan kenaikan dari versi sebelumnya;
- prerelease tidak diterbitkan sebagai rilis stabil secara tidak sengaja;
- identitas build dan sumber kode dapat ditelusuri;
- artefak yang dihasilkan sesuai dengan versi yang diumumkan.

### 15.3 Integrasi dengan CI/CD

CI/CD dapat membantu membentuk versi pengembangan, memvalidasi metadata,
menghasilkan changelog, dan menyiapkan artefak rilis. Hak untuk menerbitkan
atau mempromosikan rilis harus mengikuti kontrol akses dan persetujuan proyek.

Pipeline tidak boleh mengubah nomor versi publik secara tidak terduga hanya
karena urutan build atau pengulangan job. Proses rebuild harus mempertahankan
keterlacakan dan membedakan artefak apabila hasilnya tidak identik.

### 15.4 Verifikasi sebelum publikasi

Sebelum rilis diterbitkan, lakukan pemeriksaan yang relevan terhadap:
1. kesesuaian versi dengan skema dan aturan kenaikan;
2. konsistensi versi di seluruh metadata dan artefak;
3. ketepatan changelog dan catatan rilis;
4. kompatibilitas yang dijanjikan dan dokumentasi breaking changes;
5. identitas sumber, konfigurasi, dan hasil build;
6. keberhasilan pemeriksaan kualitas serta pengujian yang diwajibkan proyek.

Kriteria pengujian dan persetujuan rilis ditetapkan oleh kebijakan proyek;
bagian ini hanya menegaskan bahwa klaim versi dan kompatibilitas harus dapat
diverifikasi.

### 15.5 Penanganan kegagalan

Jika validasi versi atau konsistensi gagal, pipeline sebaiknya menghentikan
publikasi dan memberikan pesan yang menunjukkan sumber ketidaksesuaian.
Perbaiki sumber atau aturan pembentukan versi, kemudian jalankan ulang
verifikasi.

Jangan melewati pemeriksaan hanya untuk menyelesaikan rilis tanpa penilaian
risiko dan persetujuan yang sesuai. Pengecualian harus dicatat dan dapat
ditelusuri.


## 16. Adopsi dan Pengecualian

Penerapan pedoman harus mempertimbangkan kondisi awal proyek, ekosistem
teknologi, dan kebutuhan konsumen. Tujuannya bukan memaksakan satu skema
kepada semua proyek, melainkan memastikan bahwa keputusan versioning
terdokumentasi, konsisten, dan dapat dipahami.

### 16.1 Adopsi pada proyek baru

Proyek baru sebaiknya menetapkan kebijakan versioning sebelum rilis pertama
yang digunakan oleh konsumen. Kebijakan tersebut sekurang-kurangnya
menentukan:
- objek yang diberi versi dan skema untuk masing-masing objek;
- makna komponen versi dan aturan kenaikannya;
- kontrak kompatibilitas yang dijaga;
- sumber kebenaran dan representasi versi pada artefak;
- penggunaan prerelease dan identitas build;
- format changelog serta informasi rilis;
- proses validasi dan persetujuan publikasi.

Keputusan ini dapat dicatat dalam dokumentasi proyek atau berkas kebijakan
yang menjadi acuan tim.

### 16.2 Adopsi pada proyek yang sudah berjalan

Proyek yang telah memiliki riwayat versi tidak harus mengganti skema secara
mendadak. Lakukan inventarisasi terhadap format versi, tag, artefak,
dependensi, dan ekspektasi konsumen yang sudah ada.

Jika skema lama masih dapat digunakan secara konsisten, proyek dapat
mempertahankannya sambil memperjelas aturan yang sebelumnya belum
terdokumentasi. Jika migrasi diperlukan, dokumentasikan pemetaan versi lama
dan baru, titik transisi, serta dampaknya terhadap tool dan konsumen.

Jangan menerbitkan ulang versi historis dengan makna atau isi berbeda untuk
membuat riwayat tampak seragam.

### 16.3 Pengecualian

Pengecualian dapat diberikan apabila aturan tertentu tidak sesuai dengan
batasan platform, ekosistem, produk, atau kebutuhan operasional. Pengecualian
harus dibatasi pada bagian yang benar-benar diperlukan dan tidak boleh
menghilangkan keterlacakan versi.

Catat setidaknya:
- aturan yang tidak diterapkan;
- alasan dan konteks pengecualian;
- risiko atau konsekuensi terhadap pengguna dan kompatibilitas;
- mekanisme alternatif untuk menjaga konsistensi;
- pihak atau peran yang menyetujui;
- kondisi peninjauan ulang atau berakhirnya pengecualian, jika relevan.

### 16.4 Peninjauan kebijakan

Kebijakan versioning perlu ditinjau ketika kontrak publik, model distribusi,
arsitektur komponen, ekosistem, atau kebutuhan kompatibilitas berubah secara
signifikan. Perubahan kebijakan harus dikomunikasikan kepada pihak yang
menggunakan atau bergantung padanya.

Pembaruan pedoman proyek tidak boleh mengubah makna versi yang telah
diterbitkan secara retroaktif. Jika perubahan skema diperlukan, perlakukan
sebagai transisi yang terdokumentasi dan pertahankan kemampuan menelusuri
riwayat sebelumnya.

### 16.5 Prinsip akhir

Apapun skema yang dipilih, nomor versi harus memiliki makna yang jelas,
diterapkan secara konsisten, dapat ditelusuri ke sumber dan artefak, serta
tidak menjanjikan kompatibilitas yang tidak benar-benar dipelihara. Jika
pengguna harus menebak arti versi atau dampak pembaruan, kebijakan versioning
belum cukup terdokumentasi.

---

## Riwayat Perubahan

### Versi 0.1.0

- **Baru:** membuat kerangka awal pedoman versioning software dan tools.
- **Status:** ditetapkan sebagai baseline awal aktif setelah dokumen disetujui dan digabungkan ke `main` melalui PR #9 pada 2 Januari 2027.
