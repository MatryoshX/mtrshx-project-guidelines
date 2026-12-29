# Native Desktop Implementation Guidelines

Versi 0.1.0 | 29 Desember 2026\
Status: Draf — dalam pengembangan\
Lisensi: CC BY 4.0, kecuali dinyatakan lain

## Daftar Isi

1. [Pendahuluan](#1-pendahuluan)
2. [Platform Architecture and Compatibility](#2-platform-architecture-and-compatibility)
3. [Native Platform Integration](#3-native-platform-integration)
4. [Application Architecture](#4-application-architecture)
5. [Application Lifecycle and State Management](#5-application-lifecycle-and-state-management)
6. [Window Management and Multi-Window Support](#6-window-management-and-multi-window-support)
7. [Input Handling and Interaction](#7-input-handling-and-interaction)
8. [File System and Data Management](#8-file-system-and-data-management)
9. [Security and Privacy](#9-security-and-privacy)
10. [Performance and Resource Management](#10-performance-and-resource-management)
11. [Accessibility and Internationalization](#11-accessibility-and-internationalization)
12. [Operating System Integration](#12-operating-system-integration)
13. [Packaging, Distribution, and Installation](#13-packaging-distribution-and-installation)
14. [Updates, Maintenance, and Backward Compatibility](#14-updates-maintenance-and-backward-compatibility)
15. [Testing and Quality Assurance](#15-testing-and-quality-assurance)
16. [Documentation and Implementation Compliance](#16-documentation-and-implementation-compliance)

- [Referensi](#referensi)

---

## 1. Pendahuluan

### 1.1 Tujuan

Native Desktop Implementation Guidelines menetapkan persyaratan dan rekomendasi teknis untuk merancang, membangun, menguji, mendistribusikan, serta memelihara aplikasi desktop native.

Tujuan dokumen ini adalah membantu tim menghasilkan aplikasi desktop yang:

- Berjalan secara andal pada sistem operasi dan konfigurasi yang secara resmi didukung.
- Mengintegrasikan kemampuan sistem operasi melalui batas integrasi yang jelas dan aman.
- Memiliki arsitektur yang dapat dipelihara tanpa mengikat logika inti pada satu platform.
- Mengelola siklus hidup aplikasi, proses, jendela, sumber daya, dan data secara benar.
- Menghormati keamanan, privasi, aksesibilitas, dan konvensi platform.
- Dapat dibangun, diuji, dipaketkan, didistribusikan, dan diperbarui secara konsisten.

Pedoman ini berorientasi pada keputusan implementasi. Pedoman ini tidak mewajibkan satu bahasa pemrograman, framework, toolkit UI, atau pola arsitektur tertentu. Pemilihan teknologi harus didasarkan pada kebutuhan produk, kemampuan platform, dukungan pemeliharaan, dan risiko teknis yang dapat dijelaskan.

### 1.2 Cakupan

Dokumen ini berlaku untuk aplikasi desktop yang dirancang untuk berjalan langsung pada sistem operasi desktop, dengan Windows, macOS, dan Linux sebagai platform sasaran utama.

Cakupan teknisnya meliputi:

- Penetapan platform, versi minimum sistem operasi, arsitektur prosesor, dan batas kompatibilitas.
- Pemisahan logika lintas platform dari implementasi khusus sistem operasi.
- Penggunaan API native, layanan sistem, library, binding, dan antarmuka antarbahasa.
- Arsitektur aplikasi, pengelolaan dependensi, serta batas tanggung jawab antarmodul.
- Integrasi dengan siklus hidup proses dan aplikasi, pengelolaan jendela, input, serta sumber daya.
- Akses ke sistem berkas, penyimpanan lokal, konfigurasi, dan data aplikasi.
- Keamanan, privasi, performa, aksesibilitas, dan lokalisasi pada lingkungan desktop.
- Integrasi OS, packaging, distribusi, instalasi, pembaruan, dan kompatibilitas versi.
- Pengujian otomatis dan manual pada platform serta konfigurasi yang didukung.

Ketentuan universal berlaku pada seluruh platform dalam cakupan. Ketentuan khusus Windows, macOS, atau Linux berlaku ketika fitur atau perilaku yang dibahas memang tersedia atau relevan pada platform tersebut. Ketentuan bersyarat berlaku hanya jika aplikasi menggunakan kemampuan, layanan, atau model distribusi terkait.

### 1.3 Di luar cakupan

Dokumen ini tidak dimaksudkan untuk menggantikan pedoman lain atau menjadi spesifikasi lengkap bagi seluruh aspek pengembangan perangkat lunak.

Hal-hal berikut berada di luar cakupan utama:

- Prinsip visual, komposisi, tipografi, warna, pola interaksi, dan keputusan desain UI/UX. Acuannya adalah **UI/UX Design Guidelines**.
- Praktik umum penulisan kode, penamaan, format, Git, workflow repository, dan CI/CD yang tidak khusus desktop. Acuannya adalah **Coding and Git Guidelines**.
- Implementasi web, mobile, embedded, server, atau layanan cloud yang tidak menjadi bagian dari aplikasi desktop.
- Panduan penggunaan bahasa pemrograman atau framework tertentu secara menyeluruh.
- Kebijakan operasional atau keputusan arsitektur yang hanya berlaku untuk satu produk atau repository.

Aplikasi desktop tetap harus mengikuti pedoman lain yang relevan. Jika satu topik telah diatur secara memadai pada dokumen acuan lain, dokumen ini sebaiknya merujuk ke sana dan hanya menambahkan persyaratan yang memang khas bagi lingkungan desktop.

### 1.4 Sasaran pembaca

Dokumen ini ditujukan kepada pihak yang terlibat dalam rekayasa dan pemeliharaan aplikasi desktop, termasuk:

- Software Engineers dan Desktop Application Developers.
- Application dan System Architects.
- Platform atau Native API Engineers.
- QA Engineers dan pihak yang bertanggung jawab atas pengujian.
- Release dan Build Engineers.
- Technical Leads serta pihak yang meninjau keputusan implementasi.

Pembaca diharapkan memahami dasar rekayasa perangkat lunak dan memiliki atau dapat memperoleh pengetahuan khusus mengenai sistem operasi yang menjadi target aplikasi.

### 1.5 Istilah dan ketentuan normatif

Istilah normatif digunakan untuk membedakan kewajiban dari rekomendasi dan pilihan implementasi. Maknanya mengikuti BCP 14, yaitu RFC 2119 dan RFC 8174:

| Istilah | Padanan bahasa Indonesia | Makna |
|---|---|---|
| MUST | Harus / wajib | Persyaratan yang wajib dipenuhi dalam cakupan penerapannya. |
| MUST NOT | Tidak boleh | Larangan mutlak dalam cakupan penerapannya. |
| SHOULD | Sebaiknya | Rekomendasi kuat. Penyimpangan memerlukan alasan yang dapat dipertanggungjawabkan dan pertimbangan dampak. |
| SHOULD NOT | Sebaiknya tidak | Praktik yang sebaiknya dihindari, kecuali terdapat alasan kontekstual yang jelas. |
| MAY | Boleh (opsional) | Pilihan yang bersifat opsional. |

Kata kunci bahasa Inggris tersebut membawa makna normatif ketika ditulis dengan huruf kapital dan digunakan untuk menyatakan persyaratan. Padanan bahasa Indonesia pada tabel juga membawa kekuatan normatif yang sama ketika digunakan untuk menyatakan ketentuan. Penggunaan kata yang sama dalam uraian nonnormatif tidak otomatis menjadi ketentuan normatif.

Setiap ketentuan dalam dokumen ini dapat memiliki salah satu dari tiga tingkat cakupan:

1. **Universal:** berlaku untuk semua aplikasi desktop dalam cakupan, terlepas dari sistem operasi atau teknologi yang digunakan.
2. **Platform-specific:** berlaku hanya pada sistem operasi atau lingkungan yang disebutkan secara eksplisit.
3. **Conditional:** berlaku apabila aplikasi menggunakan fitur, API, layanan, model distribusi, atau kemampuan tertentu.

Ketentuan khusus platform tidak boleh ditafsirkan sebagai persyaratan lintas platform. Jika suatu ketentuan tidak relevan, implementer harus dapat menjelaskan alasan ketidakberlakuannya. Penyimpangan dari SHOULD atau SHOULD NOT harus didokumentasikan ketika berdampak pada keamanan, kompatibilitas, pemeliharaan, atau pengalaman pengguna. Ketentuan MUST dan MUST NOT tidak berubah menjadi opsional hanya karena sulit dipenuhi.

## 2. Platform Architecture and Compatibility

Aplikasi desktop harus menetapkan platform dan lingkungan eksekusi yang benar-benar didukung. Klaim lintas platform tidak cukup didasarkan pada kemampuan framework untuk melakukan kompilasi; perilaku aplikasi harus divalidasi pada setiap platform yang dinyatakan didukung.

### 2.1 Definisi Platform yang Didukung

Setiap proyek MUST menetapkan daftar platform yang didukung secara eksplisit, sekurang-kurangnya mencakup:

- Sistem operasi dan edisi atau keluarga distribusi yang relevan.
- Versi minimum sistem operasi atau baseline lingkungan yang didukung.
- Arsitektur prosesor dan jenis artefak yang disediakan.
- Persyaratan runtime, library sistem, atau komponen eksternal.
- Fitur yang tidak tersedia atau memiliki batasan pada platform tertentu.

Daftar tersebut SHOULD dipelihara sebagai matriks kompatibilitas pada dokumentasi proyek. Istilah seperti “mendukung Windows”, “mendukung macOS”, atau “mendukung Linux” tidak cukup spesifik untuk menjadi pernyataan kompatibilitas yang dapat diuji.

### 2.2 Versi Minimum dan Kebijakan Dukungan

Versi minimum sistem operasi MUST dipilih berdasarkan kebutuhan API, dukungan toolchain, kebijakan keamanan, dan kemampuan pengujian proyek. Versi minimum tidak boleh ditentukan hanya karena merupakan versi terbaru pada saat pengembangan dimulai.

Proyek SHOULD:

- Menjelaskan alasan pemilihan baseline dukungan.
- Menetapkan kebijakan untuk menghentikan dukungan terhadap versi lama.
- Memeriksa perubahan kompatibilitas sebelum menaikkan baseline.
- Menguji perilaku pada baseline minimum dan versi yang lebih baru yang menjadi target rilis.
- Menghindari penggunaan API yang lebih baru tanpa pemeriksaan ketersediaan atau fallback yang sesuai.

Jika dukungan terhadap suatu versi dihentikan, perubahan tersebut MUST dikomunikasikan dalam catatan rilis dan dokumentasi persyaratan sistem.

### 2.3 Arsitektur Prosesor dan ABI

Aplikasi MUST membedakan artefak berdasarkan arsitektur prosesor atau ABI jika binary, native library, atau dependensinya tidak kompatibel satu sama lain.

Pertimbangan umum mencakup:

- x86-64 dan ARM64, jika keduanya menjadi target.
- ABI, calling convention, alignment, dan format binary yang digunakan oleh native component.
- Ketersediaan library sistem dan dependensi pihak ketiga untuk setiap arsitektur.
- Perbedaan kemampuan instruksi CPU yang dapat memengaruhi kompatibilitas.
- Strategi distribusi artefak terpisah, universal binary, atau mekanisme kompatibilitas yang didukung platform.

Aplikasi MUST NOT mengasumsikan bahwa binary atau native dependency untuk satu arsitektur dapat digunakan pada arsitektur lain. Pemeriksaan arsitektur dan pemilihan komponen yang sesuai harus dilakukan secara eksplisit pada tahap build atau runtime sesuai kebutuhan.

### 2.4 Variasi Lingkungan Sistem Operasi

**Windows**

Implementasi SHOULD memperhitungkan perbedaan versi Windows, arsitektur, kebijakan keamanan, hak akses pengguna, serta ketersediaan API. Aplikasi MUST NOT mengasumsikan bahwa semua pengguna memiliki hak administrator atau bahwa semua edisi Windows menyediakan kemampuan yang sama.

**macOS**

Implementasi SHOULD memperhitungkan versi macOS, arsitektur Apple silicon dan Intel apabila keduanya didukung, kebijakan keamanan platform, serta persyaratan penandatanganan dan distribusi. Aplikasi MUST membedakan kebutuhan runtime dari kebutuhan distribusi dan izin sistem.

**Linux**

Dukungan Linux MUST menyatakan batas lingkungan yang relevan, misalnya distribusi atau baseline library sistem, arsitektur, dan format paket. Proyek SHOULD mempertimbangkan variasi desktop environment, display server (Wayland atau X11), sistem init, serta ketersediaan library dan portal desktop. Aplikasi MUST NOT mengasumsikan satu distribusi, desktop environment, atau display server berlaku untuk seluruh pengguna Linux.

Jika variasi Linux yang didukung tidak dapat dinyatakan satu per satu, proyek SHOULD menetapkan baseline kompatibilitas yang dapat diuji, misalnya versi minimum library sistem atau lingkungan runtime yang dikemas bersama aplikasi.

### 2.5 Abstraksi dan Deteksi Kemampuan

Logika inti aplikasi SHOULD menggunakan abstraksi untuk kemampuan yang berbeda antarplatform. Abstraksi harus mencerminkan kebutuhan aplikasi, bukan sekadar menyalin seluruh API sistem operasi ke lapisan umum.

Aplikasi MUST memeriksa ketersediaan kemampuan sebelum menggunakannya apabila dukungan dapat berbeda menurut versi OS, konfigurasi, izin, atau lingkungan runtime. Deteksi kemampuan lebih tepat daripada mengandalkan nama OS saja ketika fitur dapat dinonaktifkan atau tidak tersedia pada konfigurasi tertentu.

Jika kemampuan tidak tersedia, aplikasi MUST memberikan perilaku alternatif yang aman atau menyatakan keterbatasan secara jelas. Aplikasi MUST NOT diam-diam menganggap operasi berhasil ketika platform tidak menyediakan kemampuan tersebut.

### 2.6 Ketergantungan dan Kompatibilitas

Setiap native dependency MUST memiliki tujuan, sumber, versi atau rentang versi, lisensi, platform, dan arsitektur yang diketahui. Dependensi yang tidak lagi dipelihara atau tidak memiliki jalur pembaruan keamanan SHOULD dihindari.

Proyek SHOULD:

- Mengunci atau membatasi versi dependensi untuk build yang dapat direproduksi.
- Memeriksa kompatibilitas dependensi sebelum upgrade.
- Menghindari ketergantungan pada komponen sistem yang tidak dijamin tersedia oleh baseline dukungan.
- Menyediakan pemeriksaan build untuk mendeteksi dependensi yang hilang atau salah arsitektur.
- Meninjau konsekuensi ABI dan binary compatibility ketika memperbarui native component.

Detail pengelolaan dependensi umum tetap mengikuti Coding and Git Guidelines; bagian ini hanya menetapkan pertimbangan kompatibilitas desktop.

### 2.7 Matriks Kompatibilitas dan Validasi

Matriks kompatibilitas SHOULD mencatat paling sedikit:

| Dimensi | Informasi yang dicatat |
|---|---|
| OS | Nama platform, edisi/distribusi, dan versi minimum |
| Arsitektur | x86-64, ARM64, atau arsitektur lain yang dinyatakan didukung |
| Runtime | Runtime atau library sistem yang diwajibkan |
| Integrasi | API atau kemampuan platform yang digunakan |
| Distribusi | Format paket atau kanal distribusi yang didukung |
| Validasi | Lingkungan yang benar-benar diuji dan hasil pengujiannya |

Status “didukung” MUST dibedakan dari “secara teori dapat dijalankan” dan “belum diuji”. Pengujian pada satu platform tidak dapat dijadikan bukti kompatibilitas untuk platform lain.

## 3. Native Platform Integration

Integrasi native memungkinkan aplikasi menggunakan kemampuan sistem operasi atau komponen yang tidak disediakan secara langsung oleh lapisan aplikasi umum. Integrasi tersebut harus memiliki batas yang jelas agar ketergantungan platform tidak menyebar ke seluruh kode aplikasi.

### 3.1 Batas Integrasi Platform

Aplikasi SHOULD menempatkan akses ke API khusus OS di dalam modul, adapter, atau lapisan integrasi platform yang terdefinisi.

Batas integrasi tersebut MUST:

- Menyatakan kemampuan yang disediakan dan kontrak pemanggilannya.
- Menentukan format data, nilai balik, dan kondisi kegagalan.
- Menetapkan kepemilikan serta masa hidup resource native.
- Menjelaskan kebutuhan thread atau execution context.
- Menangani perbedaan kemampuan antarplatform secara eksplisit.

Logika domain MUST NOT bergantung langsung pada detail implementasi API Windows, macOS, atau Linux jika kebutuhan yang sama dapat dinyatakan melalui kontrak yang stabil. Namun, abstraksi tidak perlu dibuat untuk API yang memang hanya relevan pada satu fitur khusus platform.

### 3.2 Pemilihan API dan Komponen Native

API native SHOULD dipilih berdasarkan dokumentasi resmi platform, status dukungan, kompatibilitas versi, keamanan, dan kemampuan pemeliharaan.

Sebelum mengadopsi API atau library native, implementer MUST memeriksa:

- Platform dan versi minimum yang didukung.
- Status API: tersedia, deprecated, dibatasi, atau memerlukan entitlement/permission.
- Arsitektur binary dan ABI yang diperlukan.
- Model thread, callback, dan event yang diwajibkan.
- Aturan ownership, allocation, release, dan error handling.
- Ketentuan distribusi, signing, sandboxing, dan lisensi yang relevan.

API yang deprecated SHOULD diganti dengan alternatif yang didukung apabila penggantian memungkinkan tanpa menimbulkan risiko yang tidak sebanding. Jika tetap digunakan, alasan dan rencana migrasinya SHOULD dicatat.

### 3.3 FFI, Binding, dan Interoperabilitas

Jika aplikasi menggunakan Foreign Function Interface (FFI), binding, plugin native, atau interoperabilitas antarbahasa, batas tersebut MUST diperlakukan sebagai boundary yang dapat gagal.

Implementasi MUST memastikan:

- Tipe data dan layout struktur sesuai dengan ABI yang dituju.
- Calling convention dan signature fungsi cocok dengan deklarasi native.
- String, buffer, dan data berukuran variabel memiliki encoding serta panjang yang jelas.
- Ownership memori tidak ambigu antara pemanggil dan penerima.
- Resource native dilepas tepat satu kali sesuai kontrak API.
- Callback tidak dipanggil setelah objek atau konteks terkait dihancurkan.
- Error native dipetakan ke bentuk error aplikasi tanpa menghilangkan informasi diagnostik yang diperlukan.

Data yang melintasi boundary native MUST divalidasi. Aplikasi MUST NOT menganggap pointer, handle, ukuran buffer, atau nilai dari native component selalu valid.

### 3.4 Pengelolaan Resource dan Masa Hidup

Setiap handle, pointer, object reference, file descriptor, callback registration, atau resource native MUST memiliki aturan ownership dan release yang jelas.

Implementasi SHOULD menggunakan mekanisme pengelolaan resource yang sesuai dengan bahasa dan platform, seperti RAII, scope-bound cleanup, atau wrapper yang menjamin disposal. Pelepasan resource harus tetap dilakukan pada jalur error dan pembatalan operasi.

Aplikasi MUST NOT:

- Menggunakan handle setelah dilepas atau invalid.
- Melepaskan resource yang bukan miliknya tanpa kontrak eksplisit.
- Membiarkan callback mengakses state yang telah dihancurkan.
- Menganggap garbage collection otomatis mengelola resource native kecuali binding secara eksplisit menjamin perilaku tersebut.

### 3.5 Threading dan Event Boundary

API native MUST dipanggil pada thread atau execution context yang diwajibkan oleh dokumentasi platform. Operasi yang berpotensi memblokir UI thread SHOULD dipindahkan ke worker thread atau mekanisme asynchronous yang sesuai.

Implementasi callback dan event MUST mempertimbangkan:

- Sinkronisasi akses ke state bersama.
- Pembatalan dan penghentian callback.
- Reentrancy dan urutan event.
- Pengiriman hasil kembali ke thread yang benar.
- Penanganan callback yang datang setelah permintaan dibatalkan atau objek pemilik tidak lagi aktif.

Aplikasi MUST NOT mengakses komponen UI dari thread yang tidak diizinkan oleh toolkit atau OS terkait.

### 3.6 Penanganan Error dan Fallback

Kegagalan API native MUST diterjemahkan menjadi hasil yang dapat ditangani oleh lapisan aplikasi. Informasi diagnostik seperti kode error sistem, operasi yang gagal, dan konteks platform SHOULD dipertahankan tanpa membocorkan data sensitif.

Fallback hanya boleh digunakan apabila perilakunya aman dan tidak mengubah jaminan penting seperti keamanan, integritas data, atau konsistensi. Jika tidak ada fallback yang setara, aplikasi MUST melaporkan bahwa kemampuan tersebut tidak tersedia atau operasi gagal.

Aplikasi MUST NOT menyamarkan kegagalan integrasi native sebagai keberhasilan. Kegagalan permission, resource, versi API, dan kondisi lingkungan SHOULD dapat dibedakan untuk memudahkan diagnosis.

### 3.7 Isolasi Implementasi Khusus Platform

Implementasi khusus platform SHOULD ditempatkan pada modul atau file yang mudah diidentifikasi, misalnya adapter Windows, macOS, dan Linux. Pemilihan implementasi dapat dilakukan saat build atau runtime sesuai kebutuhan dan kemampuan toolchain.

Kode bersama MUST NOT melakukan pemeriksaan platform berulang di banyak tempat apabila keputusan tersebut dapat dipusatkan pada satu boundary. Sebaliknya, implementer MUST NOT memaksakan satu abstraksi lintas platform apabila perilaku native memang berbeda secara mendasar dan abstraksi tersebut menyembunyikan batasan penting.

Perbedaan platform yang memengaruhi perilaku produk, keamanan, atau dukungan fitur SHOULD didokumentasikan dan diuji pada platform terkait.

## 4. Application Architecture

Arsitektur aplikasi harus membuat tanggung jawab, dependensi, dan batas integrasi dapat dipahami. Tujuannya bukan mewajibkan pola arsitektur tertentu, melainkan mencegah ketergantungan yang tidak terkendali antara logika inti, antarmuka, infrastruktur, dan sistem operasi.

### 4.1 Pemisahan Tanggung Jawab

Aplikasi SHOULD memisahkan tanggung jawab berdasarkan fungsi dan alasan perubahan. Pemisahan dapat diwujudkan melalui layer, module, package, component, atau pendekatan lain yang sesuai dengan bahasa dan skala proyek.

Secara konseptual, tanggung jawab dapat mencakup:

- **Presentation:** menampilkan state dan meneruskan tindakan pengguna.
- **Application:** mengoordinasikan use case dan alur kerja aplikasi.
- **Domain:** memuat aturan bisnis dan konsep inti yang tidak bergantung pada UI atau OS.
- **Infrastructure:** menyediakan implementasi penyimpanan, komunikasi, logging, dan layanan teknis.
- **Platform integration:** mengakses API serta kemampuan khusus sistem operasi.

Tidak semua aplikasi harus memiliki lima layer atau modul terpisah. Struktur harus sebanding dengan kompleksitas produk dan tidak boleh menambahkan lapisan kosong tanpa manfaat yang jelas.

### 4.2 Arah Dependensi

Arah dependensi MUST dirancang secara sadar. Logika inti SHOULD NOT bergantung langsung pada detail framework UI, database tertentu, atau API sistem operasi.

Jika domain atau application layer membutuhkan layanan eksternal, kontrak layanan SHOULD didefinisikan pada sisi yang membutuhkan, sedangkan implementasinya disediakan oleh infrastructure atau platform adapter.

Dependensi antarbagian MUST NOT membentuk siklus yang menghambat pengujian, pemahaman, atau perubahan. Jika siklus tidak dapat dihindari karena keterbatasan teknologi, batas dan dampaknya harus dijelaskan.

### 4.3 Composition Root dan Inisialisasi

Pembuatan objek utama, pemilihan implementasi platform, konfigurasi dependency, dan penyusunan graph dependensi SHOULD dipusatkan pada composition root atau mekanisme inisialisasi yang setara.

Composition root MUST menjadi tempat yang dapat ditelusuri untuk mengetahui implementasi layanan yang digunakan aplikasi. Modul domain MUST NOT mengambil dependensi global atau membuat koneksi infrastruktur tersembunyi yang menghindari kontrak dependensi.

Inisialisasi layanan yang gagal MUST menghasilkan kegagalan yang dapat didiagnosis. Aplikasi tidak boleh memasuki keadaan siap digunakan jika dependensi wajib belum berhasil diinisialisasi.

### 4.4 Modularitas dan Batas Antarmodul

Modul SHOULD memiliki tanggung jawab yang koheren, antarmuka publik yang terbatas, dan ketergantungan yang eksplisit.

Implementasi MUST menghindari:

- Modul serba guna yang menjadi tempat penampungan fungsi tidak terkait.
- Akses langsung ke state internal modul lain tanpa kontrak.
- Duplikasi sumber kebenaran untuk data atau konfigurasi yang sama.
- Ketergantungan siklik yang membuat perubahan kecil menyebar ke banyak modul.
- Abstraksi berlapis yang tidak memberikan pemisahan atau manfaat pengujian.

Batas modul dapat ditentukan berdasarkan domain, fitur, atau kemampuan teknis. Pemilihannya SHOULD mempertimbangkan kemungkinan perubahan, kepemilikan data, kebutuhan pengujian, dan dependensi platform.

### 4.5 Pengelolaan State dan Alur Data

Arsitektur MUST menetapkan sumber kebenaran untuk state penting dan menentukan bagaimana perubahan state mengalir antarbagian aplikasi.

State yang dimiliki satu fitur SHOULD dikelola sedekat mungkin dengan pemiliknya. State bersama hanya boleh diekspos melalui kontrak yang jelas dan tidak boleh menjadi tempat penyimpanan global tanpa batas.

Aplikasi SHOULD membedakan state sementara antarmuka, state proses/use case, konfigurasi, dan data persisten. Data yang perlu bertahan setelah aplikasi ditutup MUST disimpan melalui mekanisme persistence yang sesuai; state tampilan tidak boleh dianggap sebagai penyimpanan permanen.

### 4.6 Konfigurasi dan Environment

Konfigurasi MUST memiliki sumber, prioritas, validasi, dan perilaku default yang jelas. Nilai konfigurasi yang tidak valid MUST ditangani secara eksplisit; aplikasi MUST NOT diam-diam menggantinya dengan nilai yang dapat mengubah keamanan atau integritas operasi.

Konfigurasi yang berbeda antara development, testing, dan production SHOULD dipisahkan tanpa menyisipkan rahasia ke dalam binary, source code, atau file konfigurasi yang didistribusikan secara publik.

Perbedaan konfigurasi platform SHOULD diisolasi pada lapisan konfigurasi atau adapter yang sesuai, bukan tersebar sebagai konstanta dan percabangan yang sulit ditelusuri.

### 4.7 Operasi Asinkron dan Pekerjaan Latar Belakang

Operasi yang dapat memblokir respons UI atau membutuhkan waktu tidak pasti SHOULD dijalankan secara asynchronous atau pada worker yang sesuai. Arsitektur MUST menetapkan bagaimana hasil, error, pembatalan, dan progres operasi dikembalikan ke pemiliknya.

Pekerjaan latar belakang MUST memiliki batas masa hidup dan kebijakan penghentian yang jelas. Operasi tidak boleh terus berjalan dengan mengakses objek UI atau state yang sudah tidak valid.

Untuk operasi yang mengubah data, implementasi SHOULD mempertimbangkan konsistensi, idempotensi, pembatalan, dan pemulihan apabila aplikasi ditutup atau proses dihentikan di tengah pekerjaan.

### 4.8 Observability dan Diagnostik Arsitektur

Aplikasi SHOULD menyediakan logging dan diagnostik yang membantu mengidentifikasi kegagalan antar-layer, kegagalan integrasi platform, dan masalah konfigurasi.

Logging MUST menghindari penyimpanan rahasia, kredensial, token, atau isi data sensitif. Informasi diagnostik SHOULD menyertakan konteks teknis yang cukup, seperti nama operasi, modul, platform, dan kode error, tanpa membocorkan data pengguna.

Mekanisme observability harus sesuai dengan kebutuhan produk. Aplikasi desktop tidak otomatis memerlukan layanan telemetry jarak jauh; pengumpulan data eksternal harus memiliki dasar, transparansi, dan kontrol yang sesuai.

### 4.9 Prinsip Proporsionalitas Arsitektur

Pola seperti Clean Architecture, Hexagonal Architecture, MVVM, MVC, atau pendekatan modular lain MAY digunakan jika sesuai dengan kebutuhan aplikasi. Tidak ada satu pola yang diwajibkan untuk semua proyek.

Pemilihan pola SHOULD mempertimbangkan:

- Kompleksitas domain dan jumlah fitur.
- Jumlah platform dan variasi implementasi native.
- Kebutuhan pengujian dan penggantian dependensi.
- Ukuran tim serta kapasitas pemeliharaan.
- Biaya abstraksi dibanding manfaat yang diperoleh.

Arsitektur MUST cukup jelas untuk mendukung perubahan dan pengujian, tetapi SHOULD NOT menjadi lebih kompleks daripada masalah yang hendak diselesaikan.

## 5. Application Lifecycle and State Management

Aplikasi desktop harus mengelola masa hidup proses, jendela, layanan, dan data sebagai rangkaian keadaan yang terkoordinasi. Aplikasi tidak boleh mengasumsikan bahwa proses selalu berjalan tanpa gangguan atau bahwa pengguna selalu menutup aplikasi melalui satu jalur normal.

### 5.1 Model Siklus Hidup Aplikasi

Proyek MUST mendefinisikan keadaan utama siklus hidup aplikasi dan transisi yang diizinkan. Model dapat berbeda menurut framework dan OS, tetapi sekurang-kurangnya harus membedakan:

- **Starting:** proses dimulai dan dependensi awal sedang disiapkan.
- **Ready/Running:** aplikasi siap menerima pekerjaan dan interaksi.
- **Suspending/Background:** aplikasi atau sebagian fiturnya tidak aktif di foreground, jika konsep ini berlaku pada platform.
- **Shutting down:** aplikasi sedang menyelesaikan atau membatalkan pekerjaan dan melepaskan resource.
- **Terminated/Failed:** proses telah berakhir, baik secara normal maupun karena kegagalan.

Transisi keadaan MUST memiliki pemilik dan aturan yang jelas. Aplikasi MUST NOT menerima operasi yang membutuhkan layanan wajib sebelum inisialisasi layanan tersebut selesai.

### 5.2 Startup dan Inisialisasi

Urutan startup SHOULD memisahkan pekerjaan minimum yang diperlukan untuk menampilkan jendela utama dari pekerjaan tambahan yang dapat dilakukan setelah aplikasi siap.

Startup MUST:

- Memvalidasi konfigurasi dan dependensi wajib sebelum digunakan.
- Menangani kegagalan inisialisasi tanpa meninggalkan state setengah siap.
- Menghindari pemblokiran UI thread oleh operasi I/O atau pekerjaan berat.
- Menyediakan pesan atau diagnostik yang dapat ditindaklanjuti ketika startup gagal.
- Memastikan resource yang telah dibuat dibersihkan jika tahap berikutnya gagal.

Pekerjaan startup yang tidak wajib SHOULD ditunda atau dijalankan secara asynchronous. Aplikasi MUST NOT melaporkan status siap jika fungsi inti belum dapat dijalankan dengan aman.

### 5.3 Shutdown dan Terminasi

Aplikasi MUST memiliki prosedur shutdown yang terdefinisi untuk menutup layanan, menyelesaikan atau membatalkan pekerjaan, menyimpan state yang memang harus dipertahankan, dan melepaskan resource.

Prosedur shutdown SHOULD:

- Mencegah pekerjaan baru dimulai setelah shutdown dimulai.
- Membatalkan pekerjaan yang aman untuk dibatalkan.
- Memberi kesempatan terbatas pada operasi penting untuk menyelesaikan atau melakukan rollback.
- Menutup koneksi, handle, file, dan resource native sesuai ownership.
- Menghindari deadlock atau penantian tanpa batas.

Aplikasi MUST NOT mengandalkan callback shutdown sebagai satu-satunya mekanisme menjaga integritas data. Sistem operasi dapat menghentikan proses secara paksa, mengalami crash, atau kehilangan daya. Data penting harus dilindungi melalui strategi persistence yang tahan terhadap penghentian tak terduga.

### 5.4 Perilaku saat Aplikasi Tidak Aktif

Aplikasi SHOULD membedakan antara jendela yang tidak aktif, aplikasi yang berada di background, dan proses yang benar-benar dihentikan. Ketiganya tidak selalu memiliki arti yang sama pada setiap OS.

Ketika aplikasi kehilangan fokus atau berpindah ke background, aplikasi MUST mempertahankan konsistensi state. Pekerjaan yang boleh tetap berjalan harus ditentukan berdasarkan kebutuhan produk, kebijakan platform, penggunaan resource, dan ekspektasi pengguna.

Aplikasi MUST NOT menganggap bahwa timer, callback, atau pekerjaan background akan selalu berjalan tepat waktu ketika aplikasi tidak aktif. Mekanisme yang sensitif terhadap waktu harus memeriksa ulang kondisi aktual saat kembali aktif.

### 5.5 Pemulihan State dan Sesi

Aplikasi MAY menyediakan pemulihan sesi, misalnya memulihkan dokumen, tab, jendela, atau konteks kerja sebelumnya. Jika disediakan, data sesi MUST dibedakan dari data domain utama dan harus memiliki versi atau mekanisme validasi.

Pemulihan sesi SHOULD:

- Memvalidasi data sebelum digunakan.
- Menangani file atau resource yang sudah tidak tersedia.
- Menghindari pemulihan state yang tidak aman atau kedaluwarsa.
- Menyediakan jalur pemulihan yang tidak menghalangi startup apabila data sesi rusak.
- Menghormati pilihan pengguna untuk memulai sesi baru apabila relevan.

Aplikasi MUST NOT menyimpan rahasia atau data sensitif ke dalam state sesi tanpa perlindungan yang sesuai. Pemulihan sesi tidak boleh dianggap sebagai pengganti mekanisme backup atau penyimpanan data utama.

### 5.6 State yang Konsisten

State aplikasi MUST memiliki definisi, pemilik, dan aturan transisi yang dapat ditelusuri. Perubahan state yang saling terkait SHOULD dilakukan secara atomik atau melalui mekanisme yang menjaga konsistensi.

Aplikasi SHOULD membedakan:

- State sementara untuk presentasi.
- State proses yang hidup selama use case berjalan.
- State sesi yang dapat dipulihkan.
- Data persisten yang menjadi sumber kebenaran.
- State layanan atau koneksi yang bergantung pada lingkungan.

Jika state disimpan pada beberapa lokasi, proyek MUST menetapkan sumber kebenaran dan aturan sinkronisasinya. Konflik atau kegagalan sinkronisasi MUST ditangani secara eksplisit, bukan diselesaikan dengan memilih nilai secara diam-diam.

### 5.7 Single Instance dan Multiple Instance

Kebijakan jumlah instance MUST ditentukan berdasarkan kebutuhan produk. Aplikasi MAY mengizinkan beberapa proses, membatasi satu instance, atau menggunakan model campuran berdasarkan jenis dokumen atau operasi.

Jika aplikasi menerapkan single-instance behavior, implementasi MUST menangani kondisi ketika instance utama belum siap, sedang shutdown, atau tidak dapat dihubungi. Permintaan dari instance kedua MUST ditransfer melalui mekanisme IPC yang tervalidasi dan tidak boleh membuka akses tidak sah ke data atau kemampuan aplikasi.

Jika multiple instance didukung, aplikasi SHOULD mempertimbangkan konflik akses ke data bersama, file lock, sinkronisasi, dan kemungkinan dua proses mengubah data yang sama.

### 5.8 Crash Recovery dan Operasi yang Terputus

Aplikasi yang mengelola data penting SHOULD memiliki strategi pemulihan setelah crash atau penghentian tidak terduga. Strategi dapat mencakup transaksi, journal, temporary file, checkpoint, atau mekanisme lain yang sesuai dengan jenis data.

Operasi yang dapat terputus MUST memiliki hasil yang dapat ditentukan setelah aplikasi dijalankan kembali: selesai, belum dimulai, dapat diulang, atau memerlukan pemulihan. Operasi yang diulang SHOULD bersifat idempotent apabila memungkinkan.

Aplikasi MUST NOT menganggap file sementara atau penanda operasi sebagai bukti bahwa perubahan data utama telah berhasil disimpan. Status keberhasilan harus ditetapkan setelah mekanisme persistence mengonfirmasi hasilnya.

## 6. Window Management and Multi-Window Support

Jendela merupakan resource platform yang memiliki ukuran, posisi, state, ownership, dan siklus hidup. Implementasi harus mengikuti kemampuan toolkit dan OS, serta tidak mengasumsikan bahwa seluruh platform memiliki perilaku windowing yang identik.

### 6.1 Kepemilikan dan Siklus Hidup Jendela

Setiap jendela MUST memiliki pemilik atau pengelola yang jelas. Aplikasi harus menentukan siapa yang membuat, menampilkan, menyembunyikan, menutup, dan melepaskan resource jendela.

Siklus hidup jendela MUST dikelola terpisah dari siklus hidup proses aplikasi. Menutup jendela utama tidak selalu berarti proses harus berakhir; perilaku tersebut harus ditentukan oleh kebijakan produk dan konvensi platform.

Jendela yang telah ditutup MUST NOT tetap menerima event atau mengakses state yang telah dihancurkan. Callback dan pekerjaan asinkron yang terkait jendela harus dibatalkan atau dilepaskan dengan aman.

### 6.2 Jendela Utama, Dialog, dan Jendela Turunan

Aplikasi SHOULD menetapkan peran jendela secara eksplisit, misalnya jendela utama, dialog modal, dialog non-modal, utility window, atau jendela dokumen.

Hubungan parent-child atau owner-owned MUST digunakan sesuai semantik toolkit dan OS. Dialog yang memerlukan respons pengguna SHOULD memiliki hubungan ownership yang benar agar urutan fokus, minimisasi, dan penutupan berjalan sesuai platform.

Aplikasi MUST NOT membuat dialog yang kehilangan owner atau tetap menghalangi interaksi tanpa alasan yang jelas. Dialog modal hanya boleh digunakan ketika tugas memang memerlukan penyelesaian atau pembatalan sebelum interaksi lain dilanjutkan.

### 6.3 Ukuran, Posisi, dan Batas Tampilan

Ukuran awal dan minimum jendela SHOULD mempertimbangkan konten, skala tampilan, dan kemampuan layar yang didukung. Aplikasi MUST NOT mengasumsikan satu resolusi, ukuran layar, atau faktor scaling berlaku untuk semua pengguna.

Jika posisi dan ukuran jendela disimpan, nilai tersebut MUST divalidasi saat dipulihkan. Jendela harus tetap dapat dijangkau meskipun konfigurasi monitor berubah, monitor eksternal dilepas, atau skala tampilan berbeda.

Aplikasi SHOULD menggunakan mekanisme platform atau toolkit untuk mengelola koordinat layar, DPI scaling, dan area kerja. Implementasi MUST NOT mencampur koordinat fisik dan koordinat logis tanpa konversi yang sesuai.

### 6.4 Multi-Monitor dan Perubahan Display

Jika multi-monitor didukung, aplikasi MUST menangani perubahan konfigurasi display selama aplikasi berjalan. Perubahan dapat mencakup penambahan atau pelepasan monitor, perubahan resolusi, orientasi, skala, dan monitor utama.

Aplikasi SHOULD:

- Memulihkan jendela ke display yang tersedia jika display sebelumnya tidak lagi terhubung.
- Memastikan jendela utama dan dialog tetap dapat ditemukan.
- Menghindari ukuran atau posisi yang membuat kontrol penting berada di luar area yang dapat dijangkau.
- Memperbarui layout ketika skala atau resolusi berubah.

Pengujian multi-monitor SHOULD mencakup perpindahan jendela antar-display dengan skala berbeda apabila konfigurasi tersebut termasuk target dukungan.

### 6.5 Fokus, Aktivasi, dan Z-Order

Aplikasi MUST menghormati model fokus dan aktivasi yang ditetapkan OS. Aplikasi SHOULD NOT mengambil fokus secara paksa tanpa tindakan pengguna atau alasan operasional yang sah.

Permintaan untuk membawa jendela ke depan harus mempertimbangkan kebijakan platform. Jika OS menolak aktivasi, aplikasi SHOULD memberikan indikasi yang sesuai, misalnya notifikasi atau penanda pada taskbar/dock jika tersedia.

Urutan z-order, always-on-top, dan perilaku aktivasi khusus SHOULD digunakan hanya jika diperlukan oleh fungsi produk dan tidak mengganggu aplikasi lain.

### 6.6 Persistensi State Jendela

Aplikasi MAY menyimpan ukuran, posisi, state maximized, atau susunan jendela untuk sesi berikutnya. Data tersebut MUST diperlakukan sebagai preferensi yang dapat berubah, bukan sebagai konfigurasi yang selalu valid.

Saat memulihkan state jendela, aplikasi MUST memeriksa apakah display dan area kerja masih tersedia. Data yang rusak atau tidak kompatibel MUST diabaikan secara aman dan diganti dengan default yang dapat digunakan.

State jendela SHOULD NOT menyimpan data sensitif. Jika jendela menampilkan dokumen atau konteks privat, pemulihan harus tunduk pada aturan autentikasi dan privasi produk.

### 6.7 Kebijakan Multi-Window

Jika aplikasi mendukung banyak jendela, proyek MUST mendefinisikan apakah setiap jendela memiliki state independen, berbagi state tertentu, atau merepresentasikan dokumen yang berbeda.

Implementasi SHOULD menentukan:

- Cara membuat dan menutup jendela.
- Perilaku ketika jendela utama ditutup.
- Cara mengelola dialog dan jendela milik jendela lain.
- Batas jumlah jendela jika diperlukan.
- Cara menghindari duplikasi operasi atau konflik data antarjendela.
- Cara mengembalikan fokus setelah jendela ditutup.

Aplikasi MUST NOT menggunakan variabel global tunggal untuk state jendela apabila beberapa jendela dapat memiliki konteks yang berbeda. State bersama harus dibatasi pada data yang memang dimaksudkan untuk dibagikan.

### 6.8 Konvensi Platform

Implementasi SHOULD mengikuti konvensi jendela masing-masing platform sejauh didukung toolkit:

- **Windows:** pertimbangkan perilaku title bar, system menu, taskbar, snapping, DPI, dan pengelolaan jendela native.
- **macOS:** pertimbangkan hubungan aplikasi dan jendela, menu bar, window tabbing bila relevan, serta perilaku close/minimize/quit.
- **Linux:** pertimbangkan variasi window manager, compositor, Wayland/X11, dekorasi jendela, dan keterbatasan kontrol aplikasi atas perilaku window manager.

Aplikasi MUST NOT mengandalkan perilaku window manager atau compositor yang tidak dijamin oleh protokol atau lingkungan yang didukung.

## 7. Input Handling and Interaction

Aplikasi desktop harus menangani input melalui model event yang konsisten dan sesuai dengan kemampuan perangkat serta platform. Bagian ini mengatur aspek implementasi input; prinsip desain visual dan pola pengalaman pengguna tetap mengacu pada UI/UX Design Guidelines.

### 7.1 Model Input dan Event

Aplikasi SHOULD memisahkan penerimaan input dari pemrosesan aturan domain. Event dari keyboard, pointer, touch, pen, atau perangkat lain harus diterjemahkan menjadi tindakan aplikasi melalui boundary yang dapat diuji.

Implementasi MUST mempertimbangkan urutan event, propagasi, konsumsi event, dan kemungkinan event berulang. Handler MUST NOT menjalankan operasi berat atau blocking pada thread UI.

Input yang tidak dikenal atau tidak didukung MUST ditangani dengan aman. Aplikasi MUST NOT menganggap event selalu datang dalam urutan ideal atau bahwa setiap event awal pasti diikuti event penyelesaian.

### 7.2 Keyboard dan Shortcut

Aplikasi desktop SHOULD mendukung navigasi dan operasi melalui keyboard untuk fungsi inti. Shortcut MUST NOT mengganggu shortcut sistem atau mengambil alih kombinasi yang dicadangkan OS tanpa alasan dan mekanisme yang sah.

Shortcut SHOULD mengikuti konvensi platform, termasuk perbedaan modifier key dan menu accelerator. Implementasi MUST mempertimbangkan layout keyboard, input method editor (IME), dead key, dan karakter yang dihasilkan melalui komposisi.

Aplikasi MUST NOT memproses input teks hanya berdasarkan asumsi bahwa satu tombol fisik selalu menghasilkan satu karakter. Untuk input teks, gunakan mekanisme text input toolkit atau OS yang menangani komposisi dan metode input.

### 7.3 Pointer, Mouse, dan Touchpad

Implementasi pointer MUST memperhitungkan perbedaan perangkat, tombol, wheel, gesture, dan precision input. Aplikasi SHOULD mendukung operasi inti tanpa mensyaratkan gesture yang hanya tersedia pada perangkat tertentu.

Koordinat pointer MUST ditafsirkan dalam sistem koordinat yang digunakan toolkit dan dikonversi secara benar jika berinteraksi dengan API native yang menggunakan sistem koordinat berbeda.

Aplikasi SHOULD menangani perubahan pointer capture, drag, hover, dan pembatalan gesture. Operasi drag MUST memiliki jalur pembatalan yang aman ketika tombol dilepas di luar target, jendela kehilangan fokus, atau perangkat terputus.

### 7.4 Touchscreen dan Pen

Jika touchscreen atau pen termasuk dalam target dukungan, aplikasi SHOULD menangani input tersebut sebagai sumber input yang dapat berbeda dari mouse. Implementasi MUST memperhitungkan multi-touch, pressure, tilt, pointer identity, dan palm rejection hanya sejauh kemampuan perangkat dan API yang digunakan.

Fitur yang memerlukan kemampuan perangkat tertentu MUST memeriksa ketersediaan kemampuan tersebut. Aplikasi MUST NOT mengasumsikan semua desktop memiliki touchscreen atau digitizer.

### 7.5 Input Method dan Teks

Input teks MUST menggunakan mekanisme yang mendukung Unicode dan proses komposisi IME. Aplikasi SHOULD mendukung input untuk bahasa dan metode pengetikan yang relevan dengan target pengguna.

Validasi input MUST dilakukan terhadap nilai teks yang telah dikomposisikan, bukan hanya terhadap event tombol individual. Pembatasan karakter, panjang, atau format MUST dijelaskan dan tidak boleh merusak proses input IME.

Aplikasi SHOULD mempertahankan posisi caret, selection, dan komposisi ketika fokus berpindah secara sah atau konten diperbarui.

### 7.6 Clipboard dan Drag-and-Drop

Jika clipboard atau drag-and-drop didukung, aplikasi MUST memvalidasi format dan isi data yang diterima. Data dari aplikasi lain harus diperlakukan sebagai input eksternal yang tidak tepercaya.

Aplikasi SHOULD mendukung format standar yang sesuai dan tidak mengasumsikan aplikasi sumber atau target menggunakan format internal yang sama. Operasi paste, copy, cut, dan drop MUST memiliki hasil yang jelas ketika format tidak didukung atau data tidak valid.

Aplikasi MUST NOT mengeksekusi konten clipboard atau file yang dijatuhkan secara otomatis tanpa tindakan dan perlindungan yang sesuai.

### 7.7 Perangkat Input Eksternal dan Perubahan Koneksi

Aplikasi MAY mendukung perangkat input khusus seperti controller, scanner, atau perangkat assistive. Jika didukung, implementasi MUST menangani perangkat yang terhubung atau terputus saat aplikasi berjalan.

State perangkat MUST diperbarui ketika koneksi berubah. Aplikasi MUST NOT terus menggunakan handle atau identifier perangkat yang telah invalid.

### 7.8 Validasi dan Keamanan Input

Semua input yang berasal dari pengguna, perangkat, clipboard, drag-and-drop, atau proses lain MUST divalidasi sebelum memengaruhi operasi sensitif atau data persisten.

Validasi SHOULD dilakukan pada boundary penerimaan dan diulang pada lapisan yang menegakkan aturan domain jika diperlukan. Validasi tampilan saja tidak cukup untuk melindungi integritas data.

Aplikasi MUST membatasi ukuran dan kompleksitas input yang dapat menyebabkan konsumsi resource berlebihan. Kegagalan parsing atau validasi MUST ditangani tanpa crash dan tanpa meninggalkan state parsial yang tidak konsisten.

### 7.9 Konsistensi Interaksi dan Konvensi Platform

Input handling SHOULD mengikuti perilaku standar toolkit dan OS, termasuk focus traversal, menu shortcut, context menu, selection, dan operasi teks.

Implementasi khusus platform MAY diperlukan apabila konvensi atau kemampuan input berbeda. Perbedaan tersebut SHOULD diisolasi pada adapter atau komponen terkait dan diuji pada platform yang menggunakannya.

Detail mengenai hierarki visual, feedback, affordance, dan pola interaksi pengguna tetap menjadi tanggung jawab UI/UX Design Guidelines.

## 8. File System and Data Management

Aplikasi desktop sering berinteraksi langsung dengan file, direktori, media eksternal, dan penyimpanan lokal. Akses tersebut harus mengikuti aturan platform, menghormati izin pengguna, dan menjaga integritas data ketika operasi gagal atau terputus.

### 8.1 Lokasi Penyimpanan dan Direktori Aplikasi

Aplikasi MUST menggunakan lokasi penyimpanan yang sesuai dengan tujuan data dan konvensi OS. Lokasi data pengguna, konfigurasi, cache, log, temporary file, dan resource aplikasi harus dibedakan.

Implementasi MUST NOT mengasumsikan bahwa direktori kerja saat proses dimulai adalah direktori instalasi atau lokasi data pengguna. Path aplikasi harus diperoleh melalui mekanisme yang sesuai dengan platform atau runtime.

Pertimbangan platform meliputi:

- **Windows:** gunakan lokasi profil pengguna dan direktori aplikasi yang sesuai; jangan mengasumsikan aplikasi selalu dipasang pada drive atau direktori tertentu.
- **macOS:** ikuti pemisahan bundle aplikasi, Application Support, Preferences, Caches, dan direktori pengguna yang sesuai.
- **Linux:** pertimbangkan XDG Base Directory Specification untuk konfigurasi, data, cache, dan state pengguna, serta perbedaan lokasi yang disediakan paket atau sandbox.

Data yang dibuat oleh aplikasi SHOULD NOT disimpan di dalam direktori instalasi apabila direktori tersebut dapat bersifat read-only, dikelola package manager, atau diganti saat update.

### 8.2 Path dan Identitas File

Aplikasi MUST memperlakukan path sebagai nilai yang bergantung pada platform. Separator, casing, encoding, panjang path, symlink, mount point, dan aturan nama file dapat berbeda.

Implementasi MUST menggunakan API path dan file system yang sesuai, bukan membangun path dengan konkatenasi string yang mengasumsikan separator tertentu.

Aplikasi SHOULD menghindari asumsi bahwa path yang berbeda secara tekstual selalu menunjuk ke file berbeda, atau bahwa casing path selalu signifikan. Perbandingan identitas file harus menggunakan mekanisme yang sesuai dengan platform dan kebutuhan operasi.

### 8.3 Izin dan Akses File

Aplikasi MUST menghormati permission dan access control sistem operasi. Operasi yang membutuhkan akses di luar izin proses harus menggunakan mekanisme otorisasi resmi dan transparan.

Aplikasi MUST NOT meminta hak administrator atau elevated privilege secara default apabila operasi dapat dilakukan dengan hak pengguna biasa. Jika akses ditolak, aplikasi MUST menjelaskan operasi yang gagal dan tindakan yang dapat dilakukan pengguna tanpa menyarankan penurunan keamanan sistem.

Aplikasi SHOULD meminta akses sedekat mungkin dengan waktu penggunaan dan hanya untuk sumber daya yang diperlukan. Izin yang diberikan untuk satu operasi tidak boleh diasumsikan berlaku untuk semua lokasi atau operasi lain.

### 8.4 Operasi File yang Aman

Operasi yang membuat atau mengubah file penting SHOULD dirancang untuk mengurangi risiko kehilangan atau korupsi data. Jika memungkinkan, gunakan pola tulis ke temporary file pada filesystem yang sama, flush sesuai kebutuhan, lalu lakukan penggantian secara atomik menggunakan kemampuan platform.

Aplikasi MUST:

- Memeriksa hasil setiap operasi file.
- Menangani file yang hilang, berubah, terkunci, atau tidak dapat diakses.
- Menghindari overwrite tanpa kebijakan yang jelas.
- Membersihkan temporary file yang tidak lagi diperlukan.
- Memastikan operasi lintas volume tidak diasumsikan atomik.

Aplikasi MUST NOT menganggap rename atau move selalu atomik pada semua filesystem dan kondisi. Jika jaminan atomisitas tidak tersedia, implementasi harus menyediakan strategi pemulihan yang sesuai.

### 8.5 Konkurensi dan File Locking

Jika beberapa proses atau instance dapat mengakses data yang sama, aplikasi MUST menetapkan kebijakan konkurensi. Mekanisme dapat berupa file lock, lock pada database, transaksi, optimistic concurrency, atau koordinasi lain yang sesuai.

Aplikasi MUST NOT mengandalkan pemeriksaan keberadaan file sebagai satu-satunya perlindungan dari race condition. Keberadaan file dapat berubah di antara pemeriksaan dan operasi.

Jika lock tidak dapat diperoleh, aplikasi SHOULD menjelaskan bahwa data sedang digunakan dan tidak boleh melanjutkan operasi yang dapat merusak integritas data.

### 8.6 Database dan Penyimpanan Terstruktur

Jika aplikasi menggunakan database lokal, proyek MUST menetapkan kebijakan transaksi, integritas, migrasi skema, backup, dan pemulihan.

Perubahan data yang saling terkait SHOULD dilakukan dalam transaksi. Aplikasi MUST menangani kegagalan transaksi dan tidak boleh melaporkan keberhasilan sebelum commit dikonfirmasi.

Migrasi skema MUST memiliki versi dan jalur kegagalan yang jelas. Sebelum migrasi yang berisiko atau tidak dapat dibalik, aplikasi SHOULD menyediakan mekanisme backup atau pemulihan yang sesuai dengan nilai data.

### 8.7 Temporary File, Cache, dan Log

Temporary file, cache, dan log MUST ditempatkan pada lokasi yang sesuai dengan fungsi dan kebijakan OS. Aplikasi SHOULD menetapkan batas ukuran, kebijakan retensi, dan kondisi pembersihan.

Temporary file yang memuat data sensitif MUST dilindungi setara dengan data sumber dan dibersihkan setelah tidak diperlukan. Penghapusan biasa tidak boleh diklaim sebagai secure erasure kecuali mekanisme yang digunakan benar-benar memberikan jaminan tersebut pada media dan filesystem terkait.

Log MUST NOT menyimpan kredensial, token, private key, atau konten sensitif. Cache MUST dapat dibangun ulang atau memiliki prosedur invalidasi yang aman jika datanya tidak lagi valid.

### 8.8 Removable Storage dan Media Eksternal

Jika aplikasi mendukung removable storage atau media eksternal, aplikasi MUST menangani media yang dilepas, mount point yang berubah, kegagalan koneksi, dan kapasitas yang tidak mencukupi.

Aplikasi SHOULD memeriksa ulang keberadaan serta kemampuan akses media sebelum operasi penting. Aplikasi MUST NOT menganggap path tetap valid sepanjang sesi atau menganggap operasi tulis berhasil hanya karena telah dimulai.

Untuk operasi tulis yang penting, aplikasi SHOULD memverifikasi hasil sesuai kebutuhan integritas produk sebelum menyatakan operasi selesai.

### 8.9 Backup, Restore, dan Retensi Data

Jika data pengguna penting, aplikasi SHOULD menyediakan atau mendokumentasikan strategi backup dan restore yang sesuai. Backup MUST memiliki definisi cakupan, format, kompatibilitas versi, dan perlindungan keamanan.

Restore MUST memvalidasi backup sebelum mengganti data aktif. Aplikasi SHOULD menghindari overwrite data aktif tanpa konfirmasi atau mekanisme pemulihan yang memadai.

Kebijakan retensi dan penghapusan data MUST jelas. Penghapusan data aplikasi, cache, log, dan konfigurasi harus dibedakan dari uninstall aplikasi apabila OS atau package manager tidak menghapus data pengguna secara otomatis.

### 8.10 Portabilitas Data dan Kompatibilitas Format

Format data yang disimpan untuk jangka panjang SHOULD didokumentasikan dan memiliki versi apabila perubahan format dapat memengaruhi kompatibilitas.

Aplikasi MUST memvalidasi data yang dibaca, termasuk data yang dibuat oleh versi aplikasi sebelumnya atau berasal dari sumber eksternal. Data yang tidak dikenal atau tidak kompatibel MUST ditangani secara aman tanpa merusak sumber asli.

Jika format dapat digunakan lintas platform, implementasi MUST menghindari ketergantungan implisit pada endianess, encoding lokal, separator path, atau representasi tipe data khusus satu runtime.

## 9. Security and Privacy

Aplikasi desktop dapat mengakses data lokal, kredensial, perangkat, jaringan, dan layanan sistem dengan tingkat kewenangan yang berbeda. Keamanan harus menjadi bagian dari rancangan implementasi, bukan hanya pemeriksaan sebelum rilis.

### 9.1 Model Ancaman dan Batas Kepercayaan

Setiap proyek SHOULD menetapkan model ancaman yang sebanding dengan sensitivitas data dan kemampuan aplikasi. Model tersebut sekurang-kurangnya mengidentifikasi aset yang dilindungi, aktor atau sumber ancaman yang relevan, boundary kepercayaan, asumsi lingkungan, serta batas perlindungan aplikasi.

Model ancaman SHOULD membedakan risiko yang dapat dikurangi oleh aplikasi dari risiko yang berada di luar kendalinya, misalnya perangkat yang telah sepenuhnya dikompromikan atau akses fisik oleh pihak yang memiliki hak setara. Klaim keamanan MUST sesuai dengan perlindungan yang benar-benar diterapkan.

Semua data yang berasal dari file eksternal, proses lain, IPC, plugin, jaringan, atau konfigurasi yang dapat diubah pengguna MUST diperlakukan sebagai input yang tidak tepercaya.

### 9.2 Least Privilege dan Hak Akses

Aplikasi MUST berjalan dengan hak akses minimum yang diperlukan untuk fungsi yang sedang dijalankan. Hak administrator, root, elevated token, atau akses sistem luas MUST NOT diwajibkan untuk operasi biasa jika operasi tersebut dapat dilakukan dengan hak pengguna standar.

Jika operasi tertentu memerlukan hak tambahan, aplikasi SHOULD meminta otorisasi hanya untuk operasi tersebut melalui mekanisme resmi OS. Aplikasi MUST menjelaskan tujuan akses dan menangani penolakan tanpa mencoba melewati keputusan pengguna atau kebijakan sistem.

Komponen, helper process, service, dan plugin SHOULD memiliki hak akses yang dibatasi sesuai tugasnya. Aplikasi MUST NOT memberikan hak istimewa yang sama kepada seluruh komponen hanya demi kemudahan implementasi.

### 9.3 Perlindungan Data dan Rahasia

Data sensitif MUST dilindungi sesuai tingkat risiko selama penyimpanan, pemrosesan, pemindahan, dan penghapusan. Rahasia seperti password, token, private key, dan credential MUST NOT disimpan dalam source code, binary, log, crash report, atau konfigurasi publik.

Jika OS menyediakan penyimpanan rahasia yang sesuai, aplikasi SHOULD menggunakannya, misalnya Windows Credential Manager/DPAPI, macOS Keychain, atau layanan secret yang tersedia pada lingkungan Linux. Implementasi MUST memeriksa ketersediaan dan perilaku layanan tersebut; tidak semua lingkungan Linux menyediakan backend secret yang sama.

Jika aplikasi menerapkan enkripsi sendiri, algoritma, parameter, pengelolaan kunci, autentikasi, dan format data MUST ditentukan melalui rancangan keamanan yang dapat ditinjau. Aplikasi MUST NOT membuat algoritma kriptografi sendiri atau menganggap encoding sebagai enkripsi.

Kunci enkripsi MUST dipisahkan dari data yang dilindunginya sejauh arsitektur memungkinkan. Kunci dan plaintext sensitif SHOULD memiliki masa hidup minimum di memori. Aplikasi SHOULD menghindari salinan data rahasia yang tidak diperlukan, dengan memahami bahwa penghapusan memori secara aman tidak selalu dapat dijamin oleh runtime, sistem operasi, atau perangkat keras.

### 9.4 IPC dan Komunikasi Antarproses

Jika aplikasi menggunakan inter-process communication (IPC), setiap endpoint MUST memiliki aturan autentikasi, otorisasi, validasi pesan, dan batas ukuran data yang jelas.

Aplikasi MUST memverifikasi identitas atau hak akses pihak yang dapat menghubungi endpoint lokal apabila mekanisme platform mendukungnya. Nama pipe, socket, port lokal, atau identifier proses tidak boleh dianggap sebagai bukti autentikasi dengan sendirinya.

IPC SHOULD hanya mengekspos operasi yang diperlukan. Pesan MUST divalidasi terhadap skema dan state operasi yang diizinkan. Aplikasi MUST menangani koneksi terputus, pesan berulang, urutan pesan yang tidak valid, dan permintaan yang kedaluwarsa.

### 9.5 Izin, Consent, dan Sandbox

Aplikasi MUST mengikuti permission model, entitlement, sandbox, dan kebijakan privasi platform yang digunakan. Aplikasi MUST NOT mencoba menghindari prompt izin, sandbox, atau pembatasan OS.

Permintaan izin SHOULD dilakukan ketika fitur terkait digunakan dan konteksnya dapat dijelaskan. Jika izin ditolak atau dicabut, aplikasi MUST menonaktifkan kemampuan yang bergantung pada izin tersebut dan memberikan penjelasan yang sesuai.

**Windows:** implementasi SHOULD memanfaatkan capability dan permission model yang relevan dengan jenis aplikasi serta API yang digunakan. Jangan mengasumsikan aplikasi desktop klasik dan aplikasi yang berjalan dalam konteks terisolasi memiliki model izin yang identik.

**macOS:** aplikasi yang didistribusikan dengan sandbox atau entitlement MUST mendeklarasikan akses yang diperlukan dan menggunakan mekanisme akses yang ditetapkan platform. Akses file yang diberikan pengguna atau security-scoped resource harus dikelola sesuai masa hidup dan ketentuan API.

**Linux:** aplikasi SHOULD mematuhi batas akses dari sandbox atau portal yang digunakan, misalnya XDG Desktop Portal. Ketersediaan portal dan backend dapat berbeda antar-desktop environment; aplikasi MUST menyediakan penanganan kegagalan yang jelas.

### 9.6 Penyimpanan, Transfer, dan Penghapusan Data

Data lokal MUST ditempatkan pada lokasi yang sesuai dengan sensitivitasnya dan permission OS. File sementara, cache, backup, database, dan log yang memuat data sensitif MUST mendapat perlindungan yang sepadan dengan data asal.

Jika data dikirim melalui jaringan, aplikasi MUST menggunakan protokol dan konfigurasi keamanan yang sesuai, memvalidasi identitas endpoint, dan menghindari pengiriman data yang tidak diperlukan. Validasi sertifikat atau mekanisme autentikasi MUST NOT dinonaktifkan untuk mengatasi masalah koneksi.

Fitur ekspor, backup, sinkronisasi, atau berbagi data SHOULD menjelaskan data yang akan dipindahkan dan tujuan pemindahannya. Penghapusan data MUST mengikuti kebijakan retensi yang terdokumentasi. Aplikasi MUST NOT menjanjikan secure deletion apabila media penyimpanan atau filesystem tidak memberikan jaminan tersebut.

### 9.7 Logging, Telemetry, dan Crash Data

Log dan diagnostik MUST NOT memuat password, token, private key, isi dokumen privat, atau data pribadi yang tidak diperlukan. Data yang berpotensi sensitif SHOULD disamarkan, dipotong, atau dikecualikan sebelum dicatat.

Telemetry atau pelaporan crash ke pihak eksternal bersifat conditional. Jika digunakan, aplikasi MUST menjelaskan tujuan, kategori data, penerima, dan kontrol pengguna yang tersedia. Pengumpulan data yang tidak diperlukan untuk fungsi atau keamanan produk SHOULD dihindari.

Crash dump dapat memuat isi memori proses. Aplikasi SHOULD membatasi akses dan retensinya serta tidak mengunggahnya secara otomatis tanpa dasar dan transparansi yang sesuai.

### 9.8 Pembaruan Keamanan dan Komponen Pihak Ketiga

Aplikasi MUST memiliki jalur untuk menangani kerentanan pada kode, native dependency, runtime, dan komponen yang dikemas. Komponen yang tidak lagi menerima pembaruan keamanan SHOULD diganti atau diisolasi dengan mitigasi yang dapat dijelaskan.

Pemeriksaan integritas artefak, penandatanganan, dan verifikasi sumber distribusi SHOULD digunakan sesuai kemampuan platform. Detail proses dependency management dan supply-chain checks yang bersifat umum mengikuti Coding and Git Guidelines; bagian ini menekankan dampak keamanan khusus aplikasi desktop.

### 9.9 Peninjauan Keamanan

Perubahan yang menyentuh autentikasi, otorisasi, penyimpanan rahasia, IPC, akses file, jaringan, permission, atau mekanisme update SHOULD mendapat peninjauan keamanan sebelum dirilis.

Temuan keamanan MUST dicatat dengan tingkat dampak, cakupan versi, mitigasi, dan status perbaikannya. Aplikasi MUST NOT mengklaim telah aman hanya karena tidak ditemukan masalah dalam satu jenis pengujian.

## 10. Performance and Resource Management

Performa aplikasi desktop dipengaruhi oleh respons UI, proses latar belakang, akses penyimpanan, penggunaan CPU/GPU, memori, dan karakteristik perangkat. Pengelolaan performa harus didasarkan pada pengukuran di lingkungan yang mewakili target dukungan.

### 10.1 Sasaran dan Anggaran Performa

Proyek SHOULD menetapkan sasaran performa untuk alur yang penting, misalnya waktu startup, waktu respons interaksi, pemuatan dokumen, pencarian, ekspor, atau pemulihan sesi.

Sasaran SHOULD dinyatakan dengan kondisi pengukuran yang jelas, termasuk kelas perangkat, ukuran data, versi build, dan metode pengukuran. Angka dari satu mesin pengembang MUST NOT dianggap mewakili seluruh konfigurasi yang didukung.

Jika performa merupakan persyaratan produk, proyek SHOULD menetapkan anggaran untuk waktu respons, penggunaan memori, CPU, GPU, disk, dan aktivitas background yang relevan.

### 10.2 Responsivitas UI

Operasi yang berpotensi memblokir event loop atau UI thread MUST dijalankan di luar jalur interaksi utama melalui mekanisme asynchronous atau worker yang sesuai.

Aplikasi SHOULD memecah pekerjaan panjang menjadi unit yang dapat dijadwalkan, dibatalkan, atau dilaporkan progresnya. Pengiriman hasil ke UI MUST memperhatikan masa hidup jendela dan state aplikasi; hasil dari pekerjaan yang telah dibatalkan atau tidak lagi relevan MUST NOT diterapkan.

Aplikasi MUST menghindari busy-waiting, polling berfrekuensi tinggi tanpa kebutuhan, dan operasi sinkron yang dapat menahan interaksi dalam waktu tidak wajar.

### 10.3 CPU, GPU, dan Aktivitas Background

Pekerjaan background MUST memiliki alasan, prioritas, dan kondisi penghentian yang jelas. Aplikasi SHOULD mengurangi frekuensi atau menghentikan pekerjaan yang tidak penting ketika tidak aktif, berada pada daya baterai, atau tidak sedang digunakan, sejauh kebijakan produk dan OS memungkinkan.

Penggunaan GPU SHOULD sebanding dengan kebutuhan fitur. Aplikasi MUST NOT mengasumsikan akselerasi GPU selalu tersedia atau selalu lebih efisien daripada pemrosesan CPU.

Aplikasi SHOULD mempertimbangkan pembatasan daya, thermal throttling, dan variasi kemampuan perangkat. Pekerjaan yang dapat ditunda SHOULD NOT mengganggu operasi foreground yang lebih penting.

### 10.4 Memori dan Siklus Hidup Resource

Resource seperti buffer, image, cache, handle, koneksi, thread, dan objek native MUST memiliki aturan kepemilikan serta pelepasan yang jelas. Resource yang tidak lagi diperlukan SHOULD segera dilepaskan atau dikembalikan ke pool yang memiliki batas.

Cache MUST memiliki kebijakan ukuran, masa berlaku, dan invalidasi. Cache yang dapat tumbuh tanpa batas MUST NOT digunakan. Jika alokasi gagal atau tekanan memori terdeteksi, aplikasi SHOULD mengurangi cache atau menurunkan kualitas pekerjaan non-esensial sebelum fungsi inti terganggu.

Aplikasi MUST menangani data besar secara bertahap atau streaming jika memuat seluruh data ke memori tidak diperlukan. Ukuran input, hasil, dan buffer SHOULD dibatasi sesuai kebutuhan produk.

### 10.5 I/O dan Akses Penyimpanan

Operasi file, database, dan jaringan yang dapat berlangsung lama SHOULD dilakukan secara asynchronous atau di luar UI thread. Aplikasi SHOULD menggabungkan operasi kecil jika overhead I/O menjadi bottleneck, tetapi MUST tetap menjaga konsistensi dan ketahanan data.

Aplikasi MUST menghindari penulisan berulang yang tidak diperlukan, terutama pada media dengan karakteristik performa atau daya tahan terbatas. Penggunaan batching, buffering, dan caching harus mempertimbangkan risiko kehilangan data ketika proses berhenti.

Performa storage SHOULD diuji pada perangkat dan filesystem yang termasuk target, bukan hanya pada SSD lokal pengembang.

### 10.6 Startup, Shutdown, dan Pemulihan

Startup SHOULD memuat komponen minimum yang diperlukan untuk menyediakan fungsi inti. Pekerjaan tambahan dapat ditunda jika tidak mengubah status kesiapan yang dijanjikan kepada pengguna.

Shutdown MUST NOT menunggu pekerjaan non-esensial tanpa batas. Pekerjaan penting harus memiliki batas waktu dan strategi penyelesaian, pembatalan, atau pemulihan yang sesuai.

Pemulihan setelah crash atau sesi terputus SHOULD meminimalkan pekerjaan ulang yang tidak diperlukan tanpa mengorbankan integritas data. Strategi tersebut harus mempertimbangkan biaya CPU, I/O, dan ukuran state yang disimpan.

### 10.7 Profiling dan Pengukuran

Optimasi SHOULD didasarkan pada profiling atau pengukuran yang dapat diulang. Proyek SHOULD membedakan pengukuran debug dan release karena instrumentation, optimasi compiler, serta konfigurasi runtime dapat mengubah hasil.

Pengukuran performa SHOULD mencatat:
- Versi aplikasi dan konfigurasi build.
- OS, arsitektur, dan kelas perangkat.
- Kondisi awal, ukuran data, dan langkah pengujian.
- Metrik yang diamati dan alat yang digunakan.
- Variasi hasil serta batasan pengukuran.

Aplikasi MUST NOT mengklaim peningkatan performa berdasarkan kesan subjektif saja apabila klaim tersebut digunakan untuk membenarkan perubahan teknis yang berdampak luas.

### 10.8 Benchmark dan Regresi Performa

Jika performa merupakan bagian penting dari kualitas produk, proyek SHOULD memiliki benchmark atau tes performa untuk jalur kritis. Benchmark MUST memiliki input dan kondisi yang cukup konsisten agar hasil antarversi dapat dibandingkan.

Ambang regresi SHOULD mempertimbangkan variasi alami antar-runner dan perangkat. Tes performa yang tidak stabil MUST ditandai dan dianalisis, bukan digunakan sebagai satu-satunya dasar untuk memblokir rilis tanpa investigasi.

### 10.9 Degradasi yang Terkendali

Ketika resource terbatas atau kemampuan perangkat tidak tersedia, aplikasi SHOULD mempertahankan fungsi inti dengan mengurangi pekerjaan atau fitur non-esensial secara aman.

Aplikasi MUST memberikan kegagalan yang dapat dipahami ketika operasi tidak dapat diselesaikan karena keterbatasan resource. Aplikasi MUST NOT membuang atau merusak data untuk mempertahankan tampilan responsif.

Fallback performa tidak boleh menurunkan kontrol keamanan, validasi, atau integritas data.

## 11. Accessibility and Internationalization

Aplikasi desktop harus dapat digunakan melalui teknologi bantu dan konfigurasi aksesibilitas sistem operasi. Aplikasi juga harus menangani bahasa, format regional, dan teks Unicode tanpa mengasumsikan satu locale atau arah penulisan.

### 11.1 Integrasi Accessibility API

Komponen antarmuka MUST mengekspos informasi semantik melalui accessibility API yang didukung toolkit dan platform. Informasi tersebut SHOULD mencakup role, name, value, state, hubungan antar elemen, dan aksi yang tersedia sesuai jenis kontrol.

Kontrol khusus atau custom-drawn MUST menyediakan representasi aksesibilitas yang setara apabila kontrol tersebut menyampaikan informasi atau menerima input. Elemen dekoratif SHOULD dikecualikan dari accessibility tree jika tidak memberi informasi atau fungsi.

Implementasi MUST NOT mengandalkan tampilan visual saja untuk menyampaikan status, instruksi, atau hasil operasi.

### 11.2 Keyboard, Fokus, dan Teknologi Bantu

Fungsi inti SHOULD dapat diakses melalui keyboard tanpa memerlukan pointer. Urutan fokus MUST logis dan dapat diprediksi, dan indikator fokus MUST tetap tersedia sesuai kemampuan toolkit.

Aplikasi SHOULD diuji dengan screen reader yang relevan pada platform target. Perubahan state penting, validasi, progres, dan hasil operasi SHOULD diumumkan melalui mekanisme aksesibilitas yang sesuai tanpa menghasilkan pengumuman berlebihan.

Custom control MUST mendukung operasi dan state aksesibilitas yang setara dengan kontrol native yang digantikannya. Aplikasi MUST NOT menghapus atau menyembunyikan fokus secara visual maupun semantik sehingga pengguna keyboard kehilangan konteks.

### 11.3 Tampilan dan Preferensi Aksesibilitas OS

Aplikasi SHOULD menghormati preferensi sistem yang relevan, termasuk high contrast atau increased contrast, ukuran teks, scaling, reduced motion, dan tema terang/gelap apabila didukung toolkit.

Informasi penting MUST NOT disampaikan hanya melalui warna, animasi, suara, atau posisi. Jika animasi tidak esensial, aplikasi SHOULD mengurangi atau menonaktifkannya ketika preferensi reduced motion aktif.

Teks dan kontrol MUST tetap dapat digunakan pada tingkat scaling yang didukung. Aplikasi SHOULD menguji layout pada beberapa skala tampilan dan ukuran teks, termasuk kondisi ketika label atau konten menjadi lebih panjang.

### 11.4 Semantik dan Struktur Konten

Judul, label, instruksi, tabel, daftar, dan status MUST memiliki struktur semantik yang sesuai. Label aksesibilitas SHOULD menjelaskan tujuan kontrol secara ringkas dan tidak boleh bergantung pada placeholder yang hilang ketika pengguna mulai mengetik.

Kontrol yang berhubungan SHOULD memiliki relasi semantik yang dapat dikenali teknologi bantu. Pesan error dan validasi SHOULD dikaitkan dengan input terkait dan tersedia melalui mekanisme aksesibilitas.

### 11.5 Unicode dan Pemrosesan Teks

Aplikasi MUST mendukung Unicode untuk konten teks yang disimpan, diproses, atau ditampilkan, kecuali format interoperabilitas tertentu menetapkan batas yang terdokumentasi.

Implementasi MUST mempertimbangkan bahwa satu karakter yang terlihat dapat terdiri dari beberapa code point atau grapheme cluster. Operasi pemotongan, penghitungan panjang, selection, cursor movement, dan validasi teks SHOULD menggunakan abstraksi teks yang sesuai, bukan mengasumsikan satu byte atau satu code unit sama dengan satu karakter.

Aplikasi SHOULD menangani normalization dan case folding sesuai kebutuhan pencarian atau perbandingan, tanpa mengubah data asli secara diam-diam.

### 11.6 Locale dan Format Regional

Format tanggal, waktu, angka, mata uang, dan satuan SHOULD mengikuti locale pengguna atau preferensi aplikasi yang dinyatakan secara eksplisit. Aplikasi MUST NOT mengasumsikan format regional tertentu untuk parsing data eksternal atau protokol.

Data yang disimpan untuk pertukaran atau pemrosesan MUST menggunakan format yang stabil dan terdokumentasi, bukan representasi tampilan yang bergantung pada locale. Zona waktu dan ambiguitas waktu lokal MUST ditangani secara eksplisit jika relevan.

Jika pengguna dapat mengubah locale saat aplikasi berjalan, aplikasi SHOULD memperbarui teks dan format yang bergantung pada locale tanpa merusak data atau state yang sedang diedit.

### 11.7 Terjemahan dan Resource Bahasa

Teks yang ditampilkan kepada pengguna SHOULD dipisahkan dari logika program agar dapat diterjemahkan dan dipelihara. String yang dapat diterjemahkan MUST memiliki konteks yang cukup agar maknanya tidak ambigu.

Implementasi MUST memperhitungkan pluralization, gender atau bentuk gramatikal jika relevan, placeholder, dan urutan kata yang dapat berubah antarbahasa. Teks yang digabung melalui konkatenasi fragmen SHOULD dihindari jika struktur kalimat dapat berbeda menurut bahasa.

Jika resource terjemahan tidak tersedia, aplikasi MUST memiliki fallback yang ditentukan dan tidak menampilkan identifier internal sebagai teks pengguna tanpa alasan.

### 11.8 Right-to-Left dan Teks Campuran

Jika bahasa right-to-left (RTL) termasuk dalam target, aplikasi MUST mendukung arah teks dan layout yang sesuai. Implementasi SHOULD menggunakan mekanisme bidirectional text dari toolkit atau platform, bukan membalik string secara manual.

Konten campuran RTL dan left-to-right MUST diuji untuk memastikan tanda baca, angka, path, identifier, dan teks teknis tetap terbaca. Arah layout dan arah teks tidak selalu identik dan harus ditangani sesuai konteks.

### 11.9 Pengujian Aksesibilitas dan Lokalisasi

Pengujian SHOULD mencakup keyboard-only, screen reader, scaling, high contrast, reduced motion, serta locale dan bahasa yang menjadi target produk.

Proyek SHOULD menguji string panjang, teks dengan aksen dan combining marks, karakter non-Latin, emoji jika didukung, input IME, serta RTL bila relevan.

Pemeriksaan otomatis dapat membantu menemukan masalah semantik atau kontras, tetapi MUST NOT dianggap menggantikan pengujian manual dengan teknologi bantu pada platform yang didukung. Temuan aksesibilitas dan lokalisasi SHOULD dicatat sebagai masalah kualitas yang dapat ditindaklanjuti.

## 12. Operating System Integration

Integrasi OS memungkinkan aplikasi menjadi bagian dari lingkungan desktop tanpa mengambil alih kendali sistem atau mengganggu aplikasi lain. Fitur integrasi harus bersifat eksplisit, dapat diprediksi, dan sesuai dengan kemampuan platform.

### 12.1 Prinsip Integrasi Sistem

Aplikasi SHOULD menggunakan mekanisme resmi OS atau toolkit yang didukung untuk integrasi sistem. Implementasi MUST memeriksa ketersediaan fitur dan menangani kegagalan atau penolakan dari OS.

Integrasi MUST dibatasi pada kebutuhan produk. Aplikasi MUST NOT mengubah pengaturan sistem, mendaftarkan komponen startup, atau mengambil alih asosiasi file tanpa alasan fitur yang jelas dan mekanisme persetujuan yang sesuai.

Perilaku khusus platform SHOULD diisolasi pada adapter atau modul integrasi dan didokumentasikan bersama batas kompatibilitasnya.

### 12.2 Menu Aplikasi dan Menu Kontekstual

Jika platform menyediakan menu aplikasi atau menu sistem, aplikasi SHOULD mengikuti model menu dan shortcut yang lazim pada platform tersebut.

**Windows:** integrasi dapat mencakup menu jendela, system menu, dan menu konteks shell apabila fitur produk memerlukannya.

**macOS:** aplikasi SHOULD mengikuti model menu bar aplikasi dan menu standar yang disediakan AppKit atau toolkit.

**Linux:** aplikasi SHOULD mengikuti kemampuan toolkit dan desktop environment; menu global atau integrasi shell tertentu tidak boleh diasumsikan tersedia pada semua lingkungan.

Menu kontekstual yang ditambahkan ke shell MUST dibatasi pada jenis file atau objek yang relevan dan MUST NOT mengubah file tanpa tindakan pengguna.

### 12.3 Notifikasi Desktop

Jika notifikasi digunakan, aplikasi MUST mengirimkannya melalui mekanisme platform yang didukung dan menghormati pengaturan notifikasi pengguna.

Notifikasi SHOULD berisi informasi minimum yang diperlukan. Data sensitif MUST NOT ditampilkan pada notifikasi kecuali pengguna secara eksplisit mengaktifkan perilaku tersebut dan platform menyediakan kontrol yang sesuai.

Aplikasi MUST menangani kondisi notifikasi dinonaktifkan, ditunda, atau tidak tersedia. Notifikasi MUST NOT menjadi satu-satunya cara menyampaikan informasi yang penting untuk menyelesaikan operasi.

### 12.4 System Tray, Menu Bar, dan Dock

Fitur tray, status area, menu bar, atau dock integration bersifat conditional dan hanya boleh digunakan jika sesuai dengan fungsi produk serta dukungan platform.

Aplikasi MUST menyediakan jalur yang jelas untuk membuka kembali jendela atau mengakhiri proses jika aplikasi tetap berjalan setelah jendela ditutup. Ikon dan aksi sistem SHOULD memiliki label atau semantik aksesibilitas yang memadai.

Aplikasi MUST NOT mengasumsikan system tray tersedia atau terlihat pada semua desktop environment Linux. Pada macOS, integrasi menu bar atau status item harus mengikuti model aplikasi dan API platform. Pada Windows, aplikasi SHOULD mempertimbangkan perilaku notification area dan kebijakan visibilitas ikon.

### 12.5 Asosiasi File dan Protokol

Jika aplikasi mendaftarkan file association atau custom URI scheme, pendaftaran MUST dilakukan melalui mekanisme instalasi atau registrasi OS yang didukung.

Aplikasi MUST memvalidasi path, URI, argumen, dan data yang diterima dari shell sebelum memprosesnya. File atau protokol yang dibuka melalui asosiasi MUST diperlakukan sebagai input eksternal yang tidak tepercaya.

Aplikasi SHOULD mendukung pembukaan dokumen pada instance yang sudah berjalan jika kebijakan instance mengizinkannya. Perilaku tersebut harus mengikuti aturan IPC dan lifecycle pada bagian terkait.

Pendaftaran asosiasi MUST dapat diperbarui atau dilepas secara benar ketika instalasi diubah atau aplikasi dihapus, sesuai kemampuan package manager dan OS.

### 12.6 Launch at Login dan Background Service

Peluncuran otomatis saat login atau pemasangan background service hanya boleh digunakan jika merupakan kebutuhan produk yang jelas. Fitur tersebut MUST transparan dan menyediakan cara yang didukung untuk menonaktifkannya.

Aplikasi MUST NOT memasang service dengan hak istimewa atau membuat mekanisme persistensi tersembunyi. Jika service diperlukan, proyek MUST menjelaskan tujuan, hak akses, masa hidup, komunikasi, dan prosedur uninstall-nya.

**Windows:** gunakan mekanisme startup atau service yang didukung dan jangan mengasumsikan aplikasi memiliki hak untuk memasang service.

**macOS:** gunakan mekanisme login item atau service yang direkomendasikan untuk versi macOS yang didukung dan patuhi persyaratan signing serta entitlement.

**Linux:** integrasi autostart SHOULD mengikuti spesifikasi desktop yang relevan. Service tingkat sistem dan user service harus dibedakan; aplikasi tidak boleh memasang service sistem secara diam-diam.

### 12.7 Power, Session, dan Peristiwa Sistem

Jika aplikasi melakukan pekerjaan panjang atau mengelola data penting, aplikasi SHOULD mempertimbangkan peristiwa suspend, resume, lock, logout, shutdown, dan perubahan daya yang tersedia pada platform.

Aplikasi MUST NOT mengasumsikan bahwa proses akan selalu mendapat kesempatan menyelesaikan pekerjaan sebelum sistem shutdown atau suspend. Operasi penting harus memiliki strategi persistence dan pemulihan yang sesuai.

Permintaan untuk mencegah sleep atau mempertahankan aktivitas sistem MUST dibatasi pada durasi dan kebutuhan yang jelas. Aplikasi MUST melepaskan permintaan tersebut ketika tidak lagi diperlukan.

### 12.8 Integrasi Shell dan File Manager

Integrasi dengan file manager dapat mencakup context menu, thumbnail, preview, ikon file, atau tindakan khusus. Fitur tersebut SHOULD hanya ditambahkan apabila meningkatkan alur kerja yang memang didukung produk.

Komponen shell extension atau helper yang berjalan terpisah MUST memiliki batas proses, versi, dan kompatibilitas yang jelas. Kegagalan komponen tambahan MUST NOT membuat fungsi inti aplikasi tidak dapat digunakan kecuali integrasi tersebut memang merupakan prasyarat fungsi inti.

### 12.9 Clipboard, Browser, dan Aplikasi Eksternal

Jika aplikasi membuka browser, menjalankan aplikasi eksternal, atau mengirim data ke aplikasi lain, tujuan dan data yang dikirim MUST ditentukan secara eksplisit. Aplikasi SHOULD menggunakan API pembukaan URL atau dokumen yang disediakan OS, bukan membangun perintah shell dari input pengguna.

Aplikasi MUST mencegah command injection dan penyalahgunaan URI handler. Input pengguna MUST NOT digabungkan ke command line tanpa pemisahan argumen dan validasi yang sesuai.

Aturan validasi clipboard dan drag-and-drop tetap mengikuti bagian Input Handling and Interaction; bagian ini hanya mengatur integrasi dengan aplikasi atau handler eksternal.

### 12.10 Kegagalan Integrasi dan Fallback

Kegagalan integrasi OS MUST ditangani tanpa membuat aplikasi crash atau masuk ke state yang tidak konsisten. Aplikasi SHOULD menyediakan fallback yang aman apabila fitur bersifat tambahan.

Fallback MUST NOT melewati permission, sandbox, atau kontrol keamanan OS. Jika tidak ada alternatif yang aman, aplikasi MUST menyatakan fitur tidak tersedia dan menjelaskan dampaknya terhadap operasi yang diminta.

Perbedaan perilaku dan batas dukungan Windows, macOS, dan Linux SHOULD dicatat dalam dokumentasi teknis serta diuji pada lingkungan yang dinyatakan didukung.

## 13. Packaging, Distribution, and Installation

Packaging dan distribusi harus menghasilkan artefak yang sesuai dengan platform target, dapat diverifikasi, dan dapat dipasang atau dijalankan melalui proses yang terdokumentasi. Metode distribusi dapat berbeda antarplatform dan tidak boleh diasumsikan saling kompatibel.

### 13.1 Strategi Packaging

Proyek MUST menetapkan format paket atau artefak distribusi untuk setiap platform yang didukung. Pemilihan format SHOULD mempertimbangkan mekanisme instalasi platform, kebutuhan update, dependensi runtime, sandbox, signing, dan cara pengguna memperoleh aplikasi.

Artefak untuk Windows, macOS, dan Linux MUST dibangun serta divalidasi secara terpisah sesuai kebutuhan platform. Satu paket tidak boleh diasumsikan dapat digunakan pada seluruh distribusi Linux atau versi OS.

Proyek SHOULD membedakan artefak development, testing, dan release. Artefak release MUST memiliki identitas versi dan konfigurasi yang dapat ditelusuri ke sumber serta proses build-nya.

### 13.2 Dependensi Runtime dan Komponen Native

Paket MUST menyertakan atau mendeklarasikan dependensi runtime yang diperlukan agar aplikasi dapat berjalan pada lingkungan target. Dependensi yang disediakan OS MUST memiliki versi minimum atau rentang kompatibilitas yang terdokumentasi.

Aplikasi MUST NOT mengasumsikan bahwa library native, runtime, codec, font, atau komponen sistem tertentu telah terpasang kecuali keberadaannya merupakan persyaratan platform yang dinyatakan.

Jika dependensi dibundel, proyek SHOULD mempertimbangkan ukuran paket, lisensi, pembaruan keamanan, dan kemungkinan konflik dengan komponen sistem. Komponen native yang dimuat saat runtime MUST berasal dari lokasi dan sumber yang dapat dipercaya.

### 13.3 Windows Packaging

Untuk Windows, format distribusi dapat mencakup installer tradisional, MSIX, atau paket lain yang sesuai dengan model aplikasi dan target pengguna.

Proyek MUST menetapkan arsitektur CPU yang didukung, versi minimum Windows, dependensi runtime, dan mode instalasi per-user atau per-machine jika relevan.

Installer MUST menangani upgrade, uninstall, kegagalan instalasi, dan rollback sejauh didukung teknologi packaging. Instalasi per-machine yang membutuhkan hak administrator MUST dijelaskan sebelum proses elevasi.

Aplikasi yang menggunakan file association, protocol handler, service, atau startup entry SHOULD mendaftarkan dan membersihkan integrasi tersebut melalui mekanisme instalasi yang konsisten.

### 13.4 macOS Packaging

Untuk macOS, aplikasi SHOULD didistribusikan dalam format dan struktur bundle yang sesuai dengan model platform. Proyek MUST menetapkan versi minimum macOS dan arsitektur yang didukung, termasuk apakah distribusi universal atau terpisah digunakan.

Aplikasi yang didistribusikan di luar lingkungan pengembangan MUST memenuhi persyaratan code signing dan notarization yang berlaku untuk jalur distribusinya. Entitlement dan sandbox MUST sesuai dengan kemampuan yang benar-benar digunakan.

Proses packaging MUST memastikan resource, framework, helper, dan komponen native yang diperlukan tercakup dalam bundle atau tersedia melalui mekanisme yang didukung. Struktur bundle MUST NOT dimodifikasi setelah penandatanganan apabila perubahan tersebut membatalkan signature.

### 13.5 Linux Packaging

Linux memiliki variasi distribusi, package manager, desktop environment, library, dan sistem init. Proyek MUST menyatakan distribusi atau baseline runtime yang didukung dan tidak boleh menyebut dukungan Linux secara umum tanpa batasan yang dapat diuji.

Format distribusi dapat mencakup paket native distribusi, Flatpak, AppImage, atau metode lain yang sesuai. Setiap format memiliki model dependency, permission, integrasi desktop, dan update yang berbeda; proyek MUST mendokumentasikan batasannya.

Paket native SHOULD mengikuti kebijakan filesystem dan package manager distribusi target. Paket sandbox SHOULD mendeklarasikan permission minimum dan menggunakan portal untuk akses yang memerlukan interaksi pengguna apabila tersedia.

Aplikasi MUST NOT menulis data pengguna ke direktori yang dikelola package manager atau mengasumsikan lokasi instalasi tertentu.

### 13.6 Identitas, Metadata, dan Ikon Aplikasi

Setiap paket MUST memiliki identitas aplikasi yang stabil, nama produk, versi, publisher atau maintainer, ikon, dan metadata platform yang diperlukan.

Identifier aplikasi SHOULD konsisten antarversi dan antarartefak untuk platform yang sama. Perubahan identifier MUST diperlakukan sebagai perubahan kompatibilitas yang dapat memengaruhi data pengguna, asosiasi file, izin, dan update.

Metadata paket SHOULD menyertakan ringkasan, kategori, informasi dukungan, dan deklarasi dependensi yang sesuai dengan format distribusi. Informasi tersebut MUST NOT menyesatkan pengguna mengenai kemampuan atau hak akses aplikasi.

### 13.7 Code Signing dan Integritas Artefak

Artefak release SHOULD ditandatangani menggunakan mekanisme yang sesuai dengan platform dan jalur distribusi. Kunci penandatanganan MUST dilindungi dan aksesnya dibatasi.

Proyek MUST memverifikasi bahwa signature dan integritas artefak valid sebelum distribusi. Jika signature tidak tersedia untuk jalur distribusi tertentu, proyek SHOULD menyediakan checksum atau mekanisme verifikasi lain melalui kanal distribusi tepercaya.

Aplikasi MUST NOT meminta pengguna mengabaikan peringatan keamanan OS sebagai prosedur instalasi normal. Instruksi instalasi tidak boleh mendorong pengguna menonaktifkan perlindungan sistem secara luas.

### 13.8 Installer, First Run, dan Uninstall

Installer MUST menjelaskan komponen yang dipasang, lokasi atau cakupan instalasi, serta perubahan sistem yang dilakukan. Instalasi SHOULD NOT mengubah preferensi atau data pengguna yang sudah ada tanpa kebutuhan dan otorisasi yang jelas.

First-run initialization MUST dapat diulang dengan aman jika proses pertama gagal atau terputus. Aplikasi MUST membedakan kegagalan instalasi dari kegagalan konfigurasi awal saat aplikasi dijalankan.

Uninstall MUST menghapus komponen aplikasi yang dipasang sesuai tanggung jawab installer. Penghapusan data pengguna, dokumen, konfigurasi, atau backup MUST mengikuti kebijakan retensi yang jelas dan tidak boleh dilakukan diam-diam.

### 13.9 Artefak Release dan Reproducibility

Proyek SHOULD menyimpan metadata build yang memungkinkan artefak ditelusuri ke versi source, konfigurasi, toolchain, dan dependency set yang digunakan.

Build release SHOULD dilakukan melalui proses yang konsisten dan dapat diulang. Jika reproducible build belum dapat dicapai, proyek SHOULD mendokumentasikan faktor yang menyebabkan hasil build berbeda.

Artefak yang didistribusikan MUST diuji setelah proses packaging, bukan hanya diuji dari lingkungan development. Pengujian harus memastikan aplikasi dapat dipasang atau dijalankan pada lingkungan target yang bersih sesuai metode distribusinya.

### 13.10 Distribusi dan Kanal Rilis

Kanal distribusi MUST ditentukan berdasarkan target pengguna dan platform. Proyek SHOULD membedakan rilis stabil, prerelease, preview, atau kanal pengujian jika lebih dari satu kanal digunakan.

Sumber unduhan MUST dapat diidentifikasi dan dipelihara. Proyek SHOULD menyediakan checksum, signature, atau metadata verifikasi yang sesuai serta menghindari distribusi artefak yang tidak lagi didukung tanpa penjelasan.

Perubahan kanal distribusi atau format paket MUST didokumentasikan jika dapat memengaruhi proses instalasi, update, atau dukungan pengguna.

## 14. Updates, Maintenance, and Backward Compatibility

Aplikasi desktop memiliki siklus pemeliharaan yang mencakup pembaruan aplikasi, migrasi data, perubahan dependensi, dan penghentian dukungan platform. Pembaruan harus menjaga integritas data serta memberikan jalur pemulihan ketika proses gagal.

### 14.1 Kebijakan Versi dan Dukungan

Proyek MUST menetapkan kebijakan versi aplikasi, rentang OS yang didukung, arsitektur CPU, dan masa pemeliharaan setiap jalur rilis.

Perubahan yang memengaruhi kompatibilitas aplikasi, format data, konfigurasi, plugin, atau integrasi OS SHOULD diklasifikasikan dan dikomunikasikan secara jelas. Skema versioning yang digunakan MUST didefinisikan dalam dokumentasi proyek.

Versi minimum OS dan dependency runtime SHOULD ditinjau secara berkala berdasarkan kebutuhan keamanan, dukungan vendor, dan kemampuan teknis produk. Penghentian dukungan MUST diumumkan sebelum menjadi persyaratan rilis apabila memungkinkan.

### 14.2 Mekanisme Update

Mekanisme update dapat disediakan oleh aplikasi, OS, package manager, app store, atau kanal distribusi eksternal. Proyek MUST menetapkan sumber update yang dipercaya dan mekanisme verifikasi integritasnya.

Jika aplikasi memiliki updater sendiri, updater MUST memverifikasi sumber, identitas, dan integritas paket sebelum pemasangan. Komunikasi update MUST menggunakan transport yang aman dan tidak boleh menonaktifkan validasi sertifikat untuk mengatasi kegagalan.

Aplikasi SHOULD memberi pengguna informasi versi saat ini, versi tujuan, serta perubahan penting yang relevan. Update otomatis, jika disediakan, MUST mengikuti kebijakan transparansi dan kontrol pengguna yang sesuai.

### 14.3 Keamanan dan Hak Akses Update

Proses update MUST NOT memperluas hak akses aplikasi melebihi kebutuhan instalasi. Jika update membutuhkan elevasi, permintaan tersebut MUST dilakukan melalui mekanisme OS yang sah dan menjelaskan alasan kebutuhan hak tambahan.

Komponen updater yang berjalan terpisah MUST memiliki batas kepercayaan dan antarmuka yang jelas. Aplikasi MUST mencegah paket yang tidak sah, downgrade yang tidak diizinkan, atau penggantian komponen melalui lokasi yang dapat ditulis pihak tidak tepercaya.

Kunci, token, dan credential update MUST dilindungi dan tidak boleh disimpan dalam bentuk plaintext di lokasi yang dapat diakses secara tidak semestinya.

### 14.4 Pembaruan Atomik dan Pemulihan Kegagalan

Jika teknologi packaging memungkinkan, update SHOULD menggunakan mekanisme staging dan commit yang mengurangi kemungkinan instalasi berada dalam keadaan parsial.

Proses update MUST memiliki perilaku yang jelas ketika unduhan, verifikasi, ekstraksi, pemasangan, atau migrasi gagal. Aplikasi SHOULD mempertahankan versi sebelumnya atau menyediakan mekanisme recovery apabila update tidak dapat diselesaikan.

Aplikasi MUST NOT menghapus versi atau data yang masih diperlukan untuk pemulihan sebelum versi baru dinyatakan dapat dijalankan. Status update berhasil hanya boleh ditetapkan setelah pemeriksaan yang relevan selesai.

### 14.5 Migrasi Data dan Konfigurasi

Perubahan format data atau konfigurasi MUST memiliki versi dan prosedur migrasi yang terdokumentasi. Migrasi SHOULD mempertahankan data pengguna dan menyediakan validasi hasil.

Migrasi yang berisiko atau tidak dapat dibalik SHOULD didahului backup atau checkpoint yang sesuai. Jika migrasi gagal, aplikasi MUST NOT meninggalkan data aktif dalam keadaan ambigu; aplikasi harus dapat melanjutkan migrasi dengan aman, melakukan rollback, atau memberi instruksi pemulihan yang jelas.

Aplikasi MUST NOT menghapus format lama sebelum data baru diverifikasi sesuai kriteria integritas yang ditetapkan. Jika beberapa versi aplikasi dapat mengakses data yang sama, aturan kompatibilitas dan kemungkinan downgrade MUST ditentukan.

### 14.6 Backward dan Forward Compatibility

Proyek MUST mendefinisikan tingkat kompatibilitas yang diharapkan untuk data pengguna, konfigurasi, plugin, dan integrasi eksternal.

Aplikasi SHOULD membaca data dari versi sebelumnya jika kompatibilitas tersebut termasuk dukungan produk. Data dari versi yang lebih baru MUST ditangani secara aman; aplikasi MUST NOT menulis ulang atau menghapus data yang tidak dipahaminya tanpa kebijakan yang jelas.

Downgrade aplikasi tidak boleh diasumsikan aman setelah migrasi data. Jika downgrade tidak didukung, aplikasi SHOULD mendeteksi kondisi tersebut dan mencegah operasi yang dapat merusak data.

### 14.7 Dependensi dan Pemeliharaan Platform

Dependensi runtime, framework, SDK, dan komponen native MUST dipantau untuk perubahan API, penghentian dukungan, serta advisori keamanan.

Pembaruan dependency SHOULD diuji terhadap platform dan konfigurasi yang didukung. Penggantian dependency yang memengaruhi perilaku native, permission, format data, atau packaging MUST ditinjau secara khusus.

Proyek SHOULD menetapkan proses untuk memperbarui toolchain build dan signing tanpa menghilangkan kemampuan membangun ulang versi yang masih dipelihara.

### 14.8 Penghentian Fitur dan End-of-Life

Fitur atau platform yang dihentikan MUST memiliki kebijakan migrasi atau alternatif apabila penghapusannya memengaruhi data atau alur kerja pengguna.

Penghentian dukungan versi SHOULD mencantumkan tanggal atau kondisi akhir dukungan, dampak terhadap update keamanan, serta langkah yang disarankan bagi pengguna.

Aplikasi MUST NOT menonaktifkan akses ke data pengguna semata-mata karena versi aplikasi tidak lagi didukung, kecuali ada alasan keamanan atau integritas yang kuat dan dijelaskan secara transparan.

### 14.9 Catatan Rilis dan Komunikasi Perubahan

Setiap rilis SHOULD memiliki catatan perubahan yang mengidentifikasi fitur, perbaikan, perubahan kompatibilitas, dan isu yang diketahui.

Perubahan yang membutuhkan tindakan pengguna MUST dijelaskan sebelum atau selama proses update. Instruksi pemulihan SHOULD tersedia jika update dapat memengaruhi data, konfigurasi, atau integrasi OS.

Catatan rilis teknis dan proses version control mengikuti Coding and Git Guidelines serta tata kelola repositori yang berlaku.

## 15. Testing and Quality Assurance

Pengujian aplikasi desktop harus memverifikasi fungsi aplikasi sekaligus interaksinya dengan OS, filesystem, perangkat, dan lingkungan desktop. Hasil pengujian harus dapat ditelusuri ke versi aplikasi dan konfigurasi yang diuji.

### 15.1 Strategi dan Cakupan Pengujian

Proyek MUST menetapkan strategi pengujian yang mencakup risiko domain, integrasi platform, dan jalur penggunaan utama. Cakupan SHOULD disusun berdasarkan dampak kegagalan dan tingkat dukungan platform, bukan hanya jumlah test case.

Strategi SHOULD membedakan unit test, integration test, UI atau end-to-end test, compatibility test, security test, performance test, dan pengujian manual yang memerlukan perangkat atau teknologi bantu.

Pengujian MUST mencakup jalur kegagalan dan kondisi tidak ideal, bukan hanya alur sukses. Detail praktik pengujian umum dan workflow CI mengikuti Coding and Git Guidelines; bagian ini menetapkan cakupan khusus aplikasi desktop.

### 15.2 Pengujian Unit dan Integrasi

Unit test SHOULD memverifikasi aturan domain, transformasi data, validasi, dan logika yang dapat diuji tanpa OS penuh.

Integration test SHOULD memverifikasi interaksi antarmodul dan boundary dengan filesystem, database, IPC, credential store, serta API platform. Dependensi eksternal MAY diganti dengan test double untuk skenario terkontrol, tetapi pengujian dengan implementasi nyata tetap diperlukan untuk integrasi yang berisiko.

Test MUST mengisolasi data dan resource agar tidak mengubah lingkungan pengguna atau mengganggu proses lain. File sementara, database test, dan proses helper MUST dibersihkan setelah pengujian, termasuk ketika test gagal.

### 15.3 Pengujian UI dan End-to-End

Pengujian UI SHOULD mencakup alur pengguna yang kritis, status aplikasi, validasi, dialog, navigasi keyboard, dan perubahan state.

Pengujian otomatis UI MUST NOT bergantung pada koordinat layar yang rapuh jika tersedia selector semantik atau accessibility identifier yang lebih stabil.

Pengujian end-to-end SHOULD dijalankan pada build yang menyerupai artefak release. Jika pengujian membutuhkan akun, jaringan, atau layanan eksternal, kondisi dan dependensinya MUST didokumentasikan serta data uji MUST dipisahkan dari data produksi.

### 15.4 Matriks Platform dan Lingkungan

Proyek MUST menentukan matriks pengujian berdasarkan platform, versi OS, arsitektur CPU, runtime, dan format distribusi yang dinyatakan didukung.

Matriks SHOULD mencakup variasi lingkungan yang dapat memengaruhi perilaku aplikasi, misalnya:
- **Windows:** versi Windows yang didukung, arsitektur, skala DPI, akun standar dan elevated bila relevan, serta format instalasi.
- **macOS:** versi macOS, arsitektur Apple silicon/Intel sesuai dukungan, signing/notarization, permission, dan sandbox.
- **Linux:** distribusi atau baseline runtime yang dinyatakan, desktop environment, Wayland/X11 jika relevan, package format, serta ketersediaan portal atau layanan sistem.

Tidak semua kombinasi harus diuji pada setiap perubahan. Proyek SHOULD menentukan kombinasi wajib, kombinasi berkala, dan kombinasi yang diuji ketika area terkait berubah. Klaim dukungan MUST didasarkan pada hasil pengujian yang sesuai.

### 15.5 Pengujian Lifecycle dan Pemulihan

Pengujian MUST mencakup startup, shutdown, restart, penutupan jendela, kehilangan fokus, suspend/resume jika didukung, dan penghentian proses yang tidak normal.

Untuk aplikasi yang menyimpan data, pengujian SHOULD mensimulasikan kegagalan saat operasi tulis, migrasi, update, dan pemulihan. Hasil setelah aplikasi dijalankan kembali MUST sesuai dengan jaminan integritas yang ditetapkan.

Single-instance atau multiple-instance behavior MUST diuji jika termasuk kemampuan produk, termasuk kondisi instance utama belum siap, komunikasi gagal, dan akses data bersamaan.

### 15.6 Pengujian File System dan Perangkat

Pengujian SHOULD mencakup path dengan spasi dan karakter Unicode, izin terbatas, file terkunci, disk penuh, file besar, symlink bila relevan, serta lokasi jaringan atau removable storage jika didukung.

Aplikasi yang mendukung removable media MUST diuji ketika media dilepas atau koneksi terputus selama operasi. Aplikasi yang berinteraksi dengan perangkat eksternal SHOULD diuji terhadap koneksi, pemutusan, dan perubahan identitas perangkat.

Pengujian MUST menggunakan direktori dan data khusus test. Pengujian tidak boleh menghapus, menimpa, atau memodifikasi data pengguna sebenarnya.

### 15.7 Pengujian Keamanan dan Privasi

Pengujian keamanan SHOULD mencakup validasi input eksternal, IPC, permission, penyimpanan rahasia, file association, URI handler, proses update, dan perilaku ketika akses ditolak.

Proyek SHOULD menguji bahwa log, telemetry, crash report, dan pesan error tidak membocorkan rahasia atau data sensitif. Jika aplikasi mengirim data ke layanan eksternal, pengujian SHOULD memverifikasi kategori data dan tujuan pengiriman sesuai kebijakan privasi.

Pengujian otomatis tidak menggantikan peninjauan desain keamanan untuk perubahan yang memengaruhi boundary kepercayaan atau hak akses.

### 15.8 Pengujian Aksesibilitas dan Lokalisasi

Pengujian SHOULD dilakukan dengan teknologi bantu dan preferensi aksesibilitas pada platform yang didukung. Cakupan dapat mencakup screen reader, keyboard-only, scaling, high contrast, reduced motion, dan accessibility tree.

Pengujian lokalisasi SHOULD mencakup locale berbeda, format regional, teks panjang, Unicode, IME, serta RTL jika termasuk target. Screenshot atau pemeriksaan visual dapat membantu, tetapi MUST NOT menjadi satu-satunya metode validasi aksesibilitas.

### 15.9 Pengujian Performa dan Stabilitas

Jika performa merupakan persyaratan produk, proyek SHOULD menetapkan benchmark yang dapat diulang untuk startup, operasi utama, konsumsi resource, dan pekerjaan background.

Pengujian stabilitas SHOULD mencakup sesi penggunaan panjang, pembukaan dan penutupan jendela berulang, perubahan display, operasi data besar, dan kondisi resource terbatas sesuai profil risiko aplikasi.

Regresi performa atau resource MUST dianalisis terhadap baseline yang relevan. Hasil benchmark SHOULD mencatat perangkat, OS, build, dan kondisi pengujian.

### 15.10 Pengujian Packaging dan Instalasi

Artefak release MUST diuji setelah packaging pada lingkungan target yang bersih atau disiapkan khusus untuk validasi.

Pengujian SHOULD mencakup instalasi baru, upgrade dari versi sebelumnya, uninstall, first run, file association, shortcut, permission, signing, dan perilaku update sesuai fitur yang disediakan.

Untuk Linux, pengujian MUST sesuai dengan distribusi atau format paket yang diklaim didukung. Keberhasilan berjalan pada satu distribusi tidak otomatis membuktikan kompatibilitas seluruh distribusi.

### 15.11 Pelaporan Hasil dan Kriteria Rilis

Hasil pengujian MUST dapat ditelusuri ke versi source atau artefak yang diuji. Laporan SHOULD mencatat lingkungan, langkah, hasil aktual, hasil yang diharapkan, serta bukti yang diperlukan untuk mereproduksi kegagalan.

Kegagalan test MUST NOT diabaikan atau ditandai berhasil tanpa alasan yang terdokumentasi. Test yang dilewati, flaky, atau tidak dapat dijalankan SHOULD dicatat beserta dampaknya terhadap keyakinan rilis.

Kriteria rilis MUST menetapkan bagaimana defect kritis, kerentanan, regresi data, dan kegagalan platform ditangani. Klaim bahwa aplikasi telah diuji pada platform tertentu MUST didukung oleh bukti pengujian pada platform tersebut.

## 16. Documentation and Implementation Compliance

Dokumentasi teknis harus menjelaskan keputusan dan batas implementasi desktop agar aplikasi dapat dibangun, diuji, didistribusikan, dan dipelihara secara konsisten. Kepatuhan terhadap pedoman ini harus dapat ditinjau berdasarkan bukti implementasi.

### 16.1 Dokumentasi Platform yang Didukung

Proyek MUST mendokumentasikan platform, versi minimum OS, arsitektur CPU, runtime, dan format distribusi yang didukung.

Pernyataan dukungan SHOULD membedakan:
- Platform yang didukung penuh dan diuji secara rutin.
- Platform yang didukung dengan batasan tertentu.
- Platform yang hanya digunakan untuk eksperimen atau belum diverifikasi.
- Platform atau versi yang sudah tidak didukung.

Dokumentasi MUST NOT menyatakan dukungan hanya berdasarkan kemampuan teoritis framework atau keberhasilan kompilasi.

### 16.2 Dokumentasi Arsitektur dan Integrasi Native

Proyek SHOULD mendokumentasikan komponen arsitektur utama, boundary antar-layer, adapter platform, serta dependensi native yang memengaruhi perilaku aplikasi.

Integrasi native yang penting SHOULD menjelaskan API atau layanan OS yang digunakan, alasan pemilihan, permission atau entitlement yang diperlukan, serta fallback ketika kemampuan tidak tersedia.

Keputusan arsitektur yang berdampak luas SHOULD mencatat konteks, alternatif yang dipertimbangkan, konsekuensi, dan batasan. Dokumentasi harus diperbarui ketika implementasi berubah sehingga penjelasan tidak menyesatkan.

### 16.3 Dokumentasi Build, Packaging, dan Release

Proyek MUST menyediakan instruksi build dan packaging untuk setiap platform yang didukung. Instruksi SHOULD mencantumkan toolchain, versi SDK, dependensi, konfigurasi signing, environment variable non-rahasia, serta prasyarat sistem.

Rahasia signing dan credential MUST NOT dimasukkan ke dokumentasi, repository, atau artefak publik. Proyek SHOULD menjelaskan cara memperoleh atau mengonfigurasi rahasia melalui kanal yang aman tanpa mengungkap nilainya.

Prosedur release SHOULD mencakup validasi artefak, pemeriksaan signature, pengujian instalasi, dan publikasi catatan rilis.

### 16.4 Dokumentasi Permission dan Privasi

Aplikasi MUST mendokumentasikan permission, entitlement, capability, service, atau integrasi sistem yang digunakan dan tujuan penggunaannya.

Jika aplikasi mengumpulkan, menyimpan, memproses, atau mengirim data pengguna, dokumentasi privasi SHOULD menjelaskan kategori data, tujuan, lokasi penyimpanan, retensi, penerima, serta kontrol yang tersedia bagi pengguna.

Dokumentasi MUST sesuai dengan perilaku aktual aplikasi. Permission yang tidak lagi digunakan SHOULD dihapus dari konfigurasi dan dokumentasi.

### 16.5 Dokumentasi Format Data dan Migrasi

Format data persisten, konfigurasi, cache yang perlu dipulihkan, dan protokol IPC SHOULD didokumentasikan apabila perubahan format dapat memengaruhi kompatibilitas atau pemulihan.

Dokumentasi MUST menjelaskan versi format, aturan validasi, batas kompatibilitas, dan prosedur migrasi yang relevan. Jika format memiliki spesifikasi terpisah, dokumentasi aplikasi SHOULD merujuk pada spesifikasi tersebut sebagai sumber kebenaran.

Prosedur backup, restore, downgrade, dan pemulihan setelah update gagal SHOULD dijelaskan sesuai kemampuan produk. Instruksi tidak boleh menjanjikan pemulihan yang belum diuji.

### 16.6 Dokumentasi Operasional dan Troubleshooting

Proyek SHOULD menyediakan informasi untuk mendiagnosis masalah startup, permission, file access, integrasi OS, update, dan kompatibilitas runtime.

Pesan error yang ditampilkan kepada pengguna SHOULD membantu menentukan langkah berikutnya tanpa membocorkan detail internal atau data sensitif. Informasi diagnostik teknis dapat disediakan melalui log atau laporan yang aksesnya sesuai kebijakan keamanan.

Dokumentasi troubleshooting SHOULD membedakan langkah yang aman dilakukan pengguna dari tindakan yang memerlukan hak administrator atau bantuan maintainer.

### 16.7 Pemetaan Kepatuhan terhadap Pedoman

Proyek SHOULD memetakan persyaratan yang relevan dari dokumen ini ke komponen, konfigurasi, pengujian, atau dokumentasi implementasi.

Persyaratan yang tidak berlaku MUST memiliki alasan yang dapat ditinjau. Persyaratan conditional hanya berlaku ketika fitur atau kemampuan terkait menjadi bagian dari cakupan produk.

Ketentuan MUST atau MUST NOT yang tidak dipenuhi merupakan ketidakpatuhan, bukan pengecualian yang mengubah tingkat normatifnya. Jika proyek tidak dapat memenuhinya karena batas platform atau alasan teknis yang sah, proyek MUST mendokumentasikan ketidakpatuhan tersebut beserta alasan, risiko, mitigasi, pemilik keputusan, dan kondisi peninjauan ulang. Ketidakpatuhan tersebut MUST NOT dinyatakan sebagai kepatuhan.

### 16.8 Bukti Implementasi dan Review

Kepatuhan SHOULD dinilai menggunakan bukti yang sesuai, seperti kode, konfigurasi, hasil test, laporan analisis, metadata paket, dokumentasi, dan hasil validasi pada platform target.

Review MUST membedakan antara:
- Persyaratan yang telah diterapkan dan memiliki bukti.
- Persyaratan yang belum diterapkan.
- Persyaratan yang tidak berlaku dengan alasan.
- Persyaratan yang memiliki ketidakpatuhan terdokumentasi atau risiko tersisa.

Pernyataan kepatuhan tidak boleh didasarkan hanya pada checklist tanpa verifikasi bukti. Temuan MUST memiliki status dan tindak lanjut yang dapat ditelusuri.

### 16.9 Pemeliharaan Dokumen

Dokumentasi implementasi SHOULD ditinjau ketika platform minimum, dependency native, format data, permission, mekanisme update, atau proses distribusi berubah.

Perubahan terhadap pedoman ini mengikuti tata kelola repositori dan aturan versioning yang berlaku. Proyek implementasi SHOULD mencatat versi pedoman yang digunakan sebagai acuan apabila kepatuhan perlu diaudit atau dibandingkan antarversi.

Dokumentasi yang sudah tidak sesuai dengan implementasi MUST diperbarui atau ditandai sebagai usang agar tidak menjadi sumber keputusan teknis yang keliru.

## Referensi

- IETF, [RFC 2119 — Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119).
- IETF, [RFC 8174 — Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174).
- Microsoft Learn, [Windows App SDK documentation](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/).
- Apple Developer, [AppKit](https://developer.apple.com/documentation/appkit).
- freedesktop.org, [Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry/latest/).
- Microsoft Learn, [Windows app development best practices](https://learn.microsoft.com/en-us/windows/apps/get-started/best-practices).
- Microsoft Learn, [Develop accessible Windows apps](https://learn.microsoft.com/en-us/windows/apps/develop/accessibility).
- Apple Developer, [Keychain Services](https://developer.apple.com/documentation/security/keychain-services).
- Apple Developer, [Accessibility](https://developer.apple.com/accessibility/).
- freedesktop.org, [XDG Desktop Portal documentation](https://flatpak.github.io/xdg-desktop-portal/docs/).
- freedesktop.org, [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir/latest/).
- Unicode Consortium, [Unicode Standard Annex #29: Unicode Text Segmentation](https://www.unicode.org/reports/tr29/).
- Unicode Consortium, [Common Locale Data Repository (CLDR)](https://cldr.unicode.org/).
- Microsoft Learn, [MSIX documentation](https://learn.microsoft.com/en-us/windows/msix/).
- Apple Developer, [Notarizing macOS software before distribution](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution).
- freedesktop.org, [AppStream Metadata Specification](https://www.freedesktop.org/software/appstream/docs/).
- freedesktop.org, [XDG Autostart Specification](https://specifications.freedesktop.org/autostart/latest/).
