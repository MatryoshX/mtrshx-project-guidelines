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
dianggap stabil. Proyek dapat melakukan perubahan tidak kompatibel pada MINOR
selama fase ini, tetapi harus mengomunikasikannya dengan jelas.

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
