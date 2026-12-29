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

| Istilah | Makna |
|---|---|
| MUST | Persyaratan wajib yang harus dipenuhi dalam cakupan penerapannya. |
| MUST NOT | Larangan mutlak dalam cakupan penerapannya. |
| SHOULD | Rekomendasi kuat. Penyimpangan memerlukan alasan yang dapat dipertanggungjawabkan dan pertimbangan dampak. |
| SHOULD NOT | Praktik yang sebaiknya dihindari, kecuali terdapat alasan kontekstual yang jelas. |
| MAY | Pilihan yang bersifat opsional. |

Istilah tersebut membawa makna normatif ketika ditulis dengan huruf kapital dan digunakan untuk menyatakan persyaratan. Kata yang sama dalam uraian biasa tidak otomatis menjadi ketentuan normatif.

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

Arah dependensi MUST dirancang secara sadar. Logika inti SHOULD tidak bergantung langsung pada detail framework UI, database tertentu, atau API sistem operasi.

Jika domain atau application layer membutuhkan layanan eksternal, kontrak layanan SHOULD didefinisikan pada sisi yang membutuhkan, sedangkan implementasinya disediakan oleh infrastructure atau platform adapter.

Dependensi antarbagian MUST tidak membentuk siklus yang menghambat pengujian, pemahaman, atau perubahan. Jika siklus tidak dapat dihindari karena keterbatasan teknologi, batas dan dampaknya harus dijelaskan.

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

*Bagian ini akan dikembangkan.*

## 6. Window Management and Multi-Window Support

*Bagian ini akan dikembangkan.*

## 7. Input Handling and Interaction

*Bagian ini akan dikembangkan.*

## 8. File System and Data Management

*Bagian ini akan dikembangkan.*

## 9. Security and Privacy

*Bagian ini akan dikembangkan.*

## 10. Performance and Resource Management

*Bagian ini akan dikembangkan.*

## 11. Accessibility and Internationalization

*Bagian ini akan dikembangkan.*

## 12. Operating System Integration

*Bagian ini akan dikembangkan.*

## 13. Packaging, Distribution, and Installation

*Bagian ini akan dikembangkan.*

## 14. Updates, Maintenance, and Backward Compatibility

*Bagian ini akan dikembangkan.*

## 15. Testing and Quality Assurance

*Bagian ini akan dikembangkan.*

## 16. Documentation and Implementation Compliance

*Bagian ini akan dikembangkan.*

## Referensi

- IETF, [RFC 2119 — Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119).
- IETF, [RFC 8174 — Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174).
- Microsoft Learn, [Windows App SDK documentation](https://learn.microsoft.com/en-us/windows/apps/windows-app-sdk/).
- Apple Developer, [AppKit](https://developer.apple.com/documentation/appkit).
- freedesktop.org, [Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry/latest/).
