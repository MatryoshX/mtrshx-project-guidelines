# UI/UX Design Guidelines

Versi 0.1.0 | 28 Desember 2026\
Status: Draf — dalam pengembangan\
Lisensi: CC BY 4.0, kecuali dinyatakan lain

## Daftar Isi

1. [Pendahuluan](#1-pendahuluan)
2. [Core Design Philosophy](#2-core-design-philosophy)
3. [User-Centered Design](#3-user-centered-design)
4. [Information Architecture](#4-information-architecture)
5. [Layout & Composition](#5-layout--composition)
6. [Visual Hierarchy](#6-visual-hierarchy)
7. [Typography](#7-typography)
8. [Color System](#8-color-system)
9. [Spacing & Sizing](#9-spacing--sizing)
10. [Components & Patterns](#10-components--patterns)
11. [Interaction Design](#11-interaction-design)
12. [Motion & Animation](#12-motion--animation)
13. [Accessibility & Inclusivity](#13-accessibility--inclusivity)
14. [Responsive & Adaptive Design](#14-responsive--adaptive-design)
15. [Anti-Patterns & Quality Standards](#15-anti-patterns--quality-standards)
16. [Design Review & Validation](#16-design-review--validation)

- [Referensi](#referensi)

---

## 1. Pendahuluan

### 1.1 Tujuan

UI/UX Design Guidelines ini disusun sebagai standar acuan untuk merancang, mengembangkan, dan mengevaluasi antarmuka serta pengalaman pengguna pada berbagai produk digital.

Dokumen ini bertujuan untuk membantu menghasilkan desain yang:

- Memiliki identitas visual yang jelas dan tidak bergantung pada template generik.
- Konsisten dalam penggunaan elemen visual dan pola interaksi.
- Mudah dipahami, dipelajari, dan digunakan.
- Memiliki hierarki informasi yang jelas dan terstruktur.
- Mempertimbangkan kebutuhan, karakteristik, dan konteks pengguna.
- Memperhatikan aksesibilitas dan kenyamanan penggunaan.
- Memiliki keseimbangan antara estetika, fungsionalitas, dan usability.

Guidelines ini tidak dimaksudkan untuk membatasi kreativitas atau mewajibkan satu pendekatan desain tertentu. Sebaliknya, dokumen ini menyediakan prinsip dan standar yang dapat digunakan sebagai dasar pengambilan keputusan desain.

### 1.2 Cakupan

Guidelines ini menggunakan pendekatan universal dengan panduan implementasi yang disesuaikan berdasarkan platform dan teknologi.

Cakupannya dibagi menjadi dua kategori utama:

#### A. Universal Design Principles

Berisi prinsip dan standar desain yang berlaku secara umum, tanpa bergantung pada framework, bahasa pemrograman, atau platform tertentu.

Cakupannya meliputi:

- Filosofi dan prinsip desain.
- User-centered design.
- Information architecture.
- Visual design dan layout.
- Typography dan color system.
- Components dan interaction patterns.
- Accessibility dan usability.
- Responsive dan adaptive design.
- Design quality dan validation.

#### B. Platform & Framework Implementation

Berisi panduan penerapan prinsip universal pada platform dan teknologi tertentu.

Contohnya meliputi:

- Web applications.
- Flutter applications.
- Native mobile applications.
- Platform dan framework lainnya sesuai kebutuhan.

Panduan implementasi dapat memiliki ketentuan teknis yang berbeda berdasarkan karakteristik platform, selama tidak bertentangan dengan prinsip universal yang telah ditetapkan.

### 1.3 Sasaran Pembaca

Dokumen ini ditujukan kepada pihak-pihak yang terlibat dalam proses perancangan dan pengembangan produk digital, termasuk:

- UI/UX Designers.
- Product Designers.
- Frontend Developers.
- Application Developers.
- Software Engineers.
- Product Owners.
- Individu atau tim yang bertanggung jawab terhadap kualitas antarmuka dan pengalaman pengguna.

Dokumen ini juga dapat digunakan sebagai referensi dalam proses perencanaan, implementasi, review, dan pemeliharaan produk digital.

### 1.4 Arah Desain

Guidelines ini menggunakan pendekatan desain **Balanced**.

Pendekatan tersebut menekankan keseimbangan antara:

- Visual appeal dan functional clarity.
- Simplicity dan sufficient detail.
- Consistency dan design flexibility.
- Aesthetics dan usability.
- Innovation dan familiarity.

Desain diharapkan memiliki karakter visual yang jelas, modern, dan profesional tanpa mengorbankan kemudahan penggunaan.

Tidak ada satu gaya visual, komposisi, palet warna, atau component library yang diwajibkan untuk seluruh produk.

Setiap keputusan desain harus mempertimbangkan tujuan produk, kebutuhan pengguna, konteks penggunaan, dan karakteristik platform.

### 1.5 Hubungan dengan Guidelines Lain

Dokumen ini merupakan acuan utama untuk prinsip dan standar UI/UX Design.

Panduan implementasi yang berada di bawah kategori UI/UX Design harus mengikuti prinsip universal yang ditetapkan dalam dokumen ini.

Jika terdapat perbedaan antara prinsip universal dan kebutuhan teknis platform, panduan implementasi harus menjelaskan alasan dan batasan yang mendasarinya.

Dokumen ini juga dapat digunakan bersama guidelines lain dalam repository, khususnya yang berkaitan dengan software development dan repository management.

### 1.6 Terminologi dan Tingkat Kewajiban

Untuk membedakan tingkat kewajiban setiap ketentuan, dokumen ini mengadaptasi tingkat normatif dari BCP 14 (RFC 2119 dan RFC 8174). Padanan Bahasa Indonesia berikut digunakan dalam uraian utama agar tingkat kewajiban tetap jelas tanpa mengharuskan seluruh kalimat menggunakan istilah bahasa Inggris.

| Istilah | Padanan dan makna |
|---|---|
| MUST | **Harus/wajib:** persyaratan mutlak yang harus dipenuhi dalam cakupan penerapannya. |
| MUST NOT | **Tidak boleh/dilarang:** tindakan atau kondisi yang merupakan larangan mutlak dalam cakupan penerapannya. |
| SHOULD | **Sebaiknya:** rekomendasi kuat yang umumnya diikuti. Penyimpangan dapat diterima jika terdapat alasan kontekstual yang sah dan dampaknya telah dipertimbangkan. |
| SHOULD NOT | **Sebaiknya dihindari:** praktik yang umumnya tidak dianjurkan. Penerapan dapat diterima jika alasan dan konsekuensinya telah dipertimbangkan. |
| MAY | **Boleh/opsional:** pilihan yang dapat diterapkan atau tidak sesuai kebutuhan dan konteks. |

Dalam uraian utama, padanan tersebut digunakan secara konsisten: "harus/wajib" menyatakan MUST; "tidak boleh/dilarang" dan "jangan" menyatakan MUST NOT; "sebaiknya" menyatakan SHOULD; "sebaiknya dihindari" dan "hindari" menyatakan SHOULD NOT; sedangkan "boleh/opsional" menyatakan MAY. Kata-kata tersebut hanya membawa tingkat kewajiban ini ketika digunakan untuk menyatakan ketentuan, bukan ketika muncul sebagai bagian dari uraian deskriptif.

### 1.7 Cara Menggunakan Dokumen

Guidelines ini harus digunakan sebagai referensi sepanjang proses perancangan dan pengembangan produk digital.

Penggunaannya mencakup:

1. **Planning:** memahami kebutuhan pengguna, tujuan produk, dan konteks penggunaan.
2. **Design:** menerapkan prinsip visual, layout, komponen, dan interaksi.
3. **Implementation:** menerjemahkan keputusan desain ke dalam implementasi sesuai platform dan teknologi.
4. **Review:** mengevaluasi konsistensi, usability, accessibility, dan kualitas visual.
5. **Maintenance:** mempertahankan kualitas dan konsistensi desain seiring perkembangan produk.

Tidak semua rekomendasi harus diterapkan secara identik pada setiap produk. Penyimpangan dari SHOULD atau SHOULD NOT dapat dilakukan apabila alasan kontekstual, dampak, dan alternatifnya telah dipertimbangkan serta didokumentasikan.

Ketentuan MUST dan MUST NOT merupakan persyaratan atau larangan mutlak dalam cakupan penerapannya. Ketentuan tersebut tidak dapat dianggap terpenuhi hanya karena penyimpangannya memiliki alasan. Jika suatu persyaratan wajib tidak dapat dipenuhi atau suatu larangan terlanjur dilanggar, kondisi tersebut harus dicatat sebagai ketidaksesuaian beserta dampak, mitigasi, dan keputusan pihak yang berwenang. Penerimaan risiko tidak mengubah ketidaksesuaian menjadi kepatuhan.

### 1.8 Prinsip Kualitas Desain

Setiap hasil desain yang mengacu pada guidelines ini diharapkan memenuhi prinsip kualitas berikut:

- **Purposeful:** setiap elemen memiliki tujuan yang jelas.
- **Clear:** informasi dan fungsi mudah dipahami.
- **Consistent:** penggunaan elemen dan pola interaksi terjaga konsistensinya.
- **Usable:** pengguna dapat menyelesaikan tugas secara efektif dan nyaman.
- **Accessible:** desain mempertimbangkan kebutuhan dan kemampuan pengguna yang beragam.
- **Distinctive:** desain memiliki karakter yang sesuai dengan identitas produk dan tidak sekadar meniru template.
- **Adaptable:** desain dapat menyesuaikan diri dengan platform, perangkat, dan konteks penggunaan.

Prinsip-prinsip tersebut menjadi dasar dalam mengevaluasi kualitas desain pada seluruh bagian guidelines ini.

---

## 2. Core Design Philosophy

Filosofi desain merupakan landasan untuk mengambil keputusan ketika merancang struktur, tampilan, dan perilaku suatu produk digital. Prinsip-prinsip pada bagian ini membantu memastikan bahwa keputusan desain tidak hanya didasarkan pada preferensi visual, tren, atau kebiasaan menggunakan teknologi tertentu, tetapi juga pada tujuan produk dan kebutuhan pengguna.

Filosofi ini berlaku lintas platform dan teknologi. Ketentuan teknis yang lebih spesifik dapat dijelaskan dalam panduan implementasi masing-masing platform, selama tetap sejalan dengan tujuan dan prinsip universal di bawah ini.

### 2.1 Desain Berangkat dari Tujuan

Setiap keputusan desain harus memiliki alasan yang berkaitan dengan tujuan produk, kebutuhan pengguna, atau kebutuhan operasional yang sah.

- Elemen antarmuka harus memiliki fungsi atau kontribusi yang dapat dijelaskan.
- Kompleksitas visual dan interaksi harus sebanding dengan manfaat yang diberikan.
- Fitur, komponen, dan informasi tidak boleh ditambahkan hanya karena sedang populer atau tersedia dalam suatu library.
- Keputusan desain harus membantu pengguna memahami produk atau menyelesaikan tugasnya.

Desain yang menarik secara visual belum tentu tepat apabila tidak mendukung tujuan penggunaan.

### 2.2 Pengguna sebagai Pertimbangan Utama

Desain harus mempertimbangkan kemampuan, kebutuhan, ekspektasi, dan konteks pengguna yang akan menggunakannya.

- Antarmuka harus menggunakan istilah, struktur, dan pola interaksi yang dapat dipahami oleh sasaran penggunanya.
- Desain tidak boleh mengasumsikan bahwa semua pengguna memiliki tingkat pengetahuan, pengalaman, kemampuan, atau perangkat yang sama.
- Kebutuhan pengguna harus dipertimbangkan bersama tujuan produk dan batasan teknis maupun operasional.
- Asumsi tentang perilaku pengguna sebaiknya diuji melalui evaluasi atau umpan balik yang relevan.

Pertimbangan pengguna tidak berarti setiap preferensi individual harus diakomodasi secara terpisah. Tujuannya adalah menghasilkan pengalaman yang dapat digunakan secara efektif oleh kelompok pengguna yang menjadi sasaran produk.

### 2.3 Kejelasan Lebih Utama daripada Dekorasi

Tampilan visual harus membantu pengguna memahami informasi, mengenali fungsi, dan menentukan tindakan berikutnya.

- Informasi penting harus mudah ditemukan dan dibedakan dari informasi pendukung.
- Label, ikon, warna, dan elemen visual harus memiliki makna yang jelas dalam konteks penggunaannya.
- Dekorasi tidak boleh mengganggu keterbacaan, hierarki informasi, atau akses terhadap fungsi utama.
- Penggunaan elemen visual yang ambigu harus dihindari, terutama apabila dapat menyebabkan kesalahan tindakan.

Estetika tetap penting, tetapi harus mendukung komunikasi dan fungsi antarmuka, bukan menggantikannya.

### 2.4 Kesederhanaan yang Tepat Guna

Kesederhanaan berarti mengurangi beban yang tidak diperlukan, bukan menghilangkan informasi atau kemampuan yang dibutuhkan pengguna.

- Alur utama harus dibuat sejelas dan sesingkat mungkin tanpa mengorbankan pemahaman atau kontrol pengguna.
- Informasi dan opsi dapat disusun bertahap apabila seluruhnya tidak perlu ditampilkan sekaligus.
- Detail lanjutan dapat disediakan sesuai konteks, tetapi keberadaannya harus tetap dapat ditemukan.
- Pengurangan elemen tidak boleh menghilangkan petunjuk, umpan balik, atau perlindungan yang diperlukan untuk menyelesaikan tugas.

Desain harus menghindari kompleksitas yang tidak memberikan nilai, sekaligus tidak menyederhanakan pengalaman secara berlebihan hingga menjadi sulit atau membatasi pengguna.

### 2.5 Konsistensi dengan Fleksibilitas

Konsistensi membantu pengguna membangun pemahaman dan memprediksi perilaku antarmuka. Namun, konsistensi tidak mengharuskan semua halaman atau produk memiliki tampilan dan struktur yang identik.

- Elemen dengan fungsi yang sama sebaiknya memiliki representasi dan perilaku yang konsisten dalam konteks yang sebanding.
- Pola yang sudah dikenal pengguna sebaiknya dipertahankan apabila masih sesuai dengan kebutuhan dan konteks.
- Perbedaan pola dapat diterapkan apabila karakteristik tugas, platform, atau pengguna memang membutuhkannya.
- Penyimpangan dari pola yang sudah digunakan harus memiliki alasan yang jelas dan tidak menimbulkan kebingungan.

Konsistensi harus dibangun pada tingkat prinsip, makna, dan perilaku; bukan melalui penyeragaman visual tanpa mempertimbangkan konteks.

### 2.6 Kontekstual dan Adaptif

Desain harus mempertimbangkan lingkungan tempat produk digunakan, termasuk perangkat, ukuran layar, metode input, kondisi penggunaan, dan batasan platform.

- Keputusan desain harus sesuai dengan karakteristik tugas dan konteks penggunaan.
- Tata letak dan interaksi harus dapat menyesuaikan diri terhadap kondisi penggunaan yang relevan.
- Pola dari satu platform tidak boleh diterapkan secara langsung pada platform lain tanpa mempertimbangkan konvensi dan keterbatasannya.
- Adaptasi tidak boleh mengubah makna atau menghilangkan fungsi penting tanpa alasan yang dapat dipertanggungjawabkan.

Prinsip universal memberikan arah yang sama, sedangkan implementasinya dapat berbeda untuk menghasilkan pengalaman yang tepat pada setiap konteks.

### 2.7 Memberikan Kendali dan Umpan Balik

Pengguna harus dapat memahami keadaan sistem dan konsekuensi dari tindakan yang mereka lakukan.

- Antarmuka harus memberikan umpan balik yang sesuai setelah tindakan penting dilakukan.
- Status proses, keberhasilan, kegagalan, dan kondisi yang membutuhkan perhatian harus disampaikan dengan jelas.
- Tindakan yang berdampak besar atau sulit dibatalkan harus memiliki perlindungan yang sesuai dengan tingkat risikonya.
- Pengguna sebaiknya memiliki cara yang wajar untuk membatalkan, mengoreksi, atau memulihkan tindakan apabila memungkinkan.
- Sistem tidak boleh menyamarkan konsekuensi tindakan atau memanipulasi pengguna agar memilih opsi tertentu.

Kendali pengguna harus diseimbangkan dengan kebutuhan keamanan, integritas data, dan batasan operasional produk.

### 2.8 Aksesibilitas sebagai Dasar Desain

Aksesibilitas harus dipertimbangkan sejak awal proses desain, bukan hanya sebagai penyesuaian setelah antarmuka selesai dibuat.

- Informasi dan fungsi penting tidak boleh bergantung pada satu karakteristik sensorik atau metode interaksi saja.
- Keterbacaan, kontras, navigasi, fokus, dan alternatif interaksi harus dipertimbangkan sesuai konteks platform.
- Desain harus menghindari hambatan yang tidak diperlukan bagi pengguna dengan kemampuan dan kondisi penggunaan yang beragam.
- Persyaratan aksesibilitas yang relevan harus diterapkan dan divalidasi pada tahap desain maupun implementasi.

Rincian kriteria dan teknik aksesibilitas dijelaskan lebih lanjut pada bagian Accessibility & Inclusivity.

### 2.9 Kualitas Menyeluruh

Kualitas desain tidak hanya ditentukan oleh tampilan akhir, tetapi juga oleh efektivitas, keandalan, dan kenyamanan pengalaman secara keseluruhan.

- Desain harus mendukung penyelesaian tugas secara efektif dan efisien.
- Perilaku antarmuka harus dapat diprediksi dan tidak menimbulkan kejutan yang tidak perlu.
- Keputusan visual dan interaksi harus mempertimbangkan performa serta keterbatasan perangkat.
- Kondisi kosong, kesalahan, proses berlangsung, dan keadaan tidak biasa harus menjadi bagian dari perancangan.
- Kualitas desain harus dievaluasi berdasarkan penggunaan nyata, bukan hanya penilaian estetika.

### 2.10 Identitas Visual tanpa Ketergantungan pada Template

Produk digital dapat menggunakan pendekatan visual yang berbeda sesuai identitas, tujuan, dan penggunanya.

- Desain harus memiliki karakter yang relevan dengan identitas dan konteks produk.
- Component library, design system, framework, dan template dapat digunakan untuk membantu implementasi, tetapi tidak boleh menjadi satu-satunya dasar keputusan desain.
- Penggunaan komponen siap pakai harus tetap mempertimbangkan kesesuaian fungsi, hierarki, aksesibilitas, dan konsistensi produk.
- Tren visual dapat menjadi inspirasi, tetapi penerapannya harus dinilai berdasarkan manfaat dan kesesuaiannya.

Tidak ada gaya visual, palet warna, tipografi, bentuk komponen, atau library tertentu yang diwajibkan untuk seluruh produk.

### 2.11 Menyeimbangkan Prinsip dan Kebutuhan Proyek

Prinsip dalam guidelines ini harus digunakan sebagai dasar pengambilan keputusan, bukan sebagai resep yang diterapkan secara mekanis tanpa mempertimbangkan konteks.

Ketika beberapa prinsip memiliki tuntutan yang berbeda, keputusan harus mempertimbangkan:

1. Dampaknya terhadap kemampuan pengguna menyelesaikan tugas.
2. Risiko terhadap keselamatan, privasi, keamanan, dan integritas data.
3. Kebutuhan serta karakteristik pengguna sasaran.
4. Konteks penggunaan dan konvensi platform.
5. Batasan teknis, operasional, dan sumber daya yang relevan.

Rekomendasi dapat disesuaikan berdasarkan konteks apabila alasan, dampak, dan alternatifnya dapat dipertanggungjawabkan. Ketentuan wajib atau larangan mutlak tidak boleh dikesampingkan hanya berdasarkan preferensi atau batasan proyek. Jika pemenuhannya tidak memungkinkan, catat sebagai ketidaksesuaian dan tangani melalui proses keputusan serta penerimaan risiko pada Design Review & Validation.

Prinsip-prinsip pada bagian ini menjadi landasan bagi pembahasan yang lebih spesifik pada bagian berikutnya, mulai dari user-centered design hingga design review dan validation.

## 3. User-Centered Design

User-Centered Design (UCD) adalah pendekatan perancangan yang menempatkan pemahaman terhadap pengguna, tujuan, dan konteks penggunaan sebagai bagian dari proses pengambilan keputusan. Pendekatan ini memastikan bahwa kebutuhan pengguna dipertimbangkan sejak perencanaan hingga evaluasi, bukan hanya setelah implementasi selesai.

UCD bukan sekadar kegiatan mengumpulkan pendapat pengguna. Informasi yang diperoleh harus diterjemahkan menjadi kebutuhan, prioritas, keputusan desain, dan kriteria evaluasi yang dapat ditelusuri.

### 3.1 Memahami Pengguna dan Konteks Penggunaan

Sebelum menentukan solusi desain, tim harus memahami siapa pengguna sasaran dan dalam kondisi apa produk akan digunakan.

Pemahaman tersebut sebaiknya mencakup:

- Karakteristik dan kelompok pengguna yang relevan dengan tujuan produk.
- Tujuan, kebutuhan, motivasi, dan tugas yang ingin diselesaikan.
- Tingkat pengetahuan, pengalaman, serta familiaritas terhadap domain produk.
- Perangkat, lingkungan, metode input, dan kondisi penggunaan.
- Hambatan, keterbatasan, serta kebutuhan aksesibilitas yang mungkin memengaruhi penggunaan.
- Faktor sosial, bahasa, budaya, dan organisasi apabila relevan dengan konteks produk.

Karakteristik pengguna tidak boleh ditentukan hanya berdasarkan asumsi internal atau stereotip. Apabila informasi belum tersedia, asumsi harus dinyatakan sebagai hipotesis yang perlu divalidasi.

### 3.2 Mengidentifikasi Kebutuhan dan Tujuan Pengguna

Kebutuhan pengguna harus dirumuskan berdasarkan masalah atau tujuan yang ingin mereka selesaikan, bukan langsung diterjemahkan menjadi daftar fitur.

- Bedakan kebutuhan pengguna dari solusi yang diusulkan.
- Identifikasi tugas utama, tugas pendukung, dan kondisi yang dapat menghambat penyelesaiannya.
- Tentukan kebutuhan berdasarkan prioritas, frekuensi, dampak, dan risiko.
- Pertimbangkan kebutuhan pengguna baru maupun pengguna berpengalaman.
- Hindari menambahkan fungsi yang tidak memiliki hubungan jelas dengan kebutuhan atau tujuan produk.

Kebutuhan yang dirumuskan dengan baik membantu tim mengevaluasi apakah suatu fitur benar-benar diperlukan dan apakah solusi yang dipilih menyelesaikan masalah yang tepat.

### 3.3 Menggunakan Data dan Riset yang Relevan

Keputusan desain sebaiknya didukung oleh bukti yang sesuai dengan pertanyaan dan tahap pengembangan.

Metode yang dapat digunakan antara lain:

- Wawancara untuk memahami pengalaman, motivasi, dan kesulitan pengguna.
- Observasi untuk mengetahui bagaimana tugas dilakukan dalam konteks nyata.
- Survei untuk mengumpulkan pola atau kecenderungan dari kelompok responden yang lebih luas.
- Analisis penggunaan produk untuk memahami perilaku aktual, dengan memperhatikan privasi dan keterbatasan data.
- Usability testing untuk mengidentifikasi hambatan ketika pengguna menyelesaikan tugas.
- Analisis dukungan pelanggan, umpan balik, dan laporan masalah untuk menemukan kebutuhan yang belum terpenuhi.

Pemilihan metode harus mempertimbangkan tujuan riset, karakteristik responden, sumber daya, dan kualitas bukti yang dibutuhkan. Angka kuantitatif tidak selalu menjelaskan alasan di balik perilaku, sedangkan temuan kualitatif tidak boleh dianggap mewakili seluruh populasi tanpa dasar yang memadai.

### 3.4 Mewakili Pengguna secara Bertanggung Jawab

Representasi pengguna dapat membantu tim memahami kelompok sasaran dan menjaga fokus selama proses desain. Representasi tersebut harus didasarkan pada informasi yang relevan dan tidak disajikan seolah-olah merupakan fakta apabila hanya berupa asumsi.

- Persona, archetype, atau profil pengguna dapat digunakan apabila membantu menjelaskan kebutuhan dan pola perilaku yang relevan.
- Setiap representasi harus memiliki tujuan penggunaan yang jelas dan didukung oleh data atau asumsi yang dinyatakan secara terbuka.
- Hindari membuat profil yang terlalu rinci tetapi tidak berpengaruh terhadap keputusan desain.
- Jangan menganggap satu persona mewakili seluruh variasi pengguna.
- Perbarui representasi apabila bukti baru menunjukkan perubahan kebutuhan atau karakteristik kelompok sasaran.

Representasi pengguna merupakan alat bantu komunikasi dan pengambilan keputusan, bukan pengganti riset atau validasi langsung.

### 3.5 Memetakan Tugas dan Perjalanan Pengguna

Alur penggunaan harus dipahami dari sudut pandang tugas yang ingin diselesaikan pengguna, termasuk langkah sebelum dan sesudah berinteraksi dengan antarmuka.

Tim dapat menggunakan artefak seperti task flow, user flow, atau user journey apabila sesuai dengan kompleksitas produk.

Pemetaan sebaiknya mengidentifikasi:

- Tujuan yang ingin dicapai pada setiap tahap.
- Langkah, pilihan, dan informasi yang dibutuhkan pengguna.
- Titik keputusan dan perpindahan antarbagian atau kanal.
- Hambatan, pengulangan, dan potensi kesalahan.
- Kondisi berhasil, gagal, tertunda, atau terhenti.
- Peluang untuk mengurangi usaha yang tidak diperlukan.

Pemetaan tidak harus dibuat untuk setiap interaksi kecil. Gunakan tingkat detail yang sebanding dengan kompleksitas, risiko, dan pentingnya tugas.

### 3.6 Melibatkan Pengguna secara Proporsional

Keterlibatan pengguna harus disesuaikan dengan tahap pengembangan dan tingkat ketidakpastian keputusan.

- Libatkan pengguna yang relevan ketika kebutuhan atau pola penggunaan belum dipahami dengan cukup baik.
- Uji konsep atau prototipe sebelum keputusan desain yang mahal atau sulit diubah ditetapkan, apabila memungkinkan.
- Libatkan kelompok pengguna yang beragam dan relevan, terutama ketika produk digunakan oleh kelompok dengan kebutuhan berbeda.
- Jangan menganggap persetujuan satu atau beberapa responden sebagai bukti bahwa solusi sesuai untuk seluruh pengguna.
- Apabila keterlibatan langsung tidak memungkinkan, gunakan bukti sekunder yang dapat dipertanggungjawabkan dan catat keterbatasannya.

Tingkat keterlibatan dapat berbeda berdasarkan skala proyek. Namun, keputusan yang memiliki dampak besar terhadap pengguna sebaiknya tidak hanya mengandalkan preferensi atau intuisi tim.

### 3.7 Memvalidasi Solusi terhadap Kebutuhan Pengguna

Validasi bertujuan untuk mengetahui apakah solusi yang dirancang membantu pengguna mencapai tujuan dengan cara yang dapat dipahami dan digunakan.

Evaluasi dapat mempertimbangkan:

- Apakah pengguna dapat menyelesaikan tugas yang menjadi tujuan utama.
- Apakah langkah, istilah, dan informasi dapat dipahami.
- Apakah terjadi kesalahan, kebingungan, atau hambatan yang tidak diperlukan.
- Apakah pengguna dapat mengetahui status dan hasil tindakannya.
- Apakah solusi dapat digunakan dalam konteks dan kondisi yang relevan.
- Apakah terdapat dampak negatif yang tidak diperkirakan.

Kriteria keberhasilan harus disesuaikan dengan tujuan evaluasi. Waktu penyelesaian, tingkat keberhasilan tugas, jumlah kesalahan, dan umpan balik pengguna dapat digunakan apabila relevan, tetapi tidak satu pun metrik tersebut cukup untuk menjelaskan kualitas pengalaman secara keseluruhan.

### 3.8 Iterasi Berdasarkan Temuan

UCD merupakan proses berulang. Temuan dari riset dan evaluasi harus digunakan untuk memperbaiki keputusan desain, bukan hanya dikumpulkan sebagai dokumentasi.

- Prioritaskan temuan berdasarkan dampak terhadap pengguna, frekuensi, tingkat risiko, dan cakupan masalah.
- Bedakan masalah yang teramati dari dugaan penyebabnya.
- Tentukan tindakan perbaikan dan alasan prioritasnya.
- Uji kembali perubahan yang berpotensi memengaruhi keberhasilan tugas atau perilaku pengguna.
- Catat masalah yang belum dapat diselesaikan beserta batasan atau risikonya.

Iterasi tidak berarti setiap masukan harus diterapkan. Tim harus menilai relevansi, bukti, dampak, dan kesesuaiannya dengan tujuan produk sebelum menentukan perubahan.

### 3.9 Mempertimbangkan Privasi dan Etika Riset

Pengumpulan dan penggunaan informasi pengguna harus dilakukan secara bertanggung jawab.

- Informasikan tujuan pengumpulan data kepada partisipan dengan bahasa yang dapat dipahami.
- Kumpulkan hanya data yang diperlukan untuk tujuan riset atau evaluasi.
- Dapatkan persetujuan yang sesuai sebelum melibatkan partisipan atau menggunakan data yang memerlukan persetujuan.
- Lindungi informasi pribadi dan batasi akses sesuai kebutuhan.
- Hindari pertanyaan, metode, atau skenario yang memanipulasi atau menekan partisipan.
- Sajikan temuan secara jujur, termasuk keterbatasan dan kemungkinan bias.

Ketentuan privasi dan etika yang berlaku dapat berbeda berdasarkan wilayah, organisasi, dan jenis data. Tim harus mengikuti persyaratan yang relevan untuk proyeknya.

### 3.10 Menyeimbangkan Kebutuhan Pengguna dan Batasan Produk

Kebutuhan pengguna harus menjadi pertimbangan utama, tetapi keputusan produk juga dipengaruhi oleh tujuan bisnis, persyaratan organisasi, keamanan, aksesibilitas, kelayakan teknis, dan sumber daya.

Ketika kebutuhan tersebut saling berbenturan:

1. Identifikasi kebutuhan dan pihak yang terdampak.
2. Jelaskan batasan dan risiko dari setiap alternatif.
3. Prioritaskan keselamatan, privasi, keamanan, aksesibilitas, serta integritas pengalaman pengguna.
4. Pilih solusi yang paling sesuai dengan tujuan dan bukti yang tersedia.
5. Dokumentasikan kompromi penting dan dampaknya terhadap pengguna.

Batasan proyek tidak boleh digunakan sebagai alasan otomatis untuk mengabaikan kebutuhan pengguna. Jika kebutuhan tertentu belum dapat dipenuhi, keterbatasannya harus dipahami dan ditangani secara transparan.

Penerapan UCD harus berlangsung secara proporsional dan berkelanjutan. Kedalaman riset maupun evaluasi dapat disesuaikan dengan skala proyek, tetapi keputusan desain tetap harus memiliki dasar yang dapat dijelaskan dan diuji.

## 4. Information Architecture

Information Architecture (IA) adalah proses menyusun, mengelompokkan, memberi nama, dan menghubungkan informasi serta fungsi agar pengguna dapat memahami ruang informasi produk dan menemukan hal yang dibutuhkan. Bagian ini berfokus pada struktur informasi dan hubungan antarbagian, bukan pada riset pengguna atau teknik visualisasi tata letak.

Struktur informasi harus mengikuti kebutuhan dan tugas yang telah diidentifikasi melalui proses User-Centered Design. IA menjadi dasar bagi navigasi, pencarian, pengelompokan konten, dan pengembangan struktur produk.

### 4.1 Menentukan Ruang Lingkup dan Inventaris Informasi

Sebelum menetapkan struktur, tim harus memahami jenis informasi dan fungsi yang akan disediakan oleh produk.

- Identifikasi konten, fitur, entitas, dan sumber informasi yang termasuk dalam ruang lingkup produk.
- Catat tujuan, pemilik, status, serta hubungan penting dari setiap kelompok informasi apabila relevan.
- Bedakan informasi yang ditujukan kepada pengguna dari informasi internal atau teknis yang tidak perlu ditampilkan.
- Identifikasi konten yang berulang, tumpang tindih, usang, atau tidak lagi memiliki tujuan yang jelas.
- Tentukan batas ruang lingkup agar struktur tidak berkembang tanpa kebutuhan yang dapat dijelaskan.

Inventaris dapat berupa daftar konten, katalog fitur, atau content inventory. Bentuk dokumentasinya dapat disesuaikan dengan skala dan kompleksitas produk.

### 4.2 Mengelompokkan Informasi secara Bermakna

Informasi harus dikelompokkan berdasarkan hubungan dan makna yang dapat dipahami dalam konteks produk.

- Kelompokkan konten atau fungsi yang memiliki tujuan, topik, atau hubungan konseptual yang jelas.
- Gunakan kategori yang memiliki batas dan cakupan yang dapat dijelaskan.
- Hindari kategori yang tumpang tindih tanpa aturan keanggotaan yang jelas.
- Jangan membuat kategori hanya untuk mengisi struktur atau menyeimbangkan jumlah item.
- Hindari pengelompokan yang terlalu luas sehingga makna kategori tidak lagi membantu pengguna membedakan isi.
- Hindari pemecahan yang terlalu rinci apabila justru menambah beban navigasi.

Satu informasi dapat memiliki lebih dari satu jalur pengelompokan apabila hubungan tersebut memang berguna, tetapi struktur utamanya harus tetap dapat dipahami dan dikelola.

### 4.3 Menetapkan Hierarki dan Hubungan Informasi

Hierarki harus menunjukkan hubungan antara kategori, subkategori, halaman, dan unit informasi secara logis.

- Susun tingkat hierarki berdasarkan hubungan konseptual dan kebutuhan menemukan informasi, bukan semata-mata mengikuti struktur organisasi internal.
- Pastikan setiap tingkat memiliki fungsi yang jelas dan tidak mengulang peran tingkat lain.
- Batasi kedalaman hierarki sesuai kompleksitas konten dan kemampuan pengguna memahami hubungan antarbagian.
- Sediakan hubungan silang ketika informasi berkaitan dengan lebih dari satu topik atau alur tugas.
- Hindari struktur yang membuat informasi penting tersembunyi terlalu dalam atau hanya dapat dicapai melalui satu jalur yang tidak intuitif.

Tidak ada jumlah tingkat hierarki yang berlaku untuk semua produk. Kedalaman struktur harus ditentukan berdasarkan kompleksitas dan divalidasi terhadap tugas yang perlu diselesaikan.

### 4.4 Menggunakan Label dan Terminologi yang Jelas

Label adalah nama yang digunakan untuk kategori, navigasi, halaman, tindakan, dan kelompok informasi. Label harus menyampaikan makna secara konsisten.

- Gunakan istilah yang familiar dan sesuai dengan bahasa serta konteks produk.
- Pilih label yang spesifik dan cukup membedakan satu kategori dari kategori lain.
- Gunakan pola penamaan yang konsisten untuk item dengan fungsi atau tingkat hierarki yang sebanding.
- Hindari jargon internal, singkatan yang tidak umum, istilah ambigu, dan label yang terlalu generik.
- Jangan menggunakan label yang menjanjikan isi atau fungsi yang tidak tersedia di dalamnya.
- Jika istilah teknis tidak dapat dihindari, berikan penjelasan yang sesuai dengan konteks penggunaannya.

Label yang ringkas tidak selalu lebih baik apabila menghilangkan makna penting. Kejelasan harus lebih diutamakan daripada pemendekan istilah semata.

### 4.5 Merancang Struktur Navigasi

Navigasi harus merepresentasikan struktur informasi dan membantu pengguna berpindah ke bagian yang relevan.

- Sediakan jalur navigasi yang sesuai dengan cakupan dan kompleksitas produk.
- Bedakan navigasi utama, navigasi kontekstual, dan navigasi pendukung berdasarkan perannya.
- Gunakan susunan dan istilah yang konsisten pada bagian yang memiliki fungsi sebanding.
- Tunjukkan lokasi atau konteks pengguna saat berpindah di dalam struktur yang kompleks.
- Pastikan bagian penting tidak hanya dapat ditemukan melalui satu jalur apabila alternatif yang wajar diperlukan.
- Hindari menampilkan seluruh kemungkinan tujuan dalam satu tingkat navigasi apabila pengelompokan bertahap akan lebih mudah dipahami.

Pola navigasi seperti global navigation, local navigation, breadcrumbs, tab, atau navigasi berbasis konteks dapat digunakan sesuai kebutuhan. Tidak satu pun pola tersebut wajib diterapkan pada semua produk.

### 4.6 Menyediakan Pencarian dan Penemuan Informasi

Pencarian dapat melengkapi navigasi, terutama pada produk dengan konten yang banyak, struktur yang luas, atau kebutuhan menemukan item tertentu secara langsung.

- Sediakan pencarian apabila jumlah, variasi, atau pola penggunaan informasi membuat navigasi saja tidak memadai.
- Tentukan cakupan pencarian dengan jelas, termasuk jenis konten atau atribut yang dapat dicari.
- Gunakan istilah dan metadata yang konsisten agar hasil pencarian relevan.
- Sediakan hasil yang dapat dikenali, dengan informasi pembeda yang cukup untuk membantu pengguna memilih.
- Tangani kondisi tanpa hasil, kueri yang tidak sesuai, dan kegagalan pencarian dengan petunjuk yang berguna.
- Sediakan penyaringan atau pengurutan apabila benar-benar membantu mempersempit kumpulan hasil.

Pencarian bukan pengganti struktur informasi yang baik. Pengguna tetap harus dapat memahami konteks dan hubungan informasi, termasuk ketika mereka tidak menggunakan fitur pencarian.

### 4.7 Menjaga Konsistensi Struktur Konten dan Metadata

Konten dengan jenis atau fungsi yang sebanding sebaiknya mengikuti struktur dan metadata yang konsisten.

- Tetapkan atribut atau metadata yang diperlukan untuk membedakan, mengelompokkan, mengurutkan, atau menemukan konten.
- Gunakan definisi dan format metadata yang konsisten pada seluruh bagian yang relevan.
- Bedakan metadata yang terlihat oleh pengguna dari metadata internal sistem.
- Hindari atribut yang tidak memiliki tujuan penggunaan atau pemeliharaan yang jelas.
- Pastikan hubungan antara konten, kategori, dan metadata tidak menghasilkan informasi yang saling bertentangan.
- Pertimbangkan status, kepemilikan, versi, atau tanggal pembaruan apabila informasi tersebut memengaruhi kepercayaan dan penggunaan konten.

Struktur konten yang konsisten membantu pengelolaan jangka panjang dan mengurangi perbedaan yang tidak disengaja antarbagian produk.

### 4.8 Mendukung Perubahan dan Pertumbuhan Produk

IA harus dapat berkembang ketika konten, fitur, atau kebutuhan produk berubah, tanpa mengorbankan keterpahaman struktur yang sudah ada.

- Gunakan kategori dan hubungan yang cukup stabil untuk mengakomodasi penambahan konten yang dapat diperkirakan.
- Hindari membuat hierarki yang terlalu bergantung pada jumlah item saat ini.
- Tetapkan aturan untuk menambahkan, memindahkan, menggabungkan, mengarsipkan, atau menghapus kategori dan konten.
- Pertimbangkan dampak perubahan struktur terhadap tautan, navigasi, referensi, dan kebiasaan pengguna yang sudah terbentuk.
- Pertahankan akses atau sediakan pengalihan yang sesuai apabila lokasi informasi berubah dan tautan lama masih mungkin digunakan.
- Dokumentasikan perubahan struktur yang berdampak luas agar pengelolaannya konsisten.

Fleksibilitas tidak berarti struktur harus mengakomodasi semua kemungkinan sejak awal. Kompleksitas tambahan harus sebanding dengan kebutuhan yang nyata atau dapat diperkirakan secara masuk akal.

### 4.9 Memvalidasi Arsitektur Informasi

Struktur informasi harus dievaluasi untuk memastikan bahwa pengelompokan, label, dan jalur penemuan dapat dipahami serta mendukung tugas pengguna.

Validasi dapat menggunakan metode yang sesuai dengan pertanyaan evaluasi, antara lain:

- **Card sorting** untuk mempelajari cara peserta mengelompokkan informasi.
- **Tree testing** untuk mengevaluasi apakah pengguna dapat menemukan tujuan melalui struktur hierarki dan label.
- Evaluasi navigasi untuk mengidentifikasi jalur yang membingungkan atau tidak konsisten.
- Analisis kueri pencarian dan hasil tanpa temuan untuk mengenali kesenjangan istilah atau struktur.
- Review inventaris dan metadata untuk menemukan duplikasi, kategori kosong, atau konten yang tidak memiliki tempat yang tepat.

Hasil validasi harus ditafsirkan sesuai karakteristik peserta, tugas, dan batasan metode. Temuan tidak boleh dianggap mewakili seluruh pengguna tanpa dasar yang memadai.

### 4.10 Prinsip Keputusan Arsitektur Informasi

Ketika menentukan atau mengubah IA, keputusan harus mempertimbangkan:

1. Apakah pengelompokan dan label menyampaikan makna yang jelas?
2. Apakah pengguna dapat menemukan informasi melalui jalur yang masuk akal?
3. Apakah hubungan antarbagian mencerminkan kebutuhan dan tugas produk?
4. Apakah struktur menghindari duplikasi, ambiguitas, dan kedalaman yang tidak perlu?
5. Apakah pencarian, navigasi, dan metadata saling mendukung?
6. Apakah struktur dapat dipelihara dan berkembang tanpa perubahan yang membingungkan?

Keputusan penting mengenai kategori, terminologi, dan perubahan hierarki sebaiknya didokumentasikan apabila memengaruhi banyak bagian produk atau berpotensi mengubah cara pengguna menemukan informasi.

## 5. Layout & Composition

Layout dan composition mengatur bagaimana area antarmuka, konten, dan elemen fungsional ditempatkan serta dihubungkan dalam suatu halaman atau tampilan. Tujuannya adalah membentuk susunan yang mendukung tugas pengguna, mencerminkan struktur informasi, dan bekerja sesuai konteks produk.

Bagian ini membahas organisasi ruang dan susunan elemen secara keseluruhan. Penekanan visual untuk menentukan tingkat kepentingan dibahas pada Visual Hierarchy; aturan tipografi, warna, dan jarak terperinci dibahas pada bagian masing-masing. Adaptasi terhadap ukuran layar dan perangkat dibahas pada Responsive & Adaptive Design.

### 5.1 Menentukan Layout Berdasarkan Tujuan dan Konten

Layout harus ditentukan berdasarkan tujuan halaman, jenis konten, dan tindakan yang perlu dilakukan pengguna, bukan semata-mata mengikuti pola atau template yang sedang populer.

- Identifikasi tujuan utama setiap halaman atau tampilan sebelum menentukan susunannya.
- Tempatkan konten dan fungsi berdasarkan hubungan serta kebutuhan penggunaannya.
- Pilih komposisi yang sesuai dengan karakter konten, seperti membaca, membandingkan, mengelola data, membuat konten, atau menyelesaikan tugas bertahap.
- Hindari menambahkan panel, kolom, atau wadah yang tidak memiliki fungsi yang jelas.
- Jangan memaksakan satu layout ke seluruh halaman apabila kebutuhan konten dan tugasnya berbeda.

Layout yang baik membantu pengguna memahami bagaimana bagian-bagian halaman saling berhubungan dan bagaimana mereka dapat melanjutkan tugas.

### 5.2 Menyusun Area dan Wilayah Konten

Halaman dapat dibagi menjadi beberapa wilayah berdasarkan fungsi, misalnya area navigasi, area kerja utama, panel pendukung, atau area tindakan.

- Pisahkan wilayah berdasarkan perbedaan fungsi atau konteks yang bermakna.
- Pastikan area utama memperoleh ruang yang memadai untuk menjalankan tugas inti.
- Tempatkan fungsi pendukung dekat dengan konten atau aktivitas yang terkait apabila kedekatan tersebut membantu pemahaman.
- Hindari fragmentasi halaman menjadi terlalu banyak panel yang membuat konteks terpecah.
- Gunakan pembatas, latar, atau wadah hanya apabila membantu menjelaskan hubungan antarwilayah.
- Pertahankan hubungan yang jelas antara konten utama dan kontrol yang memengaruhinya.

Pembagian area harus mencerminkan model kerja produk, bukan sekadar meniru struktur teknis atau organisasi internal.

### 5.3 Menggunakan Grid dan Kolom secara Terarah

Grid dan kolom dapat membantu menyusun konten secara teratur serta menjaga hubungan antarbagian.

- Gunakan sistem grid apabila membantu mengatur alignment, lebar konten, atau hubungan antarwilayah.
- Tentukan jumlah dan ukuran kolom berdasarkan kebutuhan konten serta pola penggunaan.
- Pastikan elemen yang saling berkaitan mengikuti acuan susunan yang konsisten.
- Hindari penggunaan grid yang membatasi konten atau menghasilkan ruang kosong yang tidak memiliki tujuan.
- Jangan menganggap jumlah kolom tertentu sebagai standar universal untuk semua jenis halaman.
- Gunakan susunan bebas apabila karakter konten memang membutuhkan komposisi yang tidak cocok dengan grid kaku.

Grid adalah alat bantu komposisi, bukan tujuan desain. Penggunaannya harus mendukung keteraturan tanpa membuat seluruh halaman terasa seragam.

### 5.4 Menjaga Alignment dan Hubungan Antar Elemen

Alignment membantu membentuk keteraturan dan memperjelas hubungan antar elemen dalam sebuah komposisi.

- Sejajarkan elemen yang memiliki hubungan fungsi atau struktur apabila hal tersebut memudahkan pemindaian dan pemahaman.
- Gunakan acuan alignment yang konsisten dalam area yang sama.
- Hindari pergeseran posisi yang tidak memiliki alasan fungsional atau komposisional.
- Pastikan label, kontrol, konten, dan tindakan yang saling terkait tersusun dengan hubungan yang mudah dikenali.
- Jangan memaksakan alignment identik pada elemen yang memiliki kebutuhan atau perilaku berbeda.

Alignment harus mendukung hubungan yang bermakna. Keseragaman posisi tanpa mempertimbangkan fungsi dapat justru mengaburkan struktur.

### 5.5 Mengelompokkan Konten dan Fungsi yang Berkaitan

Elemen yang memiliki hubungan konseptual atau digunakan dalam tugas yang sama sebaiknya disusun sebagai satu kelompok yang dapat dikenali.

- Tempatkan informasi dan kontrol yang saling berkaitan dalam kedekatan yang masuk akal.
- Pisahkan kelompok dengan fungsi berbeda agar konteksnya tidak tercampur.
- Gunakan section, panel, daftar, tabel, atau pola pengelompokan lain berdasarkan sifat kontennya.
- Hindari membungkus setiap elemen ke dalam card atau container terpisah tanpa kebutuhan yang jelas.
- Pastikan pengelompokan tidak menyembunyikan hubungan lintas bagian yang penting.
- Pertahankan pola pengelompokan yang konsisten untuk konten dengan struktur dan fungsi sebanding.

Pengelompokan harus menjelaskan hubungan konten, bukan menambah lapisan dekoratif yang membuat halaman semakin padat.

### 5.6 Mengelola Kepadatan dan Ruang Kosong

Komposisi harus memiliki kepadatan yang sesuai dengan jenis tugas, jumlah informasi, dan konteks penggunaan.

- Sesuaikan kepadatan konten dengan kebutuhan aktivitas, seperti membaca, memantau, membandingkan, atau mengelola banyak item.
- Sediakan ruang kosong yang membantu memisahkan kelompok dan menjaga komposisi tidak terasa sesak.
- Hindari ruang kosong berlebihan yang membuat hubungan konten terputus atau mengharuskan perpindahan yang tidak perlu.
- Jangan mengurangi ruang antar elemen secara ekstrem hanya untuk menampilkan lebih banyak konten.
- Pertimbangkan kebutuhan pengguna yang memerlukan tampilan ringkas maupun tampilan yang lebih lapang apabila produk mendukung konfigurasi tersebut.

Bagian Spacing & Sizing menetapkan prinsip dan aturan jarak serta ukuran yang lebih terperinci. Di sini, ruang kosong diperlakukan sebagai bagian dari organisasi komposisi.

### 5.7 Memprioritaskan Konten Utama dan Tindakan Kontekstual

Susunan halaman harus memudahkan pengguna mengakses konten dan tindakan yang relevan dengan tujuan tampilan tersebut.

- Pastikan konten inti tidak tersisih oleh elemen pendukung atau dekoratif.
- Tempatkan tindakan yang berkaitan dengan suatu objek atau bagian di lokasi yang mudah diasosiasikan dengannya.
- Hindari memisahkan kontrol penting terlalu jauh dari konten yang dikendalikannya tanpa alasan yang jelas.
- Kelompokkan tindakan sekunder agar tidak mengganggu alur utama.
- Pertimbangkan keadaan halaman yang berbeda, seperti kosong, memuat, memiliki banyak data, atau menampilkan pesan kesalahan.

Penempatan elemen harus memperhatikan konteks tugas. Aturan mengenai penekanan tingkat kepentingan dan kontras antar elemen dijelaskan pada bagian Visual Hierarchy.

### 5.8 Memilih Komposisi yang Sesuai dengan Pola Tugas

Tidak semua tugas membutuhkan susunan halaman yang sama. Komposisi harus mengikuti cara pengguna bekerja dengan konten dan fungsi produk.

Contoh pendekatan yang dapat dipertimbangkan:

- **Single-column layout:** membaca atau mengisi konten dalam urutan yang relatif linear.
- **Multi-column layout:** membandingkan atau menampilkan beberapa kelompok informasi yang perlu dilihat bersamaan.
- **Master-detail layout:** memilih item dari satu area dan melihat rincian pada area lain.
- **Split-view layout:** bekerja dengan dua konteks yang saling berkaitan secara bersamaan.
- **Dashboard layout:** memantau beberapa ringkasan atau indikator yang mendukung pengambilan keputusan.
- **Form layout:** memasukkan atau mengubah data melalui urutan dan kelompok field yang logis.

Contoh tersebut bukan daftar pola wajib atau eksklusif. Pilihan komposisi harus didasarkan pada tugas, kompleksitas, dan konteks penggunaan, serta tidak boleh menambah perpindahan atau beban kognitif tanpa manfaat yang sepadan.

### 5.9 Menjaga Konsistensi Komposisi tanpa Penyeragaman

Konsistensi layout membantu pengguna memahami pola antarmuka, tetapi tidak mengharuskan seluruh halaman memiliki komposisi identik.

- Gunakan pola susunan yang konsisten untuk halaman dengan tujuan dan struktur konten yang sebanding.
- Pertahankan posisi atau hubungan area yang sudah menjadi ekspektasi pengguna apabila masih sesuai.
- Berikan variasi ketika jenis tugas atau karakter konten memang membutuhkan komposisi berbeda.
- Hindari perubahan layout yang tidak memiliki manfaat jelas dan dapat mengganggu orientasi pengguna.
- Pastikan variasi tetap mempertahankan hubungan yang dapat dikenali antara navigasi, konten, dan fungsi pendukung.

Konsistensi harus membantu pengguna mempelajari pola produk. Penyeragaman yang mengabaikan kebutuhan halaman bukanlah tujuan.

### 5.10 Mengevaluasi Layout dan Composition

Layout harus dievaluasi berdasarkan kemampuan komposisi mendukung pemahaman dan penyelesaian tugas, bukan hanya berdasarkan tampilan statis.

Evaluasi dapat mempertimbangkan:

- Apakah susunan halaman sesuai dengan tujuan dan jenis kontennya?
- Apakah hubungan antarwilayah dan kelompok konten dapat dipahami?
- Apakah pengguna dapat menemukan konten dan kontrol yang relevan tanpa perpindahan yang tidak perlu?
- Apakah kepadatan komposisi sesuai dengan tugas yang dilakukan?
- Apakah layout tetap dapat digunakan ketika konten berubah, bertambah, atau berada dalam kondisi tidak biasa?
- Apakah variasi komposisi antarhalaman tetap terasa sebagai bagian dari produk yang sama?

Evaluasi dapat dilakukan melalui inspeksi desain, walkthrough tugas, prototipe, dan pengujian bersama pengguna. Temuan harus digunakan untuk memperbaiki susunan yang menghambat pemahaman atau alur kerja.

## 6. Visual Hierarchy

Visual hierarchy mengatur bagaimana tingkat kepentingan informasi dan elemen antarmuka dikenali melalui penekanan visual. Hierarki yang jelas membantu pengguna memahami apa yang perlu diperhatikan terlebih dahulu, membedakan informasi utama dari pendukung, dan mengenali tindakan yang relevan dalam konteks tertentu.

Bagian ini membahas prinsip penekanan dan prioritas visual. Susunan ruang dan penempatan wilayah dibahas pada Layout & Composition; aturan rinci tipografi, warna, serta jarak dan ukuran dibahas pada bagian masing-masing. Hierarki visual harus tetap mempertimbangkan aksesibilitas dan tidak boleh bergantung pada satu isyarat visual saja.

### 6.1 Menetapkan Prioritas Informasi

Tingkat penekanan harus mencerminkan kepentingan informasi terhadap tujuan halaman dan tugas pengguna.

- Tentukan informasi atau fungsi yang paling penting berdasarkan kebutuhan pengguna pada konteks tampilan tersebut.
- Bedakan informasi utama, informasi pendukung, metadata, dan dekorasi berdasarkan perannya.
- Berikan penekanan lebih kuat pada informasi yang diperlukan untuk memahami konteks atau menyelesaikan tugas inti.
- Jangan memberikan penekanan yang sama kepada seluruh elemen karena hal tersebut menghilangkan perbedaan prioritas.
- Hindari menjadikan promosi, dekorasi, atau elemen sekunder lebih dominan daripada kebutuhan utama pengguna tanpa alasan yang sah.
- Tinjau prioritas berdasarkan konteks; satu elemen dapat menjadi utama pada satu tampilan dan bersifat pendukung pada tampilan lain.

Hierarki bukan penilaian permanen terhadap suatu elemen, melainkan representasi prioritas dalam konteks penggunaan tertentu.

### 6.2 Membangun Tingkatan Penekanan

Antarmuka harus memiliki tingkatan penekanan yang dapat dikenali dan digunakan secara konsisten.

- Gunakan sejumlah tingkat penekanan yang cukup untuk membedakan informasi utama, sekunder, dan tersier.
- Pastikan perbedaan antar tingkat terlihat bermakna, bukan sekadar variasi dekoratif yang sulit dibedakan.
- Terapkan penekanan yang lebih kuat secara selektif pada elemen yang benar-benar membutuhkan perhatian.
- Hindari terlalu banyak elemen yang tampil sebagai fokus utama secara bersamaan.
- Pertahankan pola penekanan yang sebanding pada elemen dengan peran dan konteks yang serupa.
- Jangan mengandalkan satu tingkat penekanan untuk seluruh konten apabila kompleksitas informasi membutuhkan struktur yang lebih berlapis.

Tingkatan harus cukup jelas untuk membantu pemindaian, tetapi tidak berlebihan hingga membuat tampilan terasa kompetitif atau bising.

### 6.3 Menggunakan Isyarat Visual secara Terarah

Hierarki dapat dibentuk melalui kombinasi beberapa isyarat visual, misalnya ukuran, bobot, warna, kontras, bentuk, posisi, dan ruang relatif.

- Pilih isyarat yang sesuai dengan makna dan prioritas elemen.
- Gunakan kombinasi isyarat secara konsisten agar perbedaan tingkat kepentingan mudah dikenali.
- Hindari penggunaan variasi visual yang tidak memiliki makna atau justru memberi kesan prioritas yang keliru.
- Jangan menggunakan warna atau bentuk sebagai satu-satunya pembeda untuk informasi yang penting.
- Pastikan penekanan visual tidak mengurangi keterbacaan atau membuat elemen lain sulit dikenali.
- Gunakan dekorasi secara terbatas apabila tidak membantu membedakan informasi atau fungsi.

Isyarat visual harus bekerja sebagai sistem yang saling mendukung. Tidak ada satu teknik penekanan yang wajib digunakan pada semua produk atau komponen.

### 6.4 Menjaga Keseimbangan Kontras dan Penekanan

Kontras membantu membedakan elemen, tetapi penggunaan kontras yang berlebihan dapat mengurangi efektivitas hierarki.

- Berikan kontras yang cukup antara elemen yang perlu dibedakan berdasarkan peran atau prioritasnya.
- Gunakan penekanan kuat secara hemat agar tetap bermakna.
- Hindari menonjolkan terlalu banyak tombol, label, panel, atau pesan sekaligus.
- Pastikan elemen pendukung tetap dapat dibaca dan ditemukan meskipun tidak menjadi fokus utama.
- Jangan mengurangi kejelasan informasi penting hanya untuk menciptakan tampilan yang tampak minimal.
- Evaluasi kontras dalam konteks keseluruhan tampilan, bukan hanya pada satu elemen secara terpisah.

Kontras visual tidak sama dengan kontras warna saja. Perbedaan skala, bobot, bentuk, dan perlakuan visual lain dapat berkontribusi pada pembedaan.

### 6.5 Mengarahkan Pemindaian dan Alur Perhatian

Hierarki sebaiknya membantu pengguna memindai tampilan dan memahami urutan informasi tanpa memaksakan satu jalur perhatian yang tidak sesuai dengan tugas.

- Buat informasi penting mudah dikenali saat pengguna pertama kali melihat suatu tampilan.
- Susun penekanan agar mendukung urutan membaca atau urutan kerja yang masuk akal.
- Gunakan pola visual yang konsisten untuk informasi yang memiliki fungsi serupa.
- Pastikan pengguna dapat membedakan titik awal, informasi inti, dan detail pendukung.
- Hindari pola penekanan yang membuat pengguna terus berpindah perhatian tanpa memperoleh pemahaman yang lebih baik.
- Jangan mengasumsikan semua pengguna memindai halaman dengan pola atau arah pandang yang sama.

Urutan perhatian harus mengikuti struktur konten dan kebutuhan tugas. Visual hierarchy tidak menggantikan struktur informasi yang logis atau susunan halaman yang tepat.

### 6.6 Menegaskan Status dan Tindakan Kontekstual

Penekanan visual dapat membantu pengguna mengenali status, pilihan aktif, dan tindakan yang relevan pada suatu konteks.

- Bedakan tindakan utama dan tindakan sekunder berdasarkan konsekuensi serta frekuensi relevansinya dalam konteks tersebut.
- Tampilkan status penting dengan penanda yang jelas dan konsisten.
- Pastikan pilihan aktif, item terpilih, atau konteks saat ini dapat dikenali tanpa menimbulkan ambiguitas.
- Gunakan penekanan khusus untuk peringatan atau kondisi kritis secara proporsional terhadap tingkat urgensinya.
- Jangan membuat status biasa terlihat seperti kesalahan atau kondisi darurat.
- Hindari memberikan penekanan berlebihan pada tindakan destruktif atau tindakan yang jarang digunakan.

Penekanan harus menggambarkan makna sebenarnya. Warna atau gaya yang diasosiasikan dengan kondisi tertentu tidak boleh digunakan secara sembarangan sehingga mengubah interpretasi pengguna.

### 6.7 Menangani Informasi Kompleks dan Padat

Hierarki harus tetap dapat dipahami ketika tampilan memuat banyak informasi, data, atau kontrol.

- Identifikasi informasi yang perlu dilihat terlebih dahulu untuk memahami keseluruhan konteks.
- Bedakan ringkasan, nilai utama, rincian, dan metadata secara visual.
- Sediakan penekanan yang konsisten untuk label, nilai, status, dan informasi pembanding.
- Hindari membuat seluruh data memiliki bobot visual yang sama apabila kepentingannya berbeda.
- Jangan menyembunyikan informasi penting hanya demi mempertahankan tampilan yang sederhana.
- Gunakan pengelompokan dan struktur yang sesuai sebelum menambah variasi penekanan visual.

Untuk tabel, dashboard, atau visualisasi data, hierarki harus membantu pengguna mengenali konteks, pola, perbandingan, dan anomali tanpa mendistorsi makna data. Detail teknik visualisasi dapat ditetapkan dalam pedoman khusus apabila dibutuhkan.

### 6.8 Menjaga Hierarki pada Berbagai Kondisi

Penekanan visual harus tetap menyampaikan makna yang benar ketika konten dan keadaan antarmuka berubah.

- Periksa hierarki pada kondisi normal, kosong, memuat, berhasil, gagal, dan kondisi lain yang relevan.
- Pastikan pesan atau status yang menjadi penting dalam suatu kondisi memperoleh penekanan yang sesuai.
- Pertahankan perbedaan prioritas ketika jumlah konten bertambah atau berkurang.
- Pastikan konten dinamis tidak membuat elemen penting kehilangan konteks atau sulit dikenali.
- Tinjau kembali hierarki ketika fitur, alur, atau tujuan tampilan berubah.
- Jangan menganggap hierarki pada satu contoh data sudah mewakili seluruh variasi penggunaan.

Perubahan keadaan dapat mengubah prioritas informasi. Hierarki perlu mencerminkan keadaan aktual tanpa membuat pola visual produk menjadi tidak konsisten.

### 6.9 Memastikan Hierarki Tidak Bergantung pada Satu Isyarat

Informasi penting harus tetap dapat dipahami oleh pengguna dengan kebutuhan persepsi dan kondisi penggunaan yang beragam.

- Jangan menyampaikan tingkat kepentingan hanya melalui warna, ukuran, atau posisi.
- Sertakan label, ikon yang bermakna, teks status, atau petunjuk lain apabila diperlukan untuk memperjelas perbedaan.
- Pastikan penekanan tidak mengorbankan keterbacaan teks maupun identifikasi kontrol.
- Periksa apakah makna tetap dapat dikenali dalam kondisi tampilan yang berbeda, termasuk ketika warna sulit dibedakan.
- Hindari efek visual yang berkedip, bergerak, atau terlalu mencolok sebagai satu-satunya cara menarik perhatian.
- Selaraskan keputusan hierarki dengan persyaratan aksesibilitas pada bagian Accessibility & Inclusivity.

Penerapan aksesibilitas yang lebih terperinci tetap mengikuti bagian khususnya. Bagian ini menetapkan bahwa hierarki harus menyampaikan makna secara jelas, bukan hanya mengandalkan persepsi visual tertentu.

### 6.10 Mengevaluasi Visual Hierarchy

Hierarki visual harus dievaluasi berdasarkan apakah pengguna dapat mengenali prioritas dan memahami informasi yang disajikan.

Evaluasi dapat mempertimbangkan pertanyaan berikut:

1. Apakah elemen yang paling penting mudah dikenali dalam konteks tugas?
2. Apakah perbedaan informasi utama, pendukung, dan tersier terlihat jelas?
3. Apakah penekanan digunakan secara selektif dan konsisten?
4. Apakah alur perhatian mendukung pemindaian dan pemahaman?
5. Apakah status dan tindakan kontekstual dapat dibedakan dengan tepat?
6. Apakah hierarki tetap berfungsi pada tampilan padat dan berbagai kondisi antarmuka?
7. Apakah makna tetap dapat dikenali tanpa bergantung pada satu isyarat visual?

Evaluasi dapat dilakukan melalui inspeksi desain, walkthrough tugas, prototipe, dan pengujian dengan pengguna. Jika pengguna berulang kali salah mengenali prioritas atau melewatkan informasi penting, hierarki perlu ditinjau kembali.

## 7. Typography

Typography mengatur pemilihan dan penggunaan huruf untuk menyampaikan informasi secara terbaca, terstruktur, dan sesuai karakter produk. Sistem tipografi yang baik membantu pengguna membaca konten, membedakan jenis informasi, serta memahami hubungan antara judul, isi, label, dan elemen teks lainnya.

Bagian ini menetapkan prinsip pengelolaan tipografi sebagai sistem. Peran tipografi dalam membentuk penekanan dan prioritas visual dibahas pada Visual Hierarchy; warna serta jarak dan ukuran antarelemen dibahas pada bagian masing-masing. Ketentuan teknis yang bergantung pada platform dapat dijelaskan dalam panduan implementasi.

### 7.1 Memilih Typeface dan Font Family

Typeface harus dipilih berdasarkan kebutuhan komunikasi, keterbacaan, cakupan karakter, dan karakter produk.

- Pilih typeface yang sesuai dengan konteks, audiens, bahasa, dan jenis konten produk.
- Pastikan font memiliki karakter yang jelas dan dapat dibaca pada ukuran penggunaan yang direncanakan.
- Periksa ketersediaan glyph untuk seluruh bahasa, simbol, angka, dan karakter khusus yang dibutuhkan.
- Pertimbangkan konsistensi bentuk huruf, angka, tanda baca, dan karakter khusus dalam satu sistem.
- Batasi jumlah font family agar sistem tetap terkelola, kecuali ada kebutuhan komunikasi yang dapat dijelaskan.
- Gunakan font alternatif atau fallback yang sesuai apabila font utama tidak tersedia.
- Pastikan lisensi dan ketentuan distribusi font mengizinkan penggunaan pada produk yang dikembangkan.

Tidak ada typeface atau font family yang diwajibkan untuk seluruh produk. Pemilihan harus mempertimbangkan kualitas penggunaan, bukan hanya popularitas atau tren visual.

### 7.2 Menetapkan Peran Tipografi

Setiap gaya teks yang digunakan secara berulang harus memiliki peran yang jelas dalam sistem desain.

- Tetapkan peran untuk elemen seperti display text, heading, body text, label, caption, metadata, dan teks kontrol apabila diperlukan.
- Gunakan peran yang konsisten untuk konten dengan fungsi sebanding.
- Pastikan nama atau definisi peran menjelaskan tujuan penggunaannya, bukan hanya nilai ukuran atau bobot font.
- Hindari membuat variasi gaya baru untuk setiap elemen apabila peran yang sudah ada masih memadai.
- Bedakan teks informatif, instruksional, dekoratif, dan interaktif berdasarkan konteksnya.
- Dokumentasikan pengecualian apabila suatu produk membutuhkan peran tipografi khusus.

Peran tipografi sebaiknya membentuk sistem yang dapat digunakan kembali dan dipelihara. Sistem tersebut tidak harus memiliki jumlah tingkat atau nama peran yang sama pada semua produk.

### 7.3 Menyusun Skala Tipografi

Skala tipografi membantu menjaga hubungan ukuran teks dan konsistensi antarbagian produk.

- Tetapkan rentang ukuran yang mencakup kebutuhan konten utama dan pendukung.
- Gunakan hubungan ukuran yang dapat dikenali antara heading, body text, label, dan teks tambahan.
- Hindari variasi ukuran yang terlalu banyak tanpa kebutuhan yang jelas.
- Pastikan ukuran yang berdekatan tetap memiliki perbedaan fungsi atau konteks yang dapat dijelaskan.
- Pilih skala berdasarkan jenis konten, kepadatan informasi, dan kondisi penggunaan produk.
- Tinjau skala pada konten nyata, bukan hanya contoh teks pendek.

Skala tipografi dapat menggunakan rasio atau langkah ukuran tertentu, tetapi tidak ada formula numerik yang wajib berlaku untuk semua produk.

### 7.4 Mengatur Ukuran, Bobot, dan Gaya Huruf

Ukuran, bobot, dan gaya huruf harus dipilih agar teks dapat dibedakan dan dibaca dengan nyaman.

- Gunakan ukuran yang memadai untuk fungsi dan konteks teks.
- Pilih font weight yang mempertahankan bentuk huruf serta keterbacaan pada ukuran terkait.
- Gunakan italic, underline, uppercase, atau gaya khusus hanya apabila memiliki fungsi komunikasi yang jelas.
- Hindari penggunaan terlalu banyak variasi bobot dan gaya dalam satu konteks.
- Jangan mengandalkan perbedaan bobot yang terlalu tipis apabila hasilnya sulit dikenali pada perangkat atau kualitas tampilan yang berbeda.
- Periksa apakah font yang dipilih menyediakan bobot dan gaya yang benar-benar digunakan, termasuk fallback-nya.

Perbedaan ukuran dan bobot dapat berkontribusi pada hierarki visual, tetapi penerapannya harus mengikuti peran teks dan sistem penekanan yang ditetapkan.

### 7.5 Menjaga Keterbacaan Teks

Teks harus dapat dibaca dengan nyaman dalam konteks penggunaan sebenarnya.

- Pilih ukuran, bentuk huruf, dan kepadatan teks yang sesuai dengan jenis konten.
- Pastikan bentuk karakter yang mudah tertukar tetap dapat dibedakan, terutama pada angka, kode, identifier, dan informasi teknis.
- Hindari penggunaan font dekoratif untuk paragraf panjang atau informasi yang harus dibaca secara akurat.
- Jangan menggunakan teks yang terlalu tipis, terlalu rapat, atau terlalu kecil sehingga menyulitkan pembacaan.
- Pertimbangkan perbedaan karakteristik layar dan kualitas rendering saat menentukan gaya tipografi.
- Uji keterbacaan pada konten nyata dengan panjang dan kompleksitas yang bervariasi.

Keterbacaan tidak hanya ditentukan oleh jenis font atau ukuran. Kontras, jarak, panjang baris, dan kondisi tampilan juga berpengaruh dan dibahas pada bagian terkait.

### 7.6 Mengatur Panjang Baris, Line Height, dan Alignment

Pengaturan blok teks harus mendukung alur membaca dan pemahaman konten.

- Atur panjang baris agar pengguna tidak kesulitan mengikuti teks dari awal hingga akhir baris.
- Gunakan line height yang memadai untuk membedakan baris tanpa membuat hubungan antarbaris terputus.
- Pilih alignment berdasarkan jenis konten dan bahasa yang digunakan.
- Gunakan perataan kiri untuk teks panjang dalam bahasa yang lazim dibaca dari kiri ke kanan, kecuali terdapat alasan kontekstual untuk pilihan lain.
- Hindari justified alignment apabila jarak antarkata yang dihasilkan mengganggu alur baca.
- Gunakan alignment tengah atau kanan secara selektif untuk konten yang memang sesuai, seperti judul singkat, nilai, atau data numerik.
- Pertahankan konsistensi alignment pada kelompok teks dengan fungsi yang sebanding.

Tidak ada satu ukuran panjang baris atau nilai line height yang berlaku untuk seluruh font, bahasa, dan perangkat. Nilainya harus diuji berdasarkan hasil baca yang sebenarnya.

### 7.7 Menggunakan Huruf Kapital, Singkatan, dan Tanda Baca

Penulisan teks harus mengikuti aturan bahasa dan pola yang konsisten agar makna tidak berubah-ubah.

- Gunakan kapitalisasi sesuai kaidah bahasa dan konvensi produk.
- Hindari penggunaan seluruh huruf kapital untuk teks panjang.
- Gunakan singkatan hanya apabila maknanya dikenal oleh sasaran pengguna atau telah dijelaskan.
- Pertahankan penulisan istilah, nama fitur, satuan, dan singkatan teknis secara konsisten.
- Gunakan tanda baca untuk memperjelas struktur dan makna, bukan sebagai dekorasi berlebihan.
- Hindari pemendekan label yang menghilangkan informasi penting.

Untuk produk multibahasa, aturan kapitalisasi dan tanda baca harus mempertimbangkan karakteristik setiap bahasa, bukan memaksakan satu konvensi untuk semua locale.

### 7.8 Mendukung Bahasa, Angka, dan Konten Khusus

Sistem tipografi harus mendukung variasi konten yang benar-benar digunakan oleh produk.

- Pastikan font mencakup karakter dan glyph yang dibutuhkan oleh bahasa yang didukung.
- Periksa tampilan diakritik, tanda baca, simbol mata uang, karakter non-Latin, dan kombinasi karakter.
- Gunakan format angka, tanggal, waktu, dan satuan yang sesuai dengan locale serta konteks produk.
- Pilih font monospace untuk kode atau konten yang membutuhkan alignment karakter apabila hal tersebut membantu pembacaan.
- Pastikan angka yang memiliki fungsi penting, seperti nilai, nomor referensi, dan kode, mudah dibedakan.
- Uji fallback font agar pergantian font tidak menghasilkan perubahan ukuran atau bentuk yang merusak susunan konten.
- Hindari menganggap bahwa dukungan karakter pada satu font otomatis menjamin kualitas rendering untuk semua bahasa.

Konten multibahasa dapat memiliki panjang kata, tinggi karakter, dan kebutuhan pemenggalan yang berbeda. Sistem tipografi harus mengakomodasi variasi tersebut tanpa mengubah makna konten.

### 7.9 Menangani Teks Panjang dan Konten Dinamis

Tipografi harus tetap berfungsi ketika panjang teks berbeda dari contoh desain awal.

- Pastikan judul, label, dan paragraf dapat menampung variasi panjang konten yang wajar.
- Hindari pemotongan teks yang menghilangkan informasi penting atau mengubah maknanya.
- Gunakan wrapping, truncation, atau penyajian lanjutan hanya sesuai kebutuhan dan berikan cara untuk mengakses informasi lengkap apabila diperlukan.
- Pastikan label kontrol tetap dapat dikenali ketika teks menjadi lebih panjang.
- Periksa tampilan untuk nama, alamat, identifier, dan istilah yang tidak memiliki titik pemenggalan alami.
- Jangan mengandalkan teks contoh yang pendek untuk menyimpulkan bahwa sistem tipografi sudah memadai.
- Uji konten dengan variasi bahasa, data, dan panjang yang realistis.

Jika teks dibatasi karena kebutuhan ruang atau konteks, pembatasan tersebut tidak boleh menghilangkan informasi yang dibutuhkan pengguna untuk mengambil keputusan atau menyelesaikan tugas.

### 7.10 Mengevaluasi Sistem Tipografi

Sistem tipografi harus dievaluasi sebagai satu kesatuan, bukan hanya berdasarkan tampilan satu komponen atau satu halaman.

Evaluasi dapat mempertimbangkan pertanyaan berikut:

1. Apakah setiap peran teks memiliki fungsi yang jelas dan digunakan secara konsisten?
2. Apakah pilihan font mendukung bahasa, karakter, dan kebutuhan konten produk?
3. Apakah skala dan variasi gaya cukup untuk membedakan jenis informasi tanpa menjadi berlebihan?
4. Apakah teks dapat dibaca dengan nyaman pada konteks penggunaan yang relevan?
5. Apakah panjang baris, line height, dan alignment mendukung alur membaca?
6. Apakah angka, simbol, kode, serta konten multibahasa ditampilkan dengan benar?
7. Apakah teks panjang dan dinamis tetap dapat ditampilkan tanpa kehilangan informasi penting?
8. Apakah font fallback dan lisensi penggunaan telah dipertimbangkan?

Evaluasi dapat dilakukan melalui inspeksi desain dan implementasi, pengujian konten nyata, serta pemeriksaan pada bahasa dan kondisi tampilan yang didukung. Temuan harus digunakan untuk memperbaiki sistem tipografi secara konsisten.

## 8. Color System

Color system mengatur pemilihan, pengelompokan, dan penerapan warna agar setiap warna memiliki peran yang dapat dipahami serta digunakan secara konsisten. Sistem warna harus mendukung identitas produk, membantu membedakan fungsi dan status, serta menjaga kejelasan informasi pada berbagai konteks antarmuka.

Bagian ini berfokus pada peran dan pengelolaan warna sebagai sistem. Penggunaan warna untuk membentuk penekanan visual tetap berkaitan dengan Visual Hierarchy, sedangkan persyaratan aksesibilitas yang lebih terperinci dibahas pada Accessibility & Inclusivity. Tidak ada palet, nilai warna, atau gaya visual tertentu yang diwajibkan untuk seluruh produk.

### 8.1 Menentukan Peran Warna dalam Produk

Pemilihan warna harus berangkat dari tujuan komunikasi, karakter produk, dan konteks penggunaannya.

- Tentukan fungsi warna dalam membantu pengguna mengenali informasi, kontrol, status, dan hubungan antar elemen.
- Pertimbangkan identitas produk dan karakter merek tanpa mengorbankan kejelasan fungsi antarmuka.
- Sesuaikan pilihan warna dengan jenis produk, audiens, konteks penggunaan, dan lingkungan tampilannya.
- Bedakan kebutuhan warna untuk konten, struktur antarmuka, tindakan, status, dan dekorasi.
- Hindari memilih warna hanya berdasarkan tren atau preferensi estetika tanpa mempertimbangkan fungsi dan dampaknya.
- Jangan menganggap satu palet cocok untuk semua produk atau seluruh konteks penggunaan.

Warna harus memiliki tujuan yang dapat dijelaskan. Penggunaan dekoratif dapat diterapkan apabila tidak mengaburkan makna, mengurangi keterbacaan, atau mengganggu fungsi antarmuka.

### 8.2 Membangun Fondasi dan Semantic Color Tokens

Sistem warna sebaiknya dibangun dari fondasi warna yang dikelola melalui peran semantik, bukan melalui nilai warna yang tersebar tanpa aturan.

- Pisahkan warna dasar atau palette primitives dari semantic color tokens yang digunakan oleh komponen dan konten.
- Tetapkan token berdasarkan peran, misalnya surface, background, text, border, action, focus, status, dan overlay sesuai kebutuhan produk.
- Gunakan nama token yang menjelaskan fungsi atau konteks penggunaannya, bukan hanya nama warna atau nilai numeriknya.
- Pastikan token dengan peran serupa memiliki makna dan perilaku yang konsisten di seluruh produk.
- Hindari membuat token baru apabila peran yang dibutuhkan sudah dapat dipenuhi oleh token yang tersedia.
- Dokumentasikan hubungan antara token semantik dan fondasi warna agar perubahan dapat dikelola dengan aman.
- Izinkan variasi token apabila konteks komponen atau kebutuhan produk memang memerlukannya.

Jumlah dan struktur token harus proporsional terhadap kompleksitas produk. Sistem yang terlalu sederhana dapat membatasi kebutuhan antarmuka, sedangkan sistem yang terlalu rumit dapat menyulitkan pemeliharaan.

### 8.3 Menetapkan Makna dan Semantik Warna

Warna yang digunakan untuk menyampaikan makna tertentu harus memiliki interpretasi yang konsisten.

- Tetapkan makna warna untuk peran yang berulang, seperti tindakan utama, pilihan aktif, informasi, keberhasilan, peringatan, dan kesalahan.
- Gunakan warna dengan makna yang sama secara konsisten pada konteks yang sebanding.
- Pastikan warna tidak memberikan indikasi yang bertentangan dengan label, ikon, atau pesan yang menyertainya.
- Bedakan warna identitas merek dari warna yang memiliki makna fungsional atau status.
- Jangan menggunakan warna status untuk dekorasi apabila hal tersebut dapat mengubah interpretasi pengguna.
- Tinjau makna warna ketika produk digunakan pada domain atau konteks budaya yang berbeda.

Makna warna tidak selalu universal. Interpretasi harus mempertimbangkan konteks produk dan pemahaman sasaran pengguna, serta tidak boleh hanya mengandalkan asumsi bahwa suatu warna memiliki arti yang sama bagi semua orang.

### 8.4 Menjaga Kontras dan Keterbacaan

Kombinasi warna harus memungkinkan teks, ikon, kontrol, dan informasi penting dikenali dengan jelas.

- Periksa kontras antara teks dan latar belakang pada seluruh kombinasi yang benar-benar digunakan.
- Evaluasi kontras pada ukuran teks, bobot font, dan kondisi tampilan yang relevan.
- Pastikan batas, indikator, dan komponen antarmuka yang perlu dikenali memiliki perbedaan visual yang memadai dari area sekitarnya.
- Jangan menganggap warna yang tampak berbeda pada palet otomatis memiliki kontras yang cukup ketika diterapkan bersama.
- Hindari penggunaan warna yang terlalu dekat secara visual untuk membedakan informasi yang memiliki fungsi berbeda.
- Periksa kombinasi warna pada kondisi normal maupun variasi tema yang didukung.
- Gunakan kriteria dan metode pengukuran kontras yang sesuai dengan standar aksesibilitas yang ditetapkan pada bagian Accessibility & Inclusivity.

Pemeriksaan harus dilakukan pada pasangan warna aktual, bukan hanya dengan melihat setiap warna secara terpisah. Nilai dan kriteria teknis yang diwajibkan akan dirinci pada bagian aksesibilitas agar ketentuan tidak terduplikasi.

### 8.5 Menerapkan Warna pada Komponen dan Interaksi

Warna komponen harus mencerminkan peran dan keadaan komponen secara konsisten.

- Tetapkan penggunaan warna untuk keadaan yang relevan, seperti default, hover, focus, pressed, selected, disabled, dan loading.
- Pastikan perubahan warna memberikan petunjuk yang sesuai dengan perubahan keadaan atau kemampuan interaksi.
- Gunakan warna tindakan secara konsisten pada kontrol dengan fungsi sebanding.
- Bedakan komponen interaktif dari konten noninteraktif tanpa menciptakan indikasi interaksi yang keliru.
- Pastikan keadaan disabled tetap dapat dikenali tanpa membuat informasi atau kontrol yang diperlukan menjadi tidak terbaca.
- Hindari memberikan warna yang sama kepada dua fungsi berbeda apabila dapat menyebabkan kebingungan.
- Pertimbangkan komponen pihak ketiga dan sistem platform agar penerapan warnanya tetap selaras dengan token produk.

Warna tidak boleh menjadi satu-satunya cara untuk menunjukkan bahwa suatu elemen dapat digunakan atau sedang berada dalam keadaan tertentu. Petunjuk tambahan harus disediakan apabila diperlukan untuk memperjelas perilaku.

### 8.6 Menangani Status, Feedback, dan Peringatan

Warna status harus membantu pengguna memahami kondisi sistem dan konsekuensi yang relevan.

- Tetapkan penggunaan warna yang konsisten untuk status informatif, keberhasilan, peringatan, kesalahan, dan kondisi kritis apabila kategori tersebut dibutuhkan.
- Sesuaikan intensitas dan cakupan penggunaan warna dengan tingkat kepentingan pesan.
- Pastikan warna status diterapkan bersama teks, ikon, atau penanda lain yang menjelaskan maknanya.
- Bedakan pesan yang membutuhkan tindakan pengguna dari informasi yang hanya bersifat kontekstual.
- Jangan menggunakan warna keberhasilan untuk kondisi yang belum benar-benar berhasil atau warna kesalahan untuk kondisi normal.
- Pastikan pesan status tetap dapat dikenali ketika ditampilkan di luar konteks komponen asalnya, misalnya pada notifikasi atau ringkasan.
- Hindari penggunaan warna peringatan secara berlebihan sehingga urgensi pesan penting menjadi berkurang.

Warna status harus menggambarkan kondisi aktual. Ketentuan tentang isi pesan, waktu penyampaian, dan perilaku feedback dibahas lebih lanjut pada Interaction Design.

### 8.7 Mendukung Tema dan Variasi Tampilan

Sistem warna harus dapat mendukung tema atau variasi tampilan yang memang menjadi kebutuhan produk.

- Jika produk menyediakan tema terang dan gelap, tetapkan pasangan token semantik yang mempertahankan peran serta maknanya pada setiap tema.
- Jangan sekadar membalik atau menggelapkan seluruh nilai warna tanpa mengevaluasi hasil penerapannya.
- Pastikan warna teks, permukaan, batas, tindakan, status, dan fokus tetap dapat dibedakan pada setiap tema.
- Pertahankan makna token meskipun nilai warna aktualnya berbeda antar tema.
- Pertimbangkan variasi kontras atau preferensi tampilan apabila relevan dengan kebutuhan pengguna dan kemampuan platform.
- Pastikan perubahan tema tidak menyebabkan status atau fungsi tertentu kehilangan kejelasan.
- Dokumentasikan tema yang didukung dan batasan penerapannya.

Tidak semua produk harus menyediakan banyak tema. Variasi tampilan hanya perlu diterapkan apabila memberikan manfaat yang nyata dan dapat dipelihara secara konsisten. Detail adaptasi terhadap perangkat dan preferensi sistem dibahas pada Responsive & Adaptive Design serta panduan implementasi platform.

### 8.8 Menggunakan Warna pada Data dan Visualisasi

Warna dalam tabel, grafik, peta, dan visualisasi data harus membantu pembacaan tanpa mengubah interpretasi data.

- Tetapkan pemetaan warna yang konsisten untuk kategori atau seri data yang memiliki makna tetap.
- Pilih kombinasi warna yang dapat dibedakan pada konteks visualisasi yang digunakan.
- Jangan menggunakan warna semata-mata untuk memperindah grafik apabila dapat mengaburkan perbandingan atau pola data.
- Pastikan nilai penting tetap dapat dibedakan melalui label, pola, bentuk, posisi, atau penanda lain.
- Hindari penggunaan kombinasi warna yang sulit dibedakan untuk kategori yang harus dibandingkan secara langsung.
- Gunakan skala warna yang sesuai dengan sifat data, misalnya kategori, urutan, atau rentang nilai.
- Pastikan legenda dan penjelasan pemetaan warna mudah ditemukan serta sesuai dengan data yang ditampilkan.

Pemilihan skema warna visualisasi harus mengikuti karakteristik data dan tugas pengguna. Warna tidak boleh membuat perbedaan yang tidak ada pada data atau menyembunyikan perbedaan yang penting.

### 8.9 Menjaga Konsistensi dan Mengelola Perubahan

Sistem warna harus dapat dipelihara ketika produk, komponen, dan identitas visual berkembang.

- Kelola penggunaan warna melalui token atau mekanisme terpusat yang sesuai dengan teknologi produk.
- Hindari menyebarkan nilai warna arbitrer secara langsung pada banyak komponen tanpa alasan yang terdokumentasi.
- Dokumentasikan token, peran, tema, dan pengecualian yang digunakan.
- Tinjau dampak perubahan token terhadap seluruh komponen dan konteks sebelum menerapkannya.
- Hapus atau gabungkan token yang tidak lagi digunakan apabila aman dilakukan.
- Pastikan perubahan warna tidak mengubah makna status, tindakan, atau informasi secara tidak sengaja.
- Sinkronkan sistem warna antara desain, dokumentasi, dan implementasi.

Pengecualian dapat digunakan apabila kebutuhan khusus tidak dapat diwakili oleh token yang ada. Pengecualian tersebut harus memiliki alasan dan ruang lingkup yang jelas agar tidak berkembang menjadi pola penggunaan warna yang tidak terkendali.

### 8.10 Mengevaluasi Sistem Warna

Sistem warna harus dievaluasi berdasarkan kejelasan makna, keterbacaan, konsistensi, dan kesesuaiannya dengan konteks produk.

Evaluasi dapat mempertimbangkan pertanyaan berikut:

1. Apakah setiap warna memiliki peran atau alasan penggunaan yang jelas?
2. Apakah fondasi warna dan semantic tokens tersusun serta terdokumentasi dengan baik?
3. Apakah warna dengan makna fungsional yang sama digunakan secara konsisten?
4. Apakah teks, ikon, batas, dan kontrol memiliki kontras yang memadai?
5. Apakah keadaan komponen dan status sistem dapat dikenali dengan tepat?
6. Apakah tema atau variasi tampilan mempertahankan makna dan keterbacaan?
7. Apakah visualisasi data menggunakan warna sesuai karakteristik data?
8. Apakah penggunaan warna tetap dapat dipahami tanpa mengandalkan persepsi warna saja?
9. Apakah perubahan sistem warna dapat dikelola tanpa menimbulkan inkonsistensi?

Evaluasi dapat dilakukan melalui inspeksi desain dan implementasi, pemeriksaan kontras, pengujian pada tema yang didukung, serta peninjauan visualisasi dan status dalam konteks penggunaan nyata. Temuan evaluasi harus digunakan untuk memperbaiki sistem warna secara terstruktur.

## 9. Spacing & Sizing

Spacing & sizing mengatur jarak, dimensi, dan proporsi elemen antarmuka agar konten serta kontrol dapat ditampilkan dengan teratur dan digunakan secara efektif. Sistem yang terencana membantu menjaga konsistensi, mengelola kepadatan informasi, dan memastikan elemen memiliki ruang yang memadai sesuai fungsi serta konteksnya.

Bagian ini berfokus pada sistem pengukuran dan penerapan jarak serta dimensi. Keputusan mengenai susunan wilayah dan komposisi halaman dibahas pada Layout & Composition, sedangkan penyesuaian terhadap ukuran layar dan karakteristik perangkat dibahas pada Responsive & Adaptive Design. Ketentuan tipografi, termasuk ukuran huruf dan line height, tetap mengikuti Typography.

### 9.1 Menetapkan Prinsip Spacing dan Sizing

Jarak dan dimensi harus ditentukan berdasarkan fungsi elemen, hubungan antarkonten, serta kebutuhan penggunaan.

- Tentukan jarak dan ukuran berdasarkan peran, konteks, dan kebutuhan interaksi elemen.
- Gunakan ukuran yang mendukung keterbacaan, pemahaman, dan penggunaan kontrol.
- Bedakan jarak yang menunjukkan hubungan antar elemen dari jarak yang memisahkan kelompok informasi.
- Pertimbangkan kepadatan konten dan frekuensi penggunaan ketika menentukan ukuran serta ruang.
- Hindari menetapkan jarak atau dimensi hanya berdasarkan preferensi visual tanpa alasan fungsional.
- Jangan menganggap satu nilai jarak atau ukuran cocok untuk seluruh komponen dan konteks.

Spacing dan sizing harus membantu membentuk hubungan yang dapat dipahami, bukan sekadar mengisi ruang kosong atau membuat tampilan terlihat seragam.

### 9.2 Membangun Spacing Scale

Sistem spacing sebaiknya menggunakan skala yang terencana agar jarak dapat diterapkan dan dipelihara secara konsisten.

- Tetapkan skala jarak yang mencakup kebutuhan umum, dari jarak rapat hingga pemisahan kelompok yang lebih besar.
- Pilih langkah skala yang mudah diterapkan dan cukup fleksibel untuk kebutuhan produk.
- Gunakan nilai dalam skala yang telah ditetapkan sebagai pilihan utama.
- Hindari membuat nilai jarak baru untuk setiap elemen apabila nilai yang tersedia sudah memadai.
- Dokumentasikan peran atau contoh penggunaan nilai spacing apabila diperlukan untuk mencegah interpretasi yang berbeda.
- Izinkan nilai khusus apabila terdapat kebutuhan yang tidak dapat dipenuhi secara wajar oleh skala utama.
- Tinjau skala berdasarkan variasi komponen dan konten nyata, bukan hanya contoh sederhana.

Skala dapat menggunakan pendekatan numerik atau unit dasar tertentu, tetapi tidak ada rasio, unit, maupun jumlah langkah yang diwajibkan untuk semua produk.

### 9.3 Mengatur Dimensi dan Ukuran Elemen

Ukuran elemen harus sesuai dengan fungsi, jenis konten, dan kebutuhan penggunaannya.

- Tentukan lebar dan tinggi berdasarkan konten, fungsi, serta batasan komponen.
- Hindari ukuran tetap apabila konten atau konteks penggunaan membutuhkan fleksibilitas.
- Gunakan batas minimum dan maksimum apabila diperlukan untuk menjaga dimensi tetap terkendali.
- Pastikan elemen tidak menjadi terlalu kecil sehingga sulit dikenali, dibaca, atau dioperasikan.
- Pertimbangkan ukuran konten aktual, termasuk label panjang, nilai dinamis, dan variasi bahasa.
- Gunakan ukuran intrinsik atau berbasis konten apabila lebih sesuai daripada memaksakan dimensi tetap.
- Pastikan elemen yang memiliki fungsi sebanding menggunakan pendekatan sizing yang konsisten.

Ukuran harus mencerminkan kebutuhan sebenarnya. Keseragaman dimensi tidak boleh dipaksakan apabila perbedaan fungsi atau konten memerlukan ukuran yang berbeda.

### 9.4 Menjaga Hubungan Jarak dan Pengelompokan

Jarak harus membantu pengguna memahami elemen mana yang saling berkaitan dan mana yang merupakan bagian berbeda.

- Gunakan jarak yang lebih dekat untuk elemen yang memiliki hubungan langsung apabila sesuai dengan konteks.
- Berikan pemisahan yang cukup antara kelompok konten atau fungsi yang berbeda.
- Terapkan pola jarak yang konsisten pada struktur komponen yang sebanding.
- Jangan menggunakan jarak sebagai satu-satunya penanda hubungan apabila struktur atau label tambahan diperlukan.
- Pastikan jarak tidak membuat hubungan antara label, nilai, kontrol, dan pesan pendukung menjadi ambigu.
- Hindari pemisahan yang terlalu besar sehingga elemen yang berkaitan tampak tidak berhubungan.
- Evaluasi jarak pada keseluruhan kelompok, bukan hanya antar elemen secara terpisah.

Penerapan jarak harus memperkuat struktur konten yang telah dirancang. Jarak tidak dapat menggantikan pengelompokan informasi atau struktur navigasi yang tepat.

### 9.5 Mengatur Padding, Margin, dan Internal Spacing

Ruang di dalam dan di luar komponen harus dikelola berdasarkan kebutuhan masing-masing.

- Gunakan padding untuk menyediakan ruang antara batas komponen dan konten di dalamnya.
- Gunakan margin atau mekanisme spacing antar elemen untuk mengatur pemisahan di luar komponen sesuai sistem yang digunakan.
- Pertahankan ruang internal yang memadai agar konten dan kontrol tidak terasa sesak.
- Pastikan jarak internal tidak mengurangi area penggunaan kontrol atau membuat konten sulit dipahami.
- Gunakan pola internal spacing yang konsisten pada komponen dengan struktur dan fungsi sebanding.
- Hindari menumpuk beberapa mekanisme jarak yang menghasilkan ruang berlebihan atau sulit diprediksi.
- Pertimbangkan bagaimana padding dan margin berinteraksi ketika komponen digunakan di dalam komponen atau container lain.

Implementasi dapat menggunakan mekanisme teknis yang berbeda pada setiap platform. Prinsip yang harus dipertahankan adalah hubungan jarak yang jelas dan hasil akhir yang konsisten.

### 9.6 Menentukan Ukuran dan Area Interaksi

Dimensi kontrol harus mempertimbangkan kemudahan pengenalan, ketepatan input, dan kemampuan pengguna untuk mengoperasikannya.

- Sediakan area interaksi yang memadai untuk tombol, field, pilihan, dan kontrol lainnya.
- Bedakan ukuran visual suatu ikon atau elemen dari ukuran area interaksi yang dapat digunakan.
- Pastikan kontrol yang berdekatan memiliki jarak atau batas interaksi yang cukup agar tidak mudah salah dipilih.
- Pertimbangkan metode input yang didukung, termasuk sentuhan, mouse, keyboard, stylus, dan teknologi bantu.
- Jangan mengurangi area interaksi hanya untuk mencapai tampilan yang lebih ringkas.
- Pastikan ukuran kontrol tetap sesuai ketika label atau konten berubah.
- Terapkan ukuran yang sebanding untuk kontrol dengan tingkat kepentingan dan pola penggunaan yang sama.

Nilai minimum area target dan ketentuan khusus platform harus mengikuti standar aksesibilitas serta panduan implementasi yang relevan. Bagian ini menetapkan prinsip sizing tanpa menduplikasi angka teknis yang akan dibahas pada bagian terkait.

### 9.7 Mengelola Kepadatan dan Ruang Kosong

Kepadatan antarmuka harus disesuaikan dengan kompleksitas informasi dan kebutuhan tugas pengguna.

- Gunakan ruang kosong untuk memperjelas pemisahan, hubungan, dan struktur konten.
- Sesuaikan kepadatan dengan jenis produk, volume informasi, dan frekuensi tugas.
- Hindari tampilan yang terlalu padat hingga kontrol dan informasi sulit dibedakan.
- Hindari ruang kosong berlebihan yang membuat alur kerja terputus atau informasi penting sulit dikaitkan.
- Pertimbangkan kebutuhan pengguna yang memerlukan tampilan lebih rapat maupun lebih longgar apabila produk mendukung variasi kepadatan.
- Pastikan perubahan kepadatan tidak menghilangkan informasi, label, atau affordance penting.
- Evaluasi keseimbangan ruang pada konten nyata dengan variasi jumlah data.

Tidak ada tingkat kepadatan yang selalu benar untuk semua produk. Tampilan harus menyediakan ruang yang cukup tanpa memboroskan area yang diperlukan untuk menyelesaikan tugas.

### 9.8 Menangani Konten Dinamis dan Variasi Panjang

Sistem jarak dan ukuran harus tetap berfungsi ketika konten berubah atau memiliki panjang yang tidak dapat dipastikan sebelumnya.

- Uji komponen dengan konten pendek, panjang, kosong, dan jumlah data yang bervariasi.
- Hindari dimensi tetap yang menyebabkan teks terpotong atau elemen saling bertumpuk.
- Pastikan komponen dapat berkembang atau menyesuaikan ukuran ketika konten membutuhkan ruang tambahan.
- Gunakan batas ukuran dan mekanisme overflow hanya apabila perilakunya sesuai dengan kebutuhan pengguna.
- Pastikan perubahan jumlah item tidak menghasilkan jarak yang tidak konsisten atau celah yang membingungkan.
- Pertimbangkan label panjang, nama, identifier, angka, dan konten multibahasa.
- Jangan mengandalkan satu set data contoh untuk memvalidasi dimensi komponen.

Jika konten harus dibatasi, pengguna tetap harus memiliki cara yang sesuai untuk memahami atau mengakses informasi lengkap. Perilaku teks dan pemenggalan konten mengikuti ketentuan Typography.

### 9.9 Menjaga Konsistensi dan Mengelola Variasi

Sistem spacing dan sizing harus dapat digunakan kembali tanpa menghilangkan kebutuhan variasi yang sah.

- Kelola nilai jarak dan ukuran melalui token, variabel, atau mekanisme terpusat yang sesuai dengan teknologi produk.
- Gunakan nama yang menjelaskan peran atau skala agar nilai dapat dipahami dan dipelihara.
- Hindari nilai arbitrer yang tersebar pada banyak komponen tanpa alasan yang terdokumentasi.
- Dokumentasikan variasi khusus yang digunakan secara berulang.
- Tinjau dampak perubahan skala terhadap komponen dan tampilan yang sudah ada.
- Hapus nilai atau token yang tidak lagi digunakan apabila aman dilakukan.
- Pastikan desain dan implementasi menggunakan definisi ukuran serta jarak yang selaras.

Pengecualian dapat diterapkan untuk kebutuhan khusus, seperti komponen kompleks atau konten dengan karakteristik tertentu. Pengecualian harus memiliki tujuan yang jelas dan tidak berkembang menjadi sistem paralel yang tidak terkendali.

### 9.10 Mengevaluasi Sistem Spacing dan Sizing

Sistem spacing dan sizing harus dievaluasi berdasarkan konsistensi, kejelasan hubungan, kenyamanan penggunaan, dan ketahanannya terhadap variasi konten.

Evaluasi dapat mempertimbangkan pertanyaan berikut:

1. Apakah skala spacing mencakup kebutuhan umum tanpa menghasilkan terlalu banyak nilai yang tidak perlu?
2. Apakah ukuran elemen sesuai dengan fungsi dan jenis kontennya?
3. Apakah jarak membantu membedakan kelompok dan hubungan antar elemen?
4. Apakah padding, margin, dan internal spacing diterapkan secara konsisten?
5. Apakah kontrol memiliki dimensi dan area interaksi yang memadai?
6. Apakah kepadatan dan ruang kosong sesuai dengan kebutuhan tugas?
7. Apakah komponen tetap berfungsi ketika konten berubah atau bertambah panjang?
8. Apakah nilai spacing dan sizing dapat dikelola serta digunakan kembali?
9. Apakah pengecualian memiliki alasan dan ruang lingkup yang jelas?

Evaluasi dapat dilakukan melalui inspeksi desain dan implementasi, pengujian komponen dengan konten nyata, serta pemeriksaan pada berbagai keadaan dan kepadatan tampilan. Temuan harus digunakan untuk memperbaiki sistem secara terstruktur.

## 10. Components & Patterns

Components & Patterns mengatur cara elemen antarmuka dan pola penggunaan yang berulang dirancang, disusun, serta digunakan kembali. Tujuannya adalah membangun pengalaman yang konsisten dan dapat dipelihara tanpa memaksakan bentuk atau komposisi yang sama pada kebutuhan yang berbeda.

Komponen merupakan unit antarmuka yang memiliki tanggung jawab dan perilaku tertentu, sedangkan pattern merupakan susunan komponen dan aturan penggunaan yang menyelesaikan kebutuhan atau tugas yang lebih luas. Bagian ini membahas prinsip perancangan dan penggunaan keduanya; perilaku interaksi secara lebih mendalam dibahas pada Interaction Design, sementara persyaratan aksesibilitas berlaku pada seluruh komponen dan pola.

### 10.1 Menentukan Kebutuhan Komponen dan Pattern

Komponen dan pattern harus dibuat berdasarkan kebutuhan produk serta masalah penggunaan yang nyata.

- Identifikasi elemen dan alur yang berulang sebelum memutuskan untuk membentuk komponen atau pattern bersama.
- Tentukan tanggung jawab, tujuan, dan konteks penggunaan setiap komponen.
- Bedakan kebutuhan yang benar-benar berulang dari kemiripan visual yang tidak memiliki fungsi sama.
- Pertimbangkan apakah kebutuhan lebih tepat diselesaikan melalui komponen tunggal, komposisi beberapa komponen, atau pattern yang lebih luas.
- Hindari membuat abstraksi terlalu dini sebelum variasi dan kebutuhan pengguna cukup dipahami.
- Hindari menggandakan komponen yang memiliki tanggung jawab dan perilaku sama tanpa alasan yang jelas.
- Pastikan setiap komponen atau pattern memberikan manfaat terhadap konsistensi, penggunaan, atau pemeliharaan produk.

Tidak semua elemen harus menjadi komponen reusable. Tingkat penggunaan ulang harus sebanding dengan kebutuhan dan kompleksitas yang ditimbulkannya.

### 10.2 Menetapkan Tanggung Jawab dan Batas Komponen

Setiap komponen harus memiliki tanggung jawab yang jelas dan batas yang dapat dipahami.

- Tetapkan tujuan utama komponen dan jenis masalah yang diselesaikannya.
- Pisahkan tanggung jawab yang tidak berkaitan apabila satu komponen mulai mengelola terlalu banyak fungsi.
- Hindari komponen yang hanya menjadi pembungkus abstrak tanpa memberikan nilai yang jelas.
- Pastikan hubungan antara komponen induk, bagian internal, dan konten yang disediakan dapat dipahami.
- Tentukan bagian yang dapat dikonfigurasi dan bagian yang harus tetap konsisten.
- Hindari ketergantungan tersembunyi pada konteks tertentu yang membuat komponen sulit digunakan kembali.
- Pertimbangkan batas tanggung jawab ketika komponen digunakan dalam beberapa fitur atau alur produk.

Komponen yang memiliki batas jelas lebih mudah diuji, dikembangkan, dan disesuaikan. Namun, pemecahan menjadi unit terlalu kecil juga dapat menambah kompleksitas tanpa manfaat yang sepadan.

### 10.3 Menetapkan Variasi dan Konfigurasi

Variasi komponen harus mewakili kebutuhan penggunaan yang berbeda, bukan sekadar menyediakan banyak pilihan visual.

- Definisikan variasi berdasarkan peran, tingkat kepentingan, konteks, atau kebutuhan penggunaan yang dapat dijelaskan.
- Gunakan nama variasi yang menggambarkan fungsi dan mudah dipahami oleh tim.
- Batasi pilihan konfigurasi pada opsi yang benar-benar diperlukan.
- Pastikan perubahan variasi tidak mengubah makna dasar komponen secara tidak terduga.
- Bedakan variasi yang mengubah tampilan dari konfigurasi yang mengubah konten atau perilaku.
- Hindari kombinasi properti yang menghasilkan keadaan tidak valid atau saling bertentangan.
- Dokumentasikan batasan dan hubungan antarvariasi apabila kombinasi yang tersedia cukup kompleks.

Variasi harus membantu penggunaan komponen secara tepat. Banyaknya opsi tidak otomatis menunjukkan fleksibilitas yang baik apabila penggunaannya sulit diprediksi.

### 10.4 Menjaga Konsistensi tanpa Menghilangkan Konteks

Komponen yang memiliki fungsi sebanding harus memberikan pengalaman yang selaras, tetapi tidak harus selalu memiliki bentuk identik.

- Gunakan komponen bersama untuk fungsi yang sama atau benar-benar sebanding.
- Pertahankan istilah, struktur, dan perilaku yang konsisten pada konteks yang setara.
- Izinkan perbedaan apabila kebutuhan konten, tugas, atau konteks penggunaan memang berbeda.
- Hindari menyamakan komponen hanya karena tampilannya serupa apabila tanggung jawab atau konsekuensinya berbeda.
- Hindari membuat variasi khusus yang tidak diperlukan hanya untuk mengakomodasi preferensi sesaat.
- Pastikan perubahan pada komponen bersama dievaluasi terhadap seluruh konteks penggunaannya.
- Jaga agar konsistensi tidak menghambat kebutuhan produk yang sah dan dapat dijelaskan.

Penggunaan ulang harus menghasilkan pengalaman yang koheren, bukan penyeragaman yang mengabaikan konteks.

### 10.5 Menyusun Pattern untuk Kebutuhan Berulang

Pattern harus mendeskripsikan cara beberapa komponen bekerja bersama untuk menyelesaikan kebutuhan yang berulang.

- Identifikasi tugas atau situasi yang membutuhkan susunan komponen secara berulang.
- Jelaskan tujuan pattern, komponen yang terlibat, dan hubungan antar bagiannya.
- Dokumentasikan urutan atau struktur yang penting untuk keberhasilan tugas.
- Pertimbangkan variasi konten dan kondisi penggunaan yang masih dapat ditangani pattern.
- Hindari membuat pattern yang terlalu spesifik sehingga hanya berguna untuk satu kasus tanpa alasan yang kuat.
- Hindari memaksakan pattern yang sama pada alur dengan kebutuhan atau konsekuensi berbeda.
- Pastikan pattern tetap dapat dipahami ketika digunakan di dalam konteks halaman atau fitur yang berbeda.

Pattern yang baik membantu tim menerapkan solusi yang telah dipahami tanpa harus merancang ulang susunan yang sama setiap kali kebutuhan muncul.

### 10.6 Menangani Keadaan dan Konten Komponen

Komponen harus dirancang dengan mempertimbangkan keadaan dan variasi konten yang mungkin terjadi selama penggunaan.

- Identifikasi keadaan relevan seperti default, selected, disabled, loading, empty, error, dan success sesuai tanggung jawab komponen.
- Tentukan bagaimana setiap keadaan dikenali dan informasi apa yang perlu disampaikan.
- Pastikan komponen tetap dapat digunakan ketika konten kosong, panjang, tidak tersedia, atau berubah.
- Pertimbangkan data yang tidak lengkap, jumlah item yang bervariasi, serta hasil yang tidak sesuai dengan contoh ideal.
- Hindari keadaan yang tidak didefinisikan dan dapat menghasilkan tampilan atau perilaku yang membingungkan.
- Pastikan keadaan komponen tidak bertentangan dengan keadaan sistem atau alur yang menaunginya.
- Dokumentasikan keadaan yang didukung serta batasan penggunaannya.

Tidak semua komponen memerlukan seluruh jenis keadaan. Keadaan harus ditetapkan sesuai fungsi dan kemungkinan kondisi nyata, bukan ditambahkan secara mekanis.

### 10.7 Menentukan Komposisi dan Hubungan Antar Komponen

Komponen harus dapat disusun menjadi antarmuka yang mudah dipahami dan tidak menimbulkan ketergantungan yang tidak perlu.

- Susun komponen berdasarkan hubungan fungsi dan kebutuhan tugas pengguna.
- Pastikan struktur induk dan bagian internal memiliki hubungan yang logis.
- Hindari komposisi terlalu dalam apabila membuat struktur dan tanggung jawab sulit dipahami.
- Berikan ruang bagi konten atau bagian yang memang perlu disediakan oleh konteks penggunaan.
- Pastikan komponen dapat digunakan bersama tanpa konflik pada ukuran, keadaan, atau tanggung jawab.
- Hindari ketergantungan pada urutan atau struktur internal yang tidak didokumentasikan.
- Evaluasi komposisi ketika perubahan pada satu komponen dapat memengaruhi komponen lain.

Komposisi yang baik mempertahankan batas tanggung jawab sekaligus memungkinkan komponen bekerja sebagai satu pengalaman yang utuh.

### 10.8 Memanfaatkan Design System dan Component Library

Design system atau component library dapat membantu penerapan komponen, tetapi penggunaannya harus tetap mengikuti kebutuhan produk.

- Evaluasi kesesuaian library berdasarkan kualitas, kemampuan, pemeliharaan, aksesibilitas, dan batasan teknisnya.
- Gunakan komponen bawaan apabila sesuai dengan kebutuhan dan karakter produk.
- Sesuaikan atau perluas komponen ketika terdapat kebutuhan yang tidak dapat dipenuhi secara memadai.
- Hindari mengadopsi seluruh pola library tanpa mengevaluasi relevansi dan dampaknya.
- Jangan menjadikan keterbatasan library sebagai satu-satunya dasar keputusan desain apabila alternatif yang layak tersedia.
- Dokumentasikan modifikasi atau wrapper yang memengaruhi API, tampilan, maupun perilaku komponen.
- Pertimbangkan risiko ketergantungan dan dampak perubahan versi terhadap komponen yang digunakan.

Library merupakan sarana implementasi, bukan standar visual yang harus diikuti secara mutlak. Produk tetap bertanggung jawab atas kualitas dan kesesuaian pengalaman yang dihasilkan.

### 10.9 Mendokumentasikan dan Memelihara Komponen serta Pattern

Komponen dan pattern harus memiliki dokumentasi yang cukup untuk mendukung penggunaan serta pengembangan yang konsisten.

- Dokumentasikan tujuan, konteks, variasi, keadaan, dan batas penggunaan.
- Sertakan contoh penggunaan yang mewakili kondisi umum dan kasus penting.
- Jelaskan penggunaan yang tidak dianjurkan apabila terdapat risiko salah penerapan.
- Jaga keselarasan antara dokumentasi, spesifikasi desain, dan implementasi.
- Tinjau komponen yang tidak lagi digunakan, tumpang tindih, atau memiliki variasi berlebihan.
- Kelola perubahan yang berdampak pada penggunaan komponen bersama secara terencana.
- Sediakan cara untuk menyampaikan masalah atau kebutuhan baru yang ditemukan oleh tim.

Dokumentasi harus cukup jelas untuk mengurangi ambiguitas, tetapi tidak perlu mengulang informasi yang sudah tersedia pada pedoman sistem lain.

### 10.10 Mengevaluasi Komponen dan Pattern

Komponen dan pattern harus dievaluasi berdasarkan kegunaan, konsistensi, kejelasan, fleksibilitas, serta biaya pemeliharaannya.

Evaluasi dapat mempertimbangkan pertanyaan berikut:

1. Apakah komponen atau pattern menyelesaikan kebutuhan yang jelas dan berulang?
2. Apakah tanggung jawab serta batas penggunaannya dapat dipahami?
3. Apakah variasi dan konfigurasi yang tersedia memang diperlukan?
4. Apakah komponen memberikan pengalaman yang konsisten tanpa mengabaikan konteks?
5. Apakah keadaan dan variasi konten yang relevan telah ditangani?
6. Apakah komposisi antar komponen tetap mudah dipahami dan dipelihara?
7. Apakah library atau design system yang digunakan sesuai dengan kebutuhan produk?
8. Apakah dokumentasi selaras dengan desain dan implementasi?
9. Apakah manfaat penggunaan ulang sebanding dengan kompleksitas abstraksi yang ditambahkan?

Evaluasi dapat dilakukan melalui inspeksi desain, pengujian komponen, peninjauan implementasi, serta pengamatan penggunaan pattern dalam alur nyata. Temuan harus digunakan untuk memperbaiki atau menyederhanakan sistem komponen secara terarah.

## 11. Interaction Design

Interaction Design mengatur bagaimana pengguna berkomunikasi dengan produk melalui tindakan, input, dan respons sistem. Fokus bagian ini adalah memastikan setiap interaksi dapat dipahami, dilakukan, dan diselesaikan dengan hasil yang dapat diprediksi. Ketentuan ini melengkapi spesifikasi komponen pada Section 10; aspek gerak visual dibahas pada Section 12, sedangkan persyaratan aksesibilitas dan adaptasi perangkat dibahas pada Section 13 dan 14.

### 11.1 Merancang Alur Interaksi Berdasarkan Tujuan

Alur interaksi harus membantu pengguna menyelesaikan tugas dengan langkah yang masuk akal dan beban yang proporsional.

- Identifikasi tujuan, prasyarat, tindakan, dan hasil yang diharapkan pada setiap alur.
- Susun langkah berdasarkan urutan kerja yang alami dan informasi yang dibutuhkan pengguna.
- Hindari langkah, konfirmasi, atau perpindahan konteks yang tidak memberikan manfaat yang jelas.
- Berikan pilihan yang relevan tanpa membebani pengguna dengan opsi yang tidak diperlukan.
- Pertahankan konteks dan kemajuan pengguna ketika alur melibatkan beberapa tahap.
- Pastikan tindakan penting tidak bergantung pada pengetahuan tersembunyi atau asumsi yang tidak dijelaskan.
- Sediakan jalur yang sesuai untuk membatalkan, kembali, atau memperbaiki tindakan apabila memungkinkan.

Alur yang lebih singkat tidak selalu lebih baik apabila menghilangkan konteks, kontrol, atau kesempatan pengguna untuk membuat keputusan yang tepat.

### 11.2 Menyediakan Affordance dan Discoverability

Antarmuka harus memberikan petunjuk yang cukup agar pengguna dapat mengenali elemen yang dapat digunakan dan memahami kemungkinan tindakannya.

- Bedakan elemen interaktif dari konten statis melalui petunjuk visual, posisi, label, atau perilaku yang sesuai.
- Gunakan label tindakan yang menjelaskan hasil, bukan istilah umum yang ambigu apabila konteks belum cukup jelas.
- Pastikan ikon memiliki makna yang dapat dikenali; berikan label atau penjelasan ketika maknanya tidak umum.
- Jangan mengandalkan hover, warna, atau petunjuk visual tunggal untuk mengungkap fungsi penting.
- Tampilkan opsi lanjutan pada konteks yang tepat tanpa membuat fungsi penting sulit ditemukan.
- Hindari elemen yang tampak dapat dioperasikan tetapi tidak memiliki tindakan.
- Pastikan petunjuk tetap tersedia pada metode input dan kondisi penggunaan yang didukung.

Discoverability harus seimbang dengan kesederhanaan tampilan. Fungsi yang jarang digunakan dapat ditempatkan secara kontekstual, tetapi tetap harus dapat ditemukan ketika dibutuhkan.

### 11.3 Menentukan Kontrol dan Metode Input

Kontrol dan metode input harus sesuai dengan jenis data, tindakan, frekuensi penggunaan, dan konteks tugas.

- Pilih kontrol berdasarkan tindakan yang perlu dilakukan, seperti memilih, memasukkan, mengubah, mengurutkan, atau mengonfirmasi nilai.
- Gunakan kontrol yang perilakunya dikenal atau mudah dipahami oleh sasaran pengguna.
- Hindari menggunakan kontrol yang kompleks apabila kebutuhan dapat diselesaikan dengan cara yang lebih langsung.
- Pertahankan hubungan yang jelas antara label, nilai, kontrol, dan instruksi pendukung.
- Pertimbangkan metode input yang relevan, termasuk keyboard, pointer, sentuhan, stylus, suara, dan teknologi bantu.
- Jangan membuat interaksi penting hanya dapat dilakukan melalui satu metode input apabila alternatif yang layak diperlukan.
- Pastikan nilai awal, pilihan bawaan, dan batasan input tidak mengarahkan pengguna pada keputusan yang keliru.
- Jelaskan konsekuensi pilihan ketika tindakan memiliki dampak yang tidak mudah dibatalkan.

Pemilihan kontrol harus didasarkan pada kebutuhan tugas dan karakteristik pengguna, bukan semata-mata ketersediaan komponen dalam library.

### 11.4 Memberikan Feedback dan Menampilkan Status Sistem

Sistem harus memberikan respons yang cukup agar pengguna memahami apakah tindakan diterima, sedang diproses, berhasil, atau gagal.

- Berikan feedback setelah tindakan yang mengubah data, keadaan, atau tampilan secara bermakna.
- Tampilkan status proses ketika operasi membutuhkan waktu atau belum menghasilkan keputusan akhir.
- Bedakan feedback sementara dari status yang perlu tetap terlihat sampai kondisi berubah.
- Pastikan pesan menjelaskan hasil atau keadaan yang relevan, bukan hanya menampilkan istilah teknis.
- Hindari feedback berlebihan untuk tindakan sederhana apabila dapat mengganggu alur kerja.
- Jangan menyatakan operasi berhasil sebelum sistem memastikan hasilnya.
- Pertahankan informasi penting ketika proses gagal atau belum selesai.
- Pastikan feedback ditempatkan dekat dengan konteks tindakan apabila hubungan tersebut membantu pemahaman.

Respons sistem harus cukup cepat atau memberikan indikasi kemajuan yang sesuai. Pengguna tidak boleh dibiarkan menebak apakah tindakan telah diterima.

### 11.5 Mengelola Keadaan dan Transisi Interaksi

Setiap interaksi harus memiliki keadaan yang relevan dan perubahan keadaan yang dapat dipahami.

- Identifikasi keadaan sebelum, selama, dan setelah tindakan dilakukan.
- Tentukan respons untuk keadaan aktif, tidak aktif, terpilih, tidak tersedia, sedang diproses, berhasil, dan gagal sesuai konteks.
- Pastikan perubahan keadaan tidak menghilangkan data atau konteks yang masih diperlukan.
- Cegah tindakan berulang yang tidak disengaja ketika operasi sebelumnya masih berlangsung.
- Jelaskan mengapa suatu tindakan tidak tersedia apabila alasannya tidak dapat dipahami dari konteks.
- Jaga agar perubahan keadaan antarelemen yang saling bergantung tetap selaras.
- Hindari perubahan keadaan yang mengejutkan atau mengubah hasil tanpa tindakan pengguna yang jelas.
- Dokumentasikan perilaku keadaan yang penting agar desain dan implementasi memberikan respons yang sama.

Bagian ini membahas makna dan perilaku keadaan interaksi. Penggunaan gerak atau animasi untuk memperlihatkan perubahan tersebut mengikuti prinsip Motion & Animation.

### 11.6 Mencegah Kesalahan dan Mendukung Pemulihan

Interaksi harus mengurangi kemungkinan kesalahan dan menyediakan cara yang jelas untuk pulih ketika kesalahan terjadi.

- Berikan batasan dan instruksi sebelum input atau tindakan apabila informasi tersebut dapat mencegah kesalahan.
- Gunakan validasi dan pembatasan yang proporsional tanpa menghalangi tindakan yang sah.
- Bedakan kesalahan pengguna, kegagalan sistem, dan kondisi eksternal apabila perbedaannya memengaruhi langkah pemulihan.
- Jelaskan masalah dengan bahasa yang dapat dipahami serta tunjukkan tindakan korektif yang relevan.
- Pertahankan input atau pekerjaan pengguna ketika terjadi kegagalan, selama aman dan memungkinkan.
- Sediakan undo, retry, atau mekanisme pemulihan lain ketika sesuai dengan sifat tindakan.
- Minta konfirmasi sebelum tindakan yang berdampak besar, destruktif, atau sulit dibatalkan.
- Jangan meminta konfirmasi berulang untuk tindakan rutin yang risikonya rendah.
- Hindari menyalahkan pengguna dalam pesan kesalahan.

Konfirmasi harus membantu pengguna memahami konsekuensi tindakan, bukan menjadi pengganti desain yang mencegah kesalahan.

### 11.7 Merancang Form dan Validasi Input

Form harus membantu pengguna memberikan informasi secara akurat dengan usaha yang wajar.

- Kelompokkan field berdasarkan hubungan dan urutan pengisian yang masuk akal.
- Gunakan label yang tetap terlihat dan menjelaskan informasi yang diminta.
- Tandai field wajib dan opsional secara konsisten.
- Berikan format, contoh, batasan, atau instruksi sebelum input apabila diperlukan.
- Pilih jenis field dan kontrol yang sesuai dengan data yang diminta.
- Validasi input pada waktu yang membantu pengguna memperbaiki masalah tanpa mengganggu proses pengisian.
- Tempatkan pesan validasi dekat dengan field terkait dan jelaskan cara memperbaikinya.
- Pertahankan nilai yang sudah dimasukkan ketika validasi atau pengiriman gagal.
- Hindari meminta informasi yang tidak diperlukan untuk menyelesaikan tujuan form.
- Jelaskan hasil pengiriman dan langkah berikutnya setelah proses selesai.

Validasi harus mempertimbangkan input yang sah dalam konteks nyata, termasuk variasi format, bahasa, dan metode penulisan. Aturan format tidak boleh lebih ketat daripada kebutuhan data yang sebenarnya.

### 11.8 Mendukung Navigasi, Orientasi, dan Kontinuitas Tugas

Interaksi navigasi harus membantu pengguna memahami posisi, pilihan yang tersedia, serta cara melanjutkan atau kembali dari suatu tugas.

- Sediakan petunjuk posisi atau konteks ketika struktur produk atau alur cukup kompleks.
- Pertahankan hubungan antara tindakan navigasi dan hasil perpindahan yang diharapkan.
- Hindari memindahkan pengguna ke konteks lain tanpa indikasi yang memadai.
- Pastikan tindakan kembali, tutup, atau batal memiliki hasil yang konsisten dengan ekspektasi pengguna.
- Pertahankan kemajuan tugas ketika pengguna berpindah tahap atau membuka informasi pendukung, apabila memungkinkan.
- Berikan cara untuk melanjutkan tugas yang tertunda atau belum selesai jika relevan.
- Hindari pola navigasi yang membuat pengguna kehilangan orientasi atau tidak dapat kembali ke konteks sebelumnya.
- Jelaskan perubahan konteks yang memengaruhi data, hak akses, atau hasil tindakan.

Struktur navigasi dan pengelompokan informasi mengikuti Information Architecture. Bagian ini berfokus pada perilaku navigasi selama pengguna menjalankan tugas.

### 11.9 Menangani Interaksi Asinkron dan Interupsi

Interaksi yang melibatkan proses tertunda, jaringan, atau pekerjaan latar harus tetap memberikan kejelasan dan kontrol.

- Tunjukkan bahwa tindakan telah diterima ketika hasilnya belum tersedia.
- Berikan indikator kemajuan atau perkiraan status hanya apabila informasinya dapat dipercaya.
- Tentukan perilaku ketika proses berhasil, gagal, dibatalkan, atau melewati batas waktu.
- Cegah pengiriman atau eksekusi ganda yang dapat menimbulkan efek samping.
- Sediakan pembatalan apabila proses dapat dihentikan dengan aman.
- Pertahankan hasil atau kemajuan yang sudah diperoleh ketika proses terinterupsi.
- Berikan cara untuk mencoba kembali tanpa mengulang langkah yang tidak perlu.
- Jelaskan ketika hasil mungkin belum tersinkron atau belum tersimpan secara permanen.
- Jangan menganggap perpindahan halaman, aplikasi, atau koneksi sebagai bukti bahwa proses telah selesai.

Perilaku harus mempertimbangkan kemungkinan koneksi terputus, aplikasi ditutup, atau pengguna beralih ke tugas lain. Batasan teknis dan tingkat kepastian status harus disampaikan secara jujur.

### 11.10 Mengevaluasi Interaction Design

Interaction Design harus dievaluasi berdasarkan keterpahaman, prediktabilitas, efisiensi, kemampuan pemulihan, dan keberhasilan penyelesaian tugas.

Evaluasi dapat mempertimbangkan pertanyaan berikut:

1. Apakah pengguna memahami tujuan dan langkah yang perlu dilakukan?
2. Apakah affordance, label, dan pilihan tindakan dapat ditemukan serta dipahami?
3. Apakah kontrol sesuai dengan jenis tugas dan metode input yang didukung?
4. Apakah sistem memberikan feedback dan status yang tepat waktu serta bermakna?
5. Apakah keadaan dan perubahan interaksi dapat diprediksi?
6. Apakah kesalahan dapat dicegah dan dipulihkan tanpa kehilangan pekerjaan yang tidak perlu?
7. Apakah form dan validasi membantu menghasilkan input yang benar?
8. Apakah pengguna dapat mempertahankan orientasi dan kontinuitas tugas?
9. Apakah proses asinkron dan interupsi ditangani secara jelas?
10. Apakah interaksi dapat digunakan oleh pengguna dengan kemampuan dan kebutuhan yang beragam?

Evaluasi dapat dilakukan melalui walkthrough tugas, pengujian usability, inspeksi alur, serta analisis kesalahan dan umpan balik pengguna. Temuan harus digunakan untuk memperbaiki alur dan perilaku interaksi, bukan hanya tampilan kontrol.

## 12. Motion & Animation

Motion & Animation mengatur penggunaan perubahan visual dari waktu ke waktu untuk membantu pengguna memahami hubungan, perubahan keadaan, dan respons antarmuka. Gerak harus memiliki tujuan yang jelas serta mendukung pengalaman penggunaan, bukan sekadar menjadi dekorasi. Prinsip pada bagian ini berlaku lintas platform; kemampuan dan batas teknis setiap platform dapat dijelaskan lebih lanjut dalam panduan implementasi.

### 12.1 Menentukan Tujuan Penggunaan Motion

Setiap gerak atau animasi harus memiliki tujuan yang dapat dijelaskan dalam konteks pengalaman pengguna.

- Gunakan motion untuk memperjelas perubahan keadaan, hubungan antar elemen, atau hasil tindakan.
- Gunakan animasi untuk membantu pengguna memahami perpindahan konteks atau kesinambungan suatu proses.
- Hindari gerak yang tidak menambah informasi, orientasi, atau kualitas pengalaman.
- Jangan menggunakan motion hanya untuk menarik perhatian apabila tidak berkaitan dengan kebutuhan pengguna.
- Pertimbangkan apakah informasi yang sama dapat disampaikan dengan cara statis yang lebih sederhana.
- Pastikan gerak tidak menghambat penyelesaian tugas atau akses terhadap fungsi utama.
- Sesuaikan kompleksitas motion dengan tingkat kepentingan dan konteks perubahan yang ditampilkan.

Motion harus memperkuat pemahaman terhadap antarmuka. Efek visual yang menarik tidak cukup menjadi alasan apabila gerak justru menambah beban atau gangguan.

### 12.2 Menjaga Kejelasan dan Makna Gerak

Gerak harus membantu pengguna memahami apa yang berubah dan bagaimana perubahan tersebut berhubungan dengan keadaan sebelumnya.

- Gunakan arah, urutan, dan hubungan gerak yang konsisten ketika perubahan memiliki makna yang sebanding.
- Pastikan gerak tidak memberikan kesan hubungan atau tindakan yang sebenarnya tidak terjadi.
- Tampilkan perubahan secara jelas tanpa membuat pengguna harus menafsirkan efek yang rumit.
- Hindari gerak yang mengaburkan konten, kontrol, atau status penting.
- Jangan mengandalkan animasi sebagai satu-satunya cara menyampaikan informasi.
- Pastikan hasil akhir tetap dapat dipahami apabila animasi tidak dijalankan.
- Pertimbangkan apakah gerak membantu pengguna mempertahankan orientasi ketika elemen muncul, berpindah, atau menghilang.

Makna gerak harus selaras dengan perilaku sistem. Animasi tidak boleh menjanjikan hasil yang berbeda dari keadaan aktual produk.

### 12.3 Mengatur Durasi, Kecepatan, dan Easing

Karakteristik waktu gerak harus mendukung persepsi dan respons yang wajar.

- Tentukan durasi berdasarkan jarak perubahan, kompleksitas, dan kepentingan informasi.
- Hindari animasi yang terlalu lambat sehingga menunda interaksi atau terlalu cepat sehingga sulit diamati.
- Gunakan easing untuk menggambarkan awal, percepatan, perlambatan, atau akhir gerak secara alami apabila sesuai.
- Terapkan karakter waktu yang konsisten pada gerak dengan tujuan dan konteks yang sebanding.
- Hindari nilai durasi dan easing arbitrer yang tersebar tanpa sistem atau alasan.
- Pastikan animasi tidak menunda tersedianya kontrol yang perlu segera digunakan.
- Evaluasi durasi pada perangkat dan kondisi performa yang realistis.

Tidak ada satu durasi atau kurva easing yang tepat untuk seluruh produk. Nilainya harus ditentukan melalui konteks penggunaan dan diuji terhadap pengalaman nyata.

### 12.4 Menggunakan Transisi dan Perubahan Keadaan

Transisi harus memperjelas hubungan antara keadaan sebelum dan sesudah perubahan.

- Gunakan transisi ketika membantu pengguna memahami perubahan tampilan atau keadaan.
- Pastikan keadaan akhir tetap jelas dan tidak bergantung pada animasi yang sedang berlangsung.
- Hindari transisi berlapis yang membuat pengguna sulit mengenali hasil tindakan.
- Jangan menambahkan transisi pada setiap perubahan apabila tidak memberikan manfaat.
- Pastikan transisi tidak menghalangi tindakan lanjutan yang sah.
- Tangani perubahan yang terjadi berulang atau cepat tanpa menghasilkan gerak yang saling bertumpuk dan membingungkan.
- Pertahankan perilaku yang dapat diprediksi ketika transisi dibatalkan atau terganggu.

Transisi visual harus mencerminkan perubahan keadaan yang sebenarnya. Definisi keadaan dan hasil interaksi tetap mengikuti Interaction Design.

### 12.5 Menjaga Performa dan Stabilitas

Motion harus dijalankan tanpa mengurangi responsivitas dan stabilitas produk secara berarti.

- Hindari animasi yang menyebabkan antarmuka terasa lambat atau tidak responsif.
- Pertimbangkan dampak gerak terhadap penggunaan CPU, GPU, baterai, dan sumber daya perangkat.
- Hindari menjalankan banyak animasi bersamaan apabila tidak diperlukan.
- Prioritaskan kelancaran pada gerak yang berkaitan langsung dengan tindakan pengguna.
- Pastikan konten dan kontrol tetap dapat diakses ketika animasi tertunda atau gagal.
- Uji motion pada perangkat dengan kemampuan dan kondisi performa yang berbeda.
- Hindari perubahan layout berulang yang menimbulkan pergeseran konten atau mengganggu pembacaan.
- Hentikan atau sederhanakan animasi yang tidak lagi relevan dengan konteks tampilan.

Kualitas motion tidak hanya ditentukan oleh tampilan ideal pada perangkat berperforma tinggi, tetapi juga oleh perilakunya pada kondisi penggunaan yang wajar.

### 12.6 Menghindari Gerak yang Mengganggu atau Berlebihan

Motion tidak boleh mengalihkan perhatian secara tidak proporsional atau menimbulkan ketidaknyamanan.

- Hindari gerak berulang yang tidak memiliki fungsi penting.
- Jangan menggunakan kedipan, kilatan, atau perubahan visual intens yang berisiko mengganggu pengguna.
- Hindari parallax, zoom, rotasi, atau gerak besar apabila tidak diperlukan untuk memahami antarmuka.
- Jangan menjalankan animasi otomatis secara terus-menerus tanpa alasan yang kuat.
- Batasi gerak dekoratif pada area dan durasi yang tidak mengganggu tugas utama.
- Pastikan animasi tidak menutupi informasi penting atau menghalangi kontrol.
- Evaluasi dampak gerak terhadap pengguna yang memiliki sensitivitas terhadap gerakan.

Jika gerak tidak memberikan nilai yang sebanding dengan potensi gangguannya, gunakan penyajian statis atau transisi yang lebih sederhana.

### 12.7 Mendukung Preferensi Reduced Motion

Produk harus mempertimbangkan pengguna yang memilih untuk mengurangi gerakan.

- Hormati preferensi sistem atau platform untuk mengurangi motion apabila tersedia.
- Sediakan alternatif yang mengurangi atau menghilangkan gerak non-esensial.
- Pertahankan informasi, status, dan hasil tindakan ketika animasi dinonaktifkan atau disederhanakan.
- Jangan menjadikan animasi sebagai prasyarat untuk memahami atau menggunakan fungsi.
- Bedakan gerak dekoratif dari gerak yang menyampaikan informasi penting.
- Pastikan perubahan keadaan tetap dapat dikenali melalui petunjuk non-gerak.
- Uji pengalaman dengan motion normal dan reduced motion.

Reduced motion tidak boleh menghilangkan fungsi atau informasi. Jika gerak memiliki peran informatif, sediakan cara lain untuk menyampaikan makna yang sama.

### 12.8 Mengelola Animasi Otomatis dan Berulang

Animasi yang berjalan tanpa tindakan langsung pengguna harus diterapkan secara hati-hati.

- Jalankan animasi otomatis hanya apabila memiliki tujuan yang jelas dan relevan.
- Hindari animasi berulang yang terus menarik perhatian ketika pengguna sedang mengerjakan tugas lain.
- Berikan kontrol untuk menghentikan, menjeda, atau menyembunyikan gerak yang berlangsung lama apabila diperlukan.
- Jangan memulai gerak yang mengubah konteks atau mengganggu input tanpa alasan yang dapat dipahami.
- Pastikan animasi otomatis tidak menghambat akses ke konten atau kontrol.
- Pertimbangkan kapan animasi harus berhenti, misalnya ketika konten tidak lagi terlihat atau pengguna berpindah konteks.
- Hindari memutar ulang animasi tanpa kebutuhan setelah pengguna telah memahami perubahan yang disampaikan.

Kontrol terhadap animasi harus sebanding dengan durasi, intensitas, dan dampaknya terhadap aktivitas pengguna.

### 12.9 Menjaga Konsistensi dan Mengelola Motion System

Motion system harus menyediakan pola yang dapat dipahami dan dipelihara tanpa menyeragamkan seluruh gerak.

- Kelola nilai waktu, easing, dan pola transisi melalui definisi terpusat apabila produk memiliki kebutuhan penggunaan berulang.
- Berikan nama yang menggambarkan peran atau tujuan motion.
- Gunakan pola yang konsisten untuk perubahan dengan makna dan konteks yang sebanding.
- Izinkan variasi apabila karakter perubahan atau kebutuhan tugas memang berbeda.
- Dokumentasikan tujuan, batas penggunaan, serta alternatif reduced motion untuk pola penting.
- Hindari membuat terlalu banyak variasi yang sulit dibedakan atau dipelihara.
- Tinjau dampak perubahan motion system terhadap komponen dan alur yang menggunakannya.
- Pastikan motion yang diterapkan library tetap sesuai dengan karakter dan kebutuhan produk.

Sistem motion harus membantu menjaga kualitas dan konsistensi, bukan menjadi kumpulan efek yang diterapkan secara otomatis pada setiap komponen.

### 12.10 Mengevaluasi Motion & Animation

Motion & Animation harus dievaluasi berdasarkan tujuan, kejelasan, kenyamanan, performa, dan dampaknya terhadap penyelesaian tugas.

Evaluasi dapat mempertimbangkan pertanyaan berikut:

1. Apakah setiap motion memiliki tujuan yang jelas dan relevan?
2. Apakah gerak membantu memahami perubahan atau hubungan antarelemen?
3. Apakah durasi, kecepatan, dan easing terasa sesuai dengan konteks?
4. Apakah transisi memperjelas keadaan tanpa menghambat tindakan?
5. Apakah animasi berjalan dengan stabil pada kondisi perangkat yang relevan?
6. Apakah gerak menghindari gangguan, kedipan, atau pengulangan yang tidak diperlukan?
7. Apakah preferensi reduced motion dihormati tanpa menghilangkan informasi?
8. Apakah animasi otomatis dapat dikendalikan ketika dampaknya terhadap pengguna cukup besar?
9. Apakah motion system konsisten dan dapat dipelihara?
10. Apakah pengalaman tetap dapat dipahami ketika animasi tidak dijalankan?

Evaluasi dapat dilakukan melalui inspeksi desain, pengujian pada perangkat nyata, pengamatan tugas pengguna, serta pemeriksaan performa dan preferensi motion. Temuan harus digunakan untuk mempertahankan gerak yang bermanfaat dan menghapus atau menyederhanakan gerak yang tidak diperlukan.

## 13. Accessibility & Inclusivity

Accessibility & Inclusivity memastikan produk dapat dipahami dan digunakan oleh orang dengan kemampuan, kebutuhan, pengalaman, bahasa, serta kondisi penggunaan yang beragam. Aksesibilitas harus dipertimbangkan sejak perencanaan dan desain, bukan hanya diperiksa setelah implementasi selesai. Prinsip pada bagian ini berlaku lintas platform; persyaratan teknis dan API spesifik dijelaskan dalam panduan implementasi terkait.

### 13.1 Menerapkan Prinsip Desain Inklusif

Desain harus mempertimbangkan keragaman pengguna dan hambatan yang mungkin muncul dalam konteks penggunaan nyata.

- Pertimbangkan kebutuhan pengguna dengan keterbatasan penglihatan, pendengaran, mobilitas, kemampuan kognitif, atau kombinasi kebutuhan tersebut.
- Perhatikan keterbatasan sementara dan situasional, seperti cedera, lingkungan bising, pencahayaan buruk, penggunaan satu tangan, atau koneksi yang tidak stabil.
- Jangan mengasumsikan bahwa seluruh pengguna memiliki kemampuan sensorik, motorik, kognitif, bahasa, perangkat, atau tingkat pengalaman yang sama.
- Gunakan bahasa dan representasi yang menghormati pengguna serta tidak memperkuat stereotip atau stigma.
- Pertimbangkan variasi bahasa, budaya, usia, literasi, dan konteks sosial yang relevan dengan sasaran produk.
- Libatkan pengguna dengan kebutuhan aksesibilitas dalam riset dan evaluasi apabila memungkinkan.
- Jangan menganggap satu solusi aksesibilitas otomatis sesuai untuk semua orang; sediakan pilihan yang relevan tanpa menambah kompleksitas yang tidak perlu.

Desain inklusif bertujuan mengurangi hambatan penggunaan. Hal ini tidak berarti setiap variasi harus diselesaikan melalui konfigurasi individual, tetapi keputusan desain harus didasarkan pada kebutuhan yang nyata dan dapat dipertanggungjawabkan.

### 13.2 Menyediakan Struktur dan Semantik yang Bermakna

Informasi dan kontrol harus memiliki struktur serta makna yang dapat dikenali, baik secara visual maupun oleh teknologi bantu.

- Gunakan struktur dokumen dan hierarki heading yang logis serta berurutan.
- Pastikan kontrol memiliki nama, peran, dan nilai atau keadaan yang dapat dikenali secara programatis.
- Hubungkan label, instruksi, dan pesan validasi dengan kontrol yang relevan.
- Tandai elemen dekoratif agar tidak menambah informasi yang tidak diperlukan bagi teknologi bantu.
- Sediakan nama atau alternatif tekstual untuk ikon dan kontrol yang tidak memiliki label teks terlihat.
- Gunakan elemen semantik sesuai tujuan, bukan hanya berdasarkan tampilan visualnya.
- Pastikan perubahan keadaan penting dapat dikenali secara programatis, bukan hanya melalui perubahan visual.

Struktur semantik harus menggambarkan fungsi dan hubungan yang sebenarnya. Tampilan yang terlihat benar tidak cukup apabila struktur yang diterima teknologi bantu menjadi ambigu atau tidak lengkap.

### 13.3 Mendukung Navigasi Keyboard dan Fokus

Fungsi utama produk harus dapat dioperasikan melalui metode input yang relevan tanpa bergantung sepenuhnya pada pointer atau gestur tertentu.

- Pastikan kontrol dan tindakan penting dapat dijangkau serta dioperasikan menggunakan keyboard apabila platform mendukungnya.
- Sediakan urutan fokus yang logis dan selaras dengan urutan serta tujuan konten.
- Tampilkan indikator fokus yang jelas dan tidak tertutup oleh elemen lain.
- Pastikan fokus tidak terperangkap tanpa mekanisme keluar yang dapat dipahami.
- Kelola perpindahan fokus ketika dialog, panel, menu, atau konteks interaksi baru dibuka dan ditutup.
- Jangan mengubah fokus secara tiba-tiba ketika pengguna sedang menjalankan tugas.
- Sediakan alternatif untuk tindakan yang hanya mengandalkan drag, hover, atau gestur kompleks apabila tindakan tersebut penting.
- Pastikan shortcut tidak mengambil alih fungsi umum atau menghalangi metode input standar tanpa alasan yang jelas.

Perilaku fokus harus membantu pengguna memahami posisi dan konteks interaksi. Detail teknis pengelolaan fokus dapat berbeda menurut platform dan harus dijabarkan dalam panduan implementasi.

### 13.4 Mendukung Screen Reader dan Teknologi Bantu

Antarmuka harus menyediakan informasi yang diperlukan agar teknologi bantu dapat menyampaikan konten, kontrol, dan perubahan keadaan secara tepat.

- Pastikan nama dan peran kontrol menjelaskan fungsi yang sebenarnya.
- Sediakan teks alternatif yang bermakna untuk gambar informatif; gambar dekoratif sebaiknya tidak menghasilkan pengumuman yang mengganggu.
- Jangan menggunakan nama kontrol yang sama untuk tindakan berbeda apabila dapat menimbulkan ambiguitas.
- Pastikan urutan pembacaan mengikuti hubungan dan urutan informasi yang masuk akal.
- Sampaikan perubahan status penting, hasil tindakan, dan pesan kesalahan melalui mekanisme yang dapat dikenali teknologi bantu.
- Hindari pengumuman otomatis yang terlalu sering atau tidak relevan sehingga mengganggu pengguna.
- Pastikan konten dan fungsi tidak hanya tersedia melalui hover, animasi, atau petunjuk visual.
- Uji pengalaman menggunakan screen reader dan teknologi bantu yang relevan dengan platform sasaran.

Dukungan teknologi bantu harus diperiksa pada implementasi nyata. Keberadaan label atau atribut aksesibilitas saja tidak menjamin bahwa alur penggunaan dapat dipahami dan diselesaikan.

### 13.5 Menjaga Keterbacaan dan Penyampaian Informasi

Informasi harus tetap dapat dipahami tanpa bergantung pada satu karakteristik visual atau sensorik.

- Jangan menyampaikan status, kategori, kesalahan, atau instruksi hanya melalui warna.
- Gunakan teks, ikon, pola, label, atau petunjuk tambahan yang sesuai untuk memperjelas makna visual.
- Pastikan teks dan komponen penting memiliki kontras yang memadai terhadap latar belakangnya.
- Hindari teks yang terlalu kecil, tipis, rapat, atau memiliki susunan yang menyulitkan pembacaan.
- Jangan menggunakan gambar teks apabila teks sebenarnya dapat disajikan sebagai teks yang dapat diakses.
- Pastikan informasi penting tidak hanya tersedia melalui audio; sediakan alternatif visual atau tekstual yang sesuai.
- Gunakan bahasa yang jelas dan langsung, serta jelaskan istilah khusus apabila sasaran pengguna mungkin belum mengenalnya.
- Jangan mengandalkan bentuk, posisi, atau warna sebagai satu-satunya petunjuk untuk memahami instruksi.

Ketentuan teknis mengenai kontras dan tipografi harus mengikuti standar aksesibilitas yang relevan serta dijelaskan secara konsisten dengan Color System dan Typography. Bagian ini menegaskan hasil aksesibilitas yang harus dicapai, bukan mengulang seluruh sistem visual tersebut.

### 13.6 Mendukung Pembesaran, Reflow, dan Variasi Tampilan

Konten harus tetap tersedia dan dapat digunakan ketika pengguna mengubah ukuran teks, memperbesar tampilan, atau menggunakan pengaturan tampilan alternatif.

- Pastikan pembesaran teks tidak menyebabkan konten penting terpotong atau fungsi utama tidak dapat dijangkau.
- Dukung reflow konten ketika ruang tampilan menyempit, sejauh sesuai dengan karakteristik platform dan jenis konten.
- Hindari ketergantungan pada ukuran tetap yang membuat teks, kontrol, atau informasi menjadi tidak terbaca.
- Pastikan urutan dan hubungan konten tetap dapat dipahami ketika tata letak berubah.
- Jangan menyembunyikan informasi atau fungsi penting hanya karena pengguna menggunakan pembesaran atau pengaturan tampilan tertentu.
- Pertimbangkan kebutuhan tema kontras tinggi, forced colors, atau preferensi tampilan sistem apabila tersedia.
- Uji tampilan dengan pembesaran dan konfigurasi teks yang berbeda, bukan hanya ukuran bawaan.

Adaptasi terhadap ukuran layar dan perangkat dibahas lebih lanjut pada Responsive & Adaptive Design. Bagian ini berfokus pada kemampuan pengguna untuk memperbesar dan menyesuaikan penyajian tanpa kehilangan akses terhadap informasi atau fungsi.

### 13.7 Menyediakan Target Interaksi dan Kontrol yang Aksesibel

Kontrol harus dapat dikenali, dijangkau, dan dioperasikan oleh pengguna dengan kemampuan motorik serta metode input yang beragam.

- Sediakan area interaksi yang memadai sesuai standar dan pedoman platform yang relevan.
- Berikan jarak yang cukup antar kontrol untuk mengurangi salah aktivasi.
- Jangan mengandalkan presisi gerakan tinggi untuk tindakan yang penting.
- Sediakan alternatif untuk gestur kompleks atau tindakan yang memerlukan gerakan berkelanjutan.
- Pastikan kontrol dapat digunakan dengan metode input yang didukung, termasuk keyboard, pointer, sentuhan, dan teknologi bantu.
- Hindari kontrol yang hanya muncul ketika pointer berada di atas elemen apabila fungsi tersebut perlu tersedia bagi semua pengguna.
- Pastikan keadaan aktif, terpilih, nonaktif, dan fokus dapat dibedakan dengan jelas.
- Jangan membuat kontrol terlalu kecil atau terlalu berdekatan hanya demi memenuhi komposisi visual.

Ukuran target dan jarak kontrol harus mengikuti standar aksesibilitas serta konvensi platform yang berlaku. Nilai teknis spesifik perlu diverifikasi dan dicantumkan pada panduan implementasi, bukan diasumsikan sama untuk seluruh platform.

### 13.8 Membuat Media dan Konten Multimodal yang Aksesibel

Konten audio, video, gambar, dan media interaktif harus menyediakan alternatif yang sesuai dengan informasi yang disampaikan.

- Sediakan caption untuk konten video yang memiliki dialog atau informasi audio penting.
- Sediakan transkrip untuk konten audio dan, apabila relevan, video.
- Pastikan informasi penting yang disampaikan melalui suara juga tersedia dalam bentuk visual atau tekstual.
- Sediakan deskripsi tekstual untuk gambar, diagram, atau visualisasi yang mengandung informasi penting.
- Jangan menggunakan caption atau teks alternatif yang tidak mewakili isi media secara akurat.
- Hindari pemutaran audio otomatis yang dapat mengejutkan atau mengganggu pengguna.
- Pastikan kontrol pemutar media dapat dikenali dan dioperasikan melalui metode input yang relevan.
- Untuk media langsung atau interaktif, jelaskan batasan aksesibilitas dan sediakan alternatif yang layak apabila memungkinkan.

Alternatif media harus mempertahankan informasi utama, bukan sekadar menyediakan pengganti formal. Jenis alternatif perlu disesuaikan dengan karakter konten dan kebutuhan pengguna.

### 13.9 Mendukung Pemahaman, Form, dan Pemulihan Kesalahan

Interaksi harus dapat dipahami dan diselesaikan tanpa mengandalkan ingatan, interpretasi yang ambigu, atau kemampuan tertentu yang tidak relevan dengan tugas.

- Gunakan instruksi dan label yang spesifik, konsisten, serta mudah dipahami.
- Jangan mengandalkan placeholder sebagai satu-satunya label field.
- Jelaskan format dan persyaratan input sebelum atau ketika pengguna membutuhkannya.
- Identifikasi kesalahan dengan jelas, hubungkan pesan dengan field terkait, dan jelaskan cara memperbaikinya.
- Jangan menghapus input yang valid ketika terjadi kesalahan atau kegagalan proses.
- Berikan waktu yang wajar untuk membaca, memahami, dan menyelesaikan tugas; sediakan kontrol waktu tambahan apabila relevan dan memungkinkan.
- Hindari perubahan konteks, pengiriman otomatis, atau tindakan yang tidak diharapkan ketika pengguna sedang memasukkan informasi.
- Gunakan pola dan istilah yang dapat diprediksi untuk mengurangi beban kognitif.
- Sediakan bantuan kontekstual untuk tugas kompleks tanpa memaksa pengguna membaca penjelasan yang tidak relevan.
- Pastikan pesan dan status penting dapat diakses oleh teknologi bantu.

Prinsip perilaku form, validasi, dan pemulihan dijelaskan pada Interaction Design. Bagian ini menekankan agar perilaku tersebut tetap dapat digunakan oleh pengguna dengan kebutuhan aksesibilitas yang beragam.

### 13.10 Menguji dan Mengevaluasi Aksesibilitas

Aksesibilitas harus dievaluasi selama proses desain dan implementasi, serta diperiksa kembali ketika produk atau pola interaksinya berubah.

Evaluasi dapat mempertimbangkan pertanyaan berikut:

1. Apakah struktur, nama, peran, dan keadaan elemen dapat dikenali secara programatis?
2. Apakah fungsi utama dapat dijangkau dan dioperasikan tanpa pointer?
3. Apakah indikator dan urutan fokus jelas serta dapat diprediksi?
4. Apakah screen reader dan teknologi bantu dapat menyampaikan konten serta perubahan keadaan secara tepat?
5. Apakah informasi tetap dapat dipahami tanpa mengandalkan warna, suara, atau gerak saja?
6. Apakah teks dan kontrol tetap dapat digunakan ketika ukuran tampilan atau teks diperbesar?
7. Apakah target interaksi dapat dioperasikan dengan kemampuan motorik yang beragam?
8. Apakah media menyediakan caption, transkrip, atau alternatif yang sesuai?
9. Apakah instruksi, form, dan pesan kesalahan mudah dipahami serta mendukung pemulihan?
10. Apakah pengalaman telah diuji dengan kombinasi teknologi bantu, perangkat, dan kondisi penggunaan yang relevan?

Evaluasi sebaiknya menggabungkan pemeriksaan otomatis, inspeksi manual, pengujian keyboard, pengujian dengan teknologi bantu, serta pengujian bersama pengguna penyandang disabilitas apabila memungkinkan. Pemeriksaan otomatis dapat membantu menemukan masalah tertentu, tetapi tidak menggantikan evaluasi manual dan pengujian pengalaman nyata.

Untuk konten web, [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/) dapat digunakan sebagai acuan teknis. Untuk aplikasi native, gunakan pula pedoman aksesibilitas resmi dari platform terkait; WCAG tidak boleh diasumsikan sebagai satu-satunya acuan teknis yang mencakup seluruh perilaku platform-native. Versi, tingkat kesesuaian, serta penerapan persyaratan harus ditentukan berdasarkan konteks produk dan diverifikasi pada tahap review. Memenuhi pemeriksaan teknis tertentu tidak dengan sendirinya membuktikan bahwa seluruh pengalaman telah inklusif atau bebas hambatan.

## 14. Responsive & Adaptive Design

Responsive & Adaptive Design memastikan antarmuka tetap dapat dipahami dan digunakan pada variasi ukuran layar, perangkat, orientasi, metode input, serta kondisi penggunaan. Responsivitas bukan sekadar mengecilkan atau memperbesar layout, sedangkan adaptivitas bukan alasan untuk mengubah perilaku secara tidak konsisten. Setiap penyesuaian harus mempertahankan akses terhadap informasi, fungsi, dan alur tugas yang relevan. Prinsip pada bagian ini berlaku lintas platform; detail breakpoint, API, dan teknik implementasi dijelaskan dalam panduan platform terkait.

### 14.1 Merancang Berdasarkan Konten dan Kebutuhan Pengguna

Keputusan responsive dan adaptive harus berangkat dari karakter konten, tugas, serta konteks penggunaan, bukan dari ukuran perangkat yang populer semata.

- Identifikasi konten, fungsi, dan tindakan yang harus tetap tersedia pada setiap kondisi tampilan.
- Tentukan prioritas informasi berdasarkan kebutuhan tugas, bukan sekadar urutan visual pada layar besar.
- Pertimbangkan konteks penggunaan seperti mobilitas, jarak pandang, orientasi perangkat, metode input, dan lingkungan.
- Jangan menganggap satu ukuran layar atau satu jenis perangkat mewakili seluruh pengguna.
- Pertahankan tujuan dan hasil tugas ketika susunan antarmuka berubah.
- Gunakan data penggunaan dan pengujian pada perangkat yang relevan untuk mendukung keputusan adaptasi.
- Hindari menyembunyikan fungsi penting hanya karena ruang tampilan terbatas.

Ukuran viewport dapat menjadi salah satu pertimbangan, tetapi keputusan perubahan layout harus didasarkan pada kebutuhan konten dan interaksi yang nyata.

### 14.2 Menetapkan Breakpoint Berdasarkan Kebutuhan Layout

Breakpoint harus ditentukan ketika komposisi atau perilaku antarmuka memerlukan perubahan agar tetap efektif.

- Tentukan breakpoint berdasarkan titik ketika konten mulai kehilangan keterbacaan, ruang, atau kegunaan.
- Hindari memilih breakpoint hanya karena mengikuti kategori perangkat atau framework tertentu.
- Gunakan jumlah breakpoint secukupnya untuk menangani perubahan layout yang bermakna.
- Pastikan transisi antar rentang ukuran tidak menimbulkan celah, tumpang tindih, atau keadaan yang tidak dapat digunakan.
- Pertimbangkan lebar konten aktual, bukan hanya lebar viewport keseluruhan.
- Dokumentasikan alasan dan dampak breakpoint yang memengaruhi struktur atau perilaku utama.
- Uji ukuran di sekitar setiap breakpoint, termasuk kondisi tepat sebelum dan sesudah perubahan.

Breakpoint harus menjadi keputusan desain yang dapat dijelaskan dan dipelihara, bukan kumpulan angka yang ditambahkan tanpa kebutuhan.

### 14.3 Mengatur Layout yang Fleksibel dan Proporsional

Layout harus memanfaatkan ruang yang tersedia tanpa memaksakan dimensi tetap yang menghambat konten.

- Gunakan ukuran fleksibel dan batas minimum atau maksimum ketika sesuai dengan karakter konten.
- Pastikan kolom, panel, dan area konten dapat menyesuaikan ruang tanpa membuat informasi terlalu padat atau terlalu renggang.
- Hindari lebar tetap yang menyebabkan overflow atau memotong konten pada viewport yang lebih sempit.
- Batasi lebar konten apabila area yang terlalu luas menyulitkan pembacaan atau pemindaian.
- Atur ulang kolom atau panel menjadi susunan yang lebih sesuai ketika ruang horizontal tidak mencukupi.
- Pertahankan hubungan visual dan logis antar elemen setelah layout berubah.
- Jangan mengandalkan scrolling horizontal untuk membaca konten umum apabila penyajian ulang dapat dilakukan tanpa menghilangkan makna.

Layout fleksibel harus tetap memiliki batas yang menjaga keterbacaan, stabilitas, dan kejelasan struktur.

### 14.4 Menyesuaikan Navigasi dan Struktur Konten

Navigasi dan penyajian konten dapat berubah mengikuti ruang yang tersedia, tetapi pengguna harus tetap dapat menemukan lokasi dan fungsi yang dibutuhkan.

- Pertahankan akses ke tujuan navigasi utama pada berbagai ukuran tampilan.
- Ubah pola navigasi hanya apabila perubahan tersebut meningkatkan kegunaan pada konteks terkait.
- Pastikan menu yang dipadatkan atau dipindahkan tetap mudah ditemukan dan dioperasikan.
- Jangan menghilangkan item navigasi penting tanpa menyediakan jalur alternatif yang jelas.
- Pertahankan urutan informasi yang logis ketika konten disusun ulang.
- Pastikan judul, konteks halaman, dan hubungan antarbagian tetap dapat dikenali.
- Hindari membuat pengguna harus mengingat informasi dari area yang tidak lagi terlihat untuk menyelesaikan tugas.
- Evaluasi dampak perubahan navigasi terhadap orientasi dan kontinuitas tugas.

Penyusunan ulang visual tidak boleh menghasilkan urutan baca atau urutan interaksi yang membingungkan.

### 14.5 Menyesuaikan Komponen dan Pola Interaksi

Komponen harus tetap berfungsi dan menyampaikan makna yang sama ketika ruang, perangkat, atau metode input berubah.

- Pastikan komponen dapat menyesuaikan ukuran dan susunan tanpa kehilangan konten atau kontrol penting.
- Pilih variasi komponen berdasarkan konteks penggunaan, bukan hanya agar tampilan terlihat lebih ringkas.
- Sediakan alternatif untuk interaksi yang tidak sesuai pada metode input tertentu, misalnya hover-only pada perangkat sentuh.
- Pastikan kontrol tetap memiliki affordance yang jelas ketika label, ikon, atau susunannya berubah.
- Hindari memadatkan kontrol hingga sulit dikenali atau dioperasikan.
- Pertahankan konsistensi makna, status, dan hasil tindakan pada seluruh variasi.
- Uji dialog, tabel, menu, form, dan komponen kompleks pada ruang tampilan yang terbatas.
- Pastikan komponen tidak menutupi konten atau kontrol penting ketika ukuran viewport berubah.

Perubahan presentasi komponen dapat berbeda antar konteks, tetapi tidak boleh mengubah hasil tindakan secara tidak terduga.

### 14.6 Mendukung Orientasi dan Metode Input yang Beragam

Desain harus mempertimbangkan bahwa perangkat dapat digunakan dalam orientasi dan dengan metode input yang berbeda.

- Pastikan fungsi utama tetap tersedia pada orientasi yang didukung.
- Jangan memaksa satu orientasi kecuali tugas atau karakteristik teknis benar-benar memerlukannya.
- Pertimbangkan perbedaan penggunaan keyboard, pointer, sentuhan, stylus, dan metode input lain yang relevan.
- Jangan mengasumsikan bahwa perangkat dengan layar kecil selalu menggunakan sentuhan atau perangkat dengan layar besar selalu menggunakan pointer.
- Pastikan perubahan orientasi tidak menghilangkan data yang sedang dimasukkan atau mengganggu progres tugas.
- Sesuaikan affordance dan kontrol dengan kemampuan metode input tanpa membuat perilaku menjadi tidak konsisten.
- Uji kombinasi orientasi dan metode input yang relevan dengan sasaran produk.

Kategori perangkat tidak boleh dijadikan satu-satunya dasar untuk menentukan kemampuan input yang tersedia.

### 14.7 Menangani Konten Dinamis dan Kondisi Ekstrem

Layout harus tetap stabil ketika konten berubah panjang, jumlah, atau keadaan, serta ketika ruang tampilan berada di luar kondisi ideal.

- Uji teks panjang, terjemahan, angka besar, nama pengguna, gambar, dan konten yang jumlahnya tidak dapat dipastikan.
- Pastikan konten tidak terpotong atau saling menimpa ketika ukuran teks dan bahasa berubah.
- Tangani keadaan kosong, loading, error, dan data dalam jumlah besar pada setiap variasi layout yang relevan.
- Hindari pergeseran layout yang tidak perlu ketika konten dimuat atau diperbarui.
- Pastikan elemen penting tetap dapat dijangkau pada viewport yang pendek maupun sempit.
- Tentukan perilaku overflow secara eksplisit untuk tabel, kode, grafik, dan konten yang memang memerlukan ruang dua dimensi.
- Sediakan cara untuk mengakses informasi yang tidak dapat ditampilkan sekaligus tanpa menghilangkan konteksnya.
- Uji pada ukuran yang tidak umum dan konten yang tidak ideal, bukan hanya pada contoh desain yang rapi.

Kondisi ekstrem harus diperlakukan sebagai bagian dari kualitas desain, bukan sebagai pengecualian yang boleh diabaikan.

### 14.8 Menjaga Aksesibilitas pada Berbagai Tampilan

Perubahan responsive dan adaptive harus mempertahankan aksesibilitas, termasuk ketika pengguna memperbesar konten atau menggunakan teknologi bantu.

- Pertahankan struktur semantik dan urutan baca yang logis ketika elemen dipindahkan atau disusun ulang.
- Pastikan urutan fokus tetap sesuai dengan urutan dan konteks interaksi.
- Jangan menyembunyikan konten atau kontrol yang diperlukan oleh pengguna teknologi bantu ketika tampilan berubah.
- Pastikan pembesaran teks dan reflow tidak menyebabkan fungsi utama hilang atau tidak dapat dijangkau.
- Jangan mengandalkan gestur, orientasi, atau kemampuan perangkat tertentu sebagai satu-satunya cara untuk menyelesaikan tugas.
- Pastikan target interaksi dan jarak antar kontrol tetap memadai pada setiap variasi.
- Pertahankan dukungan reduced motion dan preferensi tampilan pengguna.
- Uji perubahan layout dengan teknologi bantu serta konfigurasi tampilan yang relevan.

Ketentuan aksesibilitas umum dijelaskan pada Accessibility & Inclusivity. Bagian ini menekankan agar adaptasi layout tidak merusak pemenuhan kebutuhan tersebut.

### 14.9 Mengelola Perbedaan Platform dan Konteks Perangkat

Responsif dan adaptif harus mempertimbangkan kemampuan serta konvensi platform tanpa mengasumsikan bahwa seluruh platform membutuhkan implementasi yang sama.

- Gunakan pola platform-native apabila pola tersebut meningkatkan pemahaman dan kegunaan bagi pengguna sasaran.
- Pertimbangkan perbedaan safe area, system UI, window resizing, multi-window, dan batasan perangkat apabila relevan.
- Pastikan perubahan ukuran jendela pada perangkat desktop tidak menghasilkan layout yang rusak.
- Pertimbangkan kemampuan perangkat dan kondisi jaringan ketika penyajian konten atau media memiliki konsekuensi performa.
- Jangan memaksakan keseragaman implementasi apabila karakteristik platform membutuhkan pendekatan berbeda.
- Pertahankan identitas, terminologi, dan perilaku inti produk di antara platform.
- Dokumentasikan perbedaan yang berdampak pada tugas, aksesibilitas, atau konsistensi pengalaman.

Detail teknis harus dijelaskan dalam panduan implementasi platform. Prinsip universal tetap menjadi acuan untuk menjaga fungsi, kejelasan, dan kontinuitas pengalaman.

### 14.10 Mengevaluasi Responsive & Adaptive Design

Responsive & Adaptive Design harus diuji pada variasi tampilan dan kondisi penggunaan yang mewakili kebutuhan produk.

Evaluasi dapat mempertimbangkan pertanyaan berikut:

1. Apakah konten dan fungsi penting tetap tersedia pada ukuran tampilan yang relevan?
2. Apakah breakpoint muncul berdasarkan kebutuhan layout dan bekerja tanpa celah atau overflow yang tidak diharapkan?
3. Apakah layout tetap proporsional, terbaca, dan stabil pada ruang yang luas maupun terbatas?
4. Apakah navigasi dan urutan konten tetap mudah dipahami setelah disusun ulang?
5. Apakah komponen dan pola interaksi tetap dapat dikenali serta dioperasikan?
6. Apakah orientasi dan metode input yang relevan telah dipertimbangkan?
7. Apakah konten dinamis, teks panjang, dan keadaan ekstrem ditangani dengan baik?
8. Apakah aksesibilitas dan urutan fokus tetap terjaga pada variasi layout?
9. Apakah perbedaan platform telah ditangani tanpa menghilangkan konsistensi pengalaman inti?
10. Apakah desain telah diuji pada perangkat, viewport, dan kondisi penggunaan yang mewakili sasaran produk?

Pengujian sebaiknya mencakup resize bertahap, orientasi yang didukung, variasi konten, metode input, pembesaran tampilan, serta perangkat nyata atau emulator yang relevan. Pengujian pada beberapa ukuran preset saja tidak cukup untuk menemukan seluruh masalah. Temuan harus digunakan untuk memperbaiki aturan layout dan perilaku adaptasi, bukan sekadar menambahkan pengecualian untuk satu ukuran tertentu.

## 15. Anti-Patterns & Quality Standards

Bagian ini mengidentifikasi pola desain yang berulang kali menurunkan kejelasan, usability, aksesibilitas, konsistensi, atau kepercayaan pengguna. Anti-pattern bukan sekadar gaya visual yang tidak disukai; suatu pendekatan menjadi masalah ketika dampaknya menghambat tujuan pengguna atau menimbulkan risiko yang tidak dapat dibenarkan. Quality standards digunakan untuk menilai hasil desain berdasarkan fungsi dan konteks, bukan untuk memaksakan satu tampilan yang seragam.

### 15.1 Menghindari Desain Generik dan Ketergantungan pada Template

Desain tidak boleh bergantung pada template atau tren visual tanpa mempertimbangkan identitas, kebutuhan, dan karakter produk.

- Jangan menggunakan susunan halaman, komponen, atau gaya visual hanya karena populer atau mudah direplikasi.
- Hindari menjadikan satu template sebagai jawaban untuk seluruh jenis halaman dan alur tugas.
- Jangan menambahkan elemen dekoratif atau pola visual yang tidak mendukung fungsi maupun identitas produk.
- Gunakan component library dan design system sebagai alat bantu, bukan sebagai pengganti keputusan desain.
- Pastikan pilihan visual memiliki alasan yang berkaitan dengan karakter produk dan kebutuhan pengguna.
- Hindari meniru identitas visual produk lain hingga menimbulkan kebingungan atau menghilangkan karakter produk sendiri.

Penggunaan pola yang sudah dikenal tetap diperbolehkan apabila sesuai dengan konteks. Yang harus dihindari adalah penerapan tanpa evaluasi dan tanpa alasan yang jelas.

### 15.2 Menghindari Kompleksitas dan Kepadatan yang Tidak Perlu

Antarmuka tidak boleh membebani pengguna dengan informasi, pilihan, atau tindakan yang tidak relevan dengan tugasnya.

- Hindari menampilkan terlalu banyak informasi atau kontrol sekaligus tanpa prioritas yang jelas.
- Jangan memecah tugas sederhana menjadi langkah tambahan yang tidak memberikan manfaat.
- Hindari navigasi bertingkat atau kategori berlebihan yang menyulitkan penemuan informasi.
- Jangan menyembunyikan fungsi penting di balik terlalu banyak lapisan atau istilah yang tidak jelas.
- Hindari penggunaan istilah teknis tanpa kebutuhan atau penjelasan yang memadai.
- Jangan menghapus petunjuk, konteks, atau umpan balik penting hanya demi tampilan minimalis.
- Gunakan pengungkapan bertahap apabila benar-benar membantu mengelola kompleksitas dan tetap menjaga kemampuan menemukan informasi.

Kualitas tidak diukur dari sedikitnya elemen, tetapi dari kesesuaian antara kompleksitas antarmuka dan kompleksitas tugas.

### 15.3 Menghindari Penggunaan Komponen dan Pattern secara Berlebihan

Komponen dan pattern harus dipilih berdasarkan kebutuhan, bukan diterapkan secara otomatis pada setiap konten.

- Jangan membungkus seluruh konten dalam card apabila heading, daftar, tabel, atau struktur sederhana lebih sesuai.
- Hindari penggunaan modal, dialog, tab, accordion, carousel, dan menu bertingkat ketika penyajian langsung lebih mudah dipahami.
- Jangan membuat komponen dengan banyak variasi yang tidak memiliki perbedaan fungsi atau konteks yang jelas.
- Hindari membuat komponen terlalu abstrak hingga kebutuhan spesifik sulit dipenuhi atau perilakunya sulit dipahami.
- Jangan mengulang informasi yang sama pada beberapa komponen tanpa tujuan yang jelas.
- Pastikan pola berulang benar-benar menyelesaikan kebutuhan yang berulang, bukan sekadar menciptakan keseragaman.
- Jangan memaksakan komponen library apabila hasilnya bertentangan dengan kebutuhan interaksi atau karakter produk.

Komponen yang baik membantu menjaga konsistensi dan pemeliharaan. Jumlah komponen atau tingkat abstraksi bukan ukuran kualitas dengan sendirinya.

### 15.4 Menghindari Hierarki dan Komunikasi Visual yang Menyesatkan

Representasi visual harus menyampaikan prioritas, status, dan tindakan secara akurat.

- Jangan memberi penekanan yang sama kepada seluruh elemen sehingga prioritas sulit dikenali.
- Hindari penggunaan warna, ukuran, posisi, atau animasi yang membuat informasi sekunder tampak lebih penting daripada tugas utama.
- Jangan menggunakan ikon tanpa makna yang cukup jelas atau tanpa label ketika interpretasinya berpotensi ambigu.
- Hindari menyamarkan tindakan berisiko sebagai kontrol biasa atau membuat tindakan utama sulit dibedakan.
- Jangan menggunakan indikator status yang tidak mencerminkan keadaan sistem sebenarnya.
- Hindari grafik atau visualisasi yang mendistorsi hubungan dan perbandingan data.
- Jangan menggunakan elemen dekoratif yang menyerupai kontrol interaktif apabila elemen tersebut tidak dapat dioperasikan.

Representasi harus membantu pengguna membentuk pemahaman yang benar, bukan sekadar menarik perhatian.

### 15.5 Menghindari Interaksi yang Tidak Terduga atau Memaksa

Produk harus menghormati kendali pengguna dan tidak memanipulasi keputusan melalui pola interaksi yang menyesatkan.

- Jangan menggunakan dark patterns untuk mendorong tindakan yang tidak dimaksudkan pengguna.
- Hindari pilihan yang sengaja dibuat tidak seimbang, seperti membuat pembatalan jauh lebih sulit daripada persetujuan.
- Jangan menyembunyikan biaya, konsekuensi, batasan, atau informasi penting sebelum pengguna mengambil keputusan.
- Hindari tindakan otomatis yang mengubah data, mengirim informasi, atau memulai proses penting tanpa pemahaman dan persetujuan yang sesuai.
- Jangan membuat kontrol keluar, batal, atau kembali sulit ditemukan tanpa alasan yang sah.
- Pastikan tindakan destruktif atau berdampak besar memiliki konteks, konfirmasi, atau mekanisme pemulihan yang sebanding dengan risikonya.
- Jangan menggunakan notifikasi, badge, atau permintaan izin secara berlebihan untuk menarik perhatian tanpa kebutuhan yang jelas.

Interaksi harus mendukung keputusan yang terinformasi. Tujuan bisnis tidak membenarkan manipulasi atau penghilangan kendali pengguna.

### 15.6 Menghindari Ketidakkonsistenan dan Perilaku yang Tidak Dapat Diprediksi

Perbedaan antarbagian produk harus memiliki alasan dan tidak boleh merusak pemahaman pengguna.

- Hindari penggunaan istilah berbeda untuk fungsi yang sama tanpa alasan kontekstual.
- Jangan mengubah perilaku kontrol yang serupa secara tidak terduga.
- Hindari perubahan pola navigasi atau penempatan tindakan tanpa mempertimbangkan dampaknya terhadap orientasi pengguna.
- Jangan menampilkan status yang sama dengan representasi berbeda apabila perbedaan tersebut tidak bermakna.
- Pastikan variasi komponen memiliki tujuan dan batas penggunaan yang jelas.
- Hindari pengecualian desain yang terus bertambah tanpa meninjau kembali sistem atau pola dasarnya.
- Dokumentasikan penyimpangan yang diperlukan agar dapat dipahami dan dipelihara.

Konsistensi tidak berarti seluruh halaman harus identik. Perbedaan diperbolehkan apabila membantu memenuhi kebutuhan konteks dan tetap dapat diprediksi.

### 15.7 Menghindari Pengabaian Aksesibilitas dan Kondisi Penggunaan Nyata

Desain tidak boleh hanya bekerja untuk pengguna, perangkat, atau kondisi yang paling ideal.

- Jangan menjadikan warna, suara, gerak, hover, atau gestur kompleks sebagai satu-satunya cara memperoleh informasi atau menjalankan fungsi penting.
- Hindari teks, kontrol, dan target interaksi yang sulit digunakan pada konfigurasi tampilan atau metode input yang didukung.
- Jangan mengabaikan teknologi bantu dalam spesifikasi maupun pengujian.
- Hindari gerak, kilatan, atau perubahan otomatis yang mengganggu tanpa menyediakan alternatif atau kontrol yang sesuai.
- Jangan menganggap keberhasilan pemeriksaan otomatis sebagai bukti bahwa seluruh pengalaman sudah aksesibel.
- Uji konten panjang, bahasa berbeda, pembesaran, kondisi jaringan, dan variasi perangkat yang relevan.
- Jangan menganggap keterbatasan sementara atau situasional sebagai kondisi yang tidak perlu dipertimbangkan.

Persyaratan aksesibilitas dan adaptasi dijelaskan pada bagian terkait. Bagian ini menegaskan bahwa mengabaikannya merupakan masalah kualitas, bukan sekadar kekurangan kosmetik.

### 15.8 Menghindari Keputusan Visual tanpa Dasar dan Bukti yang Memadai

Keputusan desain harus dapat dijelaskan dan dievaluasi, terutama ketika berdampak pada tugas utama atau risiko pengguna.

- Jangan menganggap preferensi pribadi atau tren sebagai satu-satunya dasar keputusan.
- Hindari mengubah pola yang telah digunakan tanpa memahami masalah yang ingin diselesaikan.
- Jangan menyimpulkan keberhasilan hanya dari tampilan mockup atau demonstrasi pada kondisi ideal.
- Hindari mengabaikan umpan balik, temuan usability, atau data yang bertentangan dengan asumsi awal.
- Jangan menggunakan metrik visual atau engagement sebagai pengganti keberhasilan pengguna menyelesaikan tugas.
- Bedakan fakta, asumsi, batasan teknis, dan keputusan yang masih perlu divalidasi.
- Catat alasan untuk keputusan penting dan ketidakpastian yang masih ada.

Bukti yang diperlukan harus proporsional terhadap dampak keputusan. Tidak semua perubahan membutuhkan riset besar, tetapi keputusan berisiko tinggi tidak boleh hanya mengandalkan dugaan.

### 15.9 Menetapkan Standar Kualitas yang Dapat Dievaluasi

Kualitas desain harus dinilai berdasarkan hasil yang dapat diamati dan relevan dengan tujuan produk.

Standar kualitas sekurang-kurangnya mempertimbangkan aspek berikut:

- **Purpose and task fit:** desain mendukung tujuan produk dan membantu pengguna menyelesaikan tugas yang dimaksud.
- **Clarity:** informasi, navigasi, status, dan tindakan dapat dipahami tanpa interpretasi yang tidak perlu.
- **Usability:** alur dapat diselesaikan secara efektif, efisien, dan dengan tingkat kesalahan yang dapat diterima.
- **Accessibility:** konten dan fungsi dapat digunakan oleh pengguna dengan kebutuhan serta metode interaksi yang beragam.
- **Consistency:** istilah, pola, komponen, dan perilaku konsisten pada konteks yang sebanding.
- **Reliability:** keadaan, feedback, dan hasil tindakan mencerminkan kondisi sistem secara akurat.
- **Adaptability:** pengalaman tetap berfungsi pada variasi perangkat, tampilan, konten, dan konteks yang didukung.
- **Maintainability:** keputusan desain dan pola yang digunakan dapat dipahami, didokumentasikan, serta dikembangkan.
- **Distinctiveness:** karakter visual mendukung identitas produk tanpa mengorbankan fungsi atau usability.

Kriteria tersebut harus diterjemahkan menjadi indikator yang sesuai dengan produk, misalnya keberhasilan penyelesaian tugas, tingkat kesalahan, waktu penyelesaian, temuan aksesibilitas, atau konsistensi penerapan pola. Target kuantitatif harus ditetapkan berdasarkan konteks dan baseline yang relevan, bukan menggunakan angka universal tanpa dasar.

### 15.10 Menangani Trade-off dan Menentukan Prioritas Perbaikan

Tidak semua kebutuhan dapat dipenuhi dengan bobot yang sama pada setiap situasi. Trade-off harus dinilai secara transparan dan tidak boleh digunakan untuk membenarkan masalah mendasar yang dapat dicegah.

- Prioritaskan keselamatan, privasi, aksesibilitas, kejelasan, dan keberhasilan tugas ketika terjadi konflik keputusan.
- Pertimbangkan frekuensi, tingkat dampak, jumlah pengguna terdampak, serta kemungkinan pemulihan ketika menentukan prioritas masalah.
- Bedakan masalah yang menghalangi tugas utama dari kekurangan visual yang tidak berdampak langsung.
- Jangan mengorbankan informasi atau kontrol penting hanya untuk memenuhi target estetika atau kepadatan layout.
- Jelaskan alasan, risiko, batasan, dan alternatif ketika suatu kebutuhan belum dapat dipenuhi.
- Tetapkan pemilik dan rencana tindak lanjut untuk masalah kualitas yang belum diselesaikan.
- Tinjau kembali trade-off ketika konteks, kemampuan platform, atau kebutuhan pengguna berubah.

Prioritas perbaikan harus didasarkan pada dampak terhadap pengguna dan produk. Detail proses review, pencatatan temuan, dan validasi penyelesaian dibahas pada Design Review & Validation.

## 16. Design Review & Validation

Bagian ini menetapkan proses untuk meninjau dan memvalidasi kualitas desain sepanjang siklus pengembangan produk. Review dan validation harus menghasilkan keputusan yang dapat ditelusuri berdasarkan kriteria, konteks penggunaan, serta bukti yang relevan. Prosesnya perlu proporsional terhadap risiko dan dampak perubahan; tidak setiap perubahan memerlukan metode pengujian yang sama.

Bagian ini mengatur siklus pemeriksaan, pencatatan temuan, pengambilan keputusan, dan tindak lanjut. Prinsip desain dan persyaratan teknis yang menjadi dasar penilaian tetap mengacu pada bagian terkait dalam dokumen ini serta panduan implementasi platform.

### 16.1 Menetapkan Tujuan dan Cakupan Review

Setiap review harus memiliki tujuan yang jelas agar pemeriksaan berfokus pada kualitas dan risiko yang relevan.

- Tentukan keputusan yang perlu didukung oleh review, misalnya kelayakan konsep, kesiapan prototipe, kesesuaian implementasi, atau kesiapan rilis.
- Tetapkan bagian produk, alur tugas, komponen, platform, dan kelompok pengguna yang termasuk dalam cakupan.
- Identifikasi risiko yang perlu diperiksa, termasuk dampak terhadap penyelesaian tugas, aksesibilitas, privasi, keandalan, dan konsistensi pengalaman.
- Sesuaikan kedalaman review dengan kompleksitas, tingkat perubahan, konsekuensi kegagalan, serta jumlah pengguna yang mungkin terdampak.
- Tentukan hal yang berada di luar cakupan dan alasan pengecualiannya agar hasil review tidak ditafsirkan terlalu luas.
- Lakukan review pada tahap yang memungkinkan masalah ditemukan sebelum biaya perubahan menjadi terlalu besar, serta ulangi ketika terjadi perubahan signifikan.

Review dapat dilakukan pada konsep, wireframe, prototype, implementasi, maupun produk yang telah dirilis. Pemeriksaan kualitas implementasi teknis tetap diperlukan, tetapi tidak menggantikan penilaian terhadap pengalaman pengguna.

### 16.2 Menentukan Kriteria dan Kesiapan Review

Kriteria harus ditetapkan sebelum pemeriksaan agar penilaian tidak berubah mengikuti preferensi reviewer atau hasil yang diharapkan.

- Turunkan kriteria dari tujuan produk, kebutuhan pengguna, persyaratan yang berlaku, dan risiko yang telah diidentifikasi.
- Tentukan tugas atau skenario yang akan diperiksa, termasuk hasil yang diharapkan dan kondisi awal yang diperlukan.
- Nyatakan asumsi, batasan, dependensi, serta keputusan desain yang belum tervalidasi.
- Tetapkan bukti yang dibutuhkan, seperti artefak desain, prototipe, build yang dapat diuji, data penggunaan, atau hasil pengujian sebelumnya.
- Pastikan materi review cukup lengkap untuk dinilai, memiliki versi atau identitas yang jelas, dan tidak mencampur perubahan yang belum siap tanpa penjelasan.
- Bedakan kriteria wajib, rekomendasi, dan pertanyaan eksploratif. Kriteria wajib yang belum terpenuhi harus dicatat secara eksplisit.
- Tentukan kondisi yang membuat review perlu ditunda, misalnya build tidak dapat dijalankan, alur utama tidak tersedia, atau konteks pengujian tidak dapat direproduksi.

Kesiapan review bukan berarti desain harus sudah sempurna. Tujuannya adalah memastikan reviewer memiliki konteks dan bukti yang cukup untuk memberikan penilaian yang bermakna.

### 16.3 Melibatkan Peran dan Perspektif yang Relevan

Komposisi reviewer harus mencerminkan jenis keputusan dan risiko yang sedang diperiksa.

- Libatkan perwakilan desain, produk, dan engineering sesuai tanggung jawab masing-masing.
- Sertakan keahlian aksesibilitas, keamanan, privasi, konten, atau operasional ketika perubahan menyentuh area tersebut.
- Libatkan pengguna sasaran atau perwakilan yang memahami konteks penggunaan ketika validasi membutuhkan perspektif langsung dari pengguna.
- Pastikan reviewer memahami tujuan, cakupan, kriteria, dan batasan pemeriksaan sebelum memberikan penilaian.
- Hindari menjadikan satu peran sebagai satu-satunya sumber keputusan untuk aspek di luar keahliannya.
- Tetapkan pihak yang bertanggung jawab mengoordinasikan review, mencatat keputusan, dan memastikan tindak lanjut.
- Berikan ruang bagi perspektif yang berbeda dan dokumentasikan perbedaan pendapat yang berpengaruh terhadap keputusan.

Keterlibatan harus proporsional. Review sederhana dapat dilakukan oleh tim kecil, sedangkan perubahan berisiko tinggi membutuhkan keahlian dan perspektif yang lebih luas.

### 16.4 Meninjau Artefak Desain dan Implementasi

Review harus memeriksa apakah maksud desain diterjemahkan dengan tepat ke pengalaman yang benar-benar diterima pengguna.

- Bandingkan implementasi dengan spesifikasi, prototype, atau keputusan desain yang telah disepakati.
- Periksa struktur informasi, hierarki, konten, komponen, status, dan alur tugas pada konteks penggunaan yang termasuk dalam cakupan.
- Pastikan perbedaan antara desain dan implementasi disengaja, memiliki alasan, serta tidak mengurangi fungsi atau kualitas pengalaman.
- Evaluasi hasil pada kondisi nyata, bukan hanya screenshot atau keadaan ideal yang dipilih untuk demonstrasi.
- Periksa variasi konten, keadaan kosong, loading, error, sukses, data panjang, dan kondisi lain yang relevan dengan produk.
- Tinjau perilaku kontrol dan hasil tindakan, bukan hanya kesamaan tampilan.
- Gunakan perbandingan visual atau pixel-level inspection sebagai alat bantu ketika relevan, bukan sebagai satu-satunya ukuran fidelity atau kualitas.
- Pastikan perubahan selama implementasi tidak menghilangkan keputusan penting tanpa evaluasi dan dokumentasi.

Perbedaan visual kecil tidak otomatis menjadi masalah apabila tidak berdampak pada tujuan, kejelasan, atau konsistensi. Sebaliknya, implementasi yang tampak mirip tetap dapat gagal apabila perilaku atau akses terhadap fungsi berbeda dari yang diharapkan.

### 16.5 Melakukan Usability Review dan Pengujian Pengguna

Metode evaluasi harus dipilih berdasarkan pertanyaan yang ingin dijawab dan tingkat bukti yang dibutuhkan.

- Gunakan heuristic review atau usability inspection untuk menemukan masalah yang dapat dikenali melalui prinsip usability dan pemeriksaan terstruktur.
- Gunakan pengujian berbasis tugas ketika perlu mengetahui apakah pengguna dapat memahami dan menyelesaikan alur yang penting.
- Pilih peserta yang mewakili karakteristik dan konteks pengguna sasaran; jelaskan keterbatasan apabila sampel tidak mencakup seluruh kelompok yang relevan.
- Susun skenario yang realistis dan hindari memberi petunjuk yang secara tidak wajar mengarahkan peserta menuju jawaban.
- Amati keberhasilan tugas, kesalahan, hambatan, kebutuhan bantuan, pemahaman, dan komentar peserta tanpa hanya mengandalkan pendapat akhir.
- Bedakan temuan observasi dari interpretasi reviewer dan hipotesis yang masih perlu diuji.
- Gunakan metode kualitatif, kuantitatif, atau gabungan sesuai kebutuhan; jangan menganggap satu sesi atau satu metrik mewakili seluruh pengalaman.
- Terapkan persetujuan, perlindungan data, dan praktik riset yang etis ketika melibatkan peserta.

Evaluasi heuristik merupakan inspeksi oleh evaluator untuk menemukan potensi masalah, bukan pengganti pengujian dengan pengguna. Hasilnya sebaiknya digunakan untuk melengkapi riset dan pengujian berbasis tugas, bukan untuk menyimpulkan sendiri bahwa solusi telah terbukti sesuai dengan kebutuhan pengguna.

Riset pengguna dan pemahaman kebutuhan dijelaskan pada User-Centered Design. Bagian ini berfokus pada penerapan metode evaluasi untuk memeriksa solusi dan mendokumentasikan hasilnya.

### 16.6 Memvalidasi Aksesibilitas dan Variasi Penggunaan

Validasi harus mencakup kondisi dan kebutuhan yang dapat memengaruhi kemampuan pengguna dalam mengakses informasi serta menyelesaikan tugas.

- Gabungkan pemeriksaan otomatis dengan pemeriksaan manual; hasil otomatis saja tidak cukup untuk menyimpulkan bahwa produk aksesibel.
- Periksa struktur semantik, keyboard, fokus, teknologi bantu, keterbacaan, kontras, pembesaran, reflow, dan alternatif media sesuai cakupan produk.
- Uji kombinasi perangkat, ukuran tampilan, orientasi, metode input, bahasa, dan konfigurasi yang relevan dengan pengguna sasaran.
- Sertakan pengujian dengan teknologi bantu dan, bila memungkinkan serta relevan, libatkan pengguna penyandang disabilitas.
- Periksa variasi keadaan, konten ekstrem, gangguan jaringan, dan interupsi yang dapat mengubah pengalaman.
- Catat konfigurasi pengujian dan keterbatasannya agar hasil dapat ditafsirkan serta direproduksi.
- Rujuk persyaratan dan teknik pemeriksaan pada Accessibility & Inclusivity serta Responsive & Adaptive Design, tanpa menganggap satu jenis pemeriksaan mencakup seluruh kebutuhan.

Kriteria WCAG ditulis agar dapat diuji melalui kombinasi pemeriksaan otomatis dan evaluasi manusia. Namun, kesesuaian terhadap kriteria teknis tidak selalu menjamin bahwa konten mudah digunakan oleh seluruh kelompok pengguna; pengujian usability tetap diperlukan dan sebaiknya melibatkan pengguna penyandang disabilitas apabila relevan.

Validasi harus mempertimbangkan kombinasi kondisi yang realistis. Lulus pada satu perangkat, satu metode input, atau satu alat pemeriksa tidak membuktikan bahwa seluruh variasi penggunaan telah tercakup.

### 16.7 Mendokumentasikan Temuan dan Tingkat Dampak

Setiap temuan yang memerlukan tindakan harus dicatat secara cukup jelas agar dapat dipahami, diverifikasi, dan ditindaklanjuti.

Catatan temuan sebaiknya mencakup:

- Identitas atau judul masalah yang unik.
- Konteks, halaman, komponen, alur, dan versi produk yang terdampak.
- Langkah reproduksi atau skenario ketika masalah muncul.
- Hasil yang diamati dan hasil yang diharapkan.
- Bukti pendukung, seperti rekaman, screenshot, log, hasil pengujian, atau kutipan observasi yang relevan.
- Dampak terhadap pengguna, tugas, aksesibilitas, dan tujuan produk.
- Tingkat keparahan, frekuensi atau kondisi kemunculan, serta kelompok yang terdampak jika diketahui.
- Pemilik tindak lanjut, status, keputusan, dan tautan ke perubahan atau pengujian terkait.

Tingkat dampak harus ditentukan berdasarkan konsekuensi terhadap pengguna dan produk, bukan semata-mata kemudahan perbaikan atau preferensi reviewer. Gunakan kategori keparahan yang konsisten dalam proyek, jelaskan definisinya, dan hindari presisi numerik yang tidak didukung bukti.

Pisahkan masalah yang telah direproduksi dari dugaan atau rekomendasi. Apabila bukti belum cukup, tandai ketidakpastian dan tentukan cara memperoleh informasi tambahan.

### 16.8 Memprioritaskan Perbaikan dan Melakukan Retest

Temuan harus ditangani berdasarkan dampak, urgensi, dan risiko residual.

- Prioritaskan masalah yang menghalangi tugas utama, menyebabkan kehilangan atau kerusakan data, mengurangi aksesibilitas secara signifikan, atau menimbulkan risiko keamanan maupun privasi.
- Pertimbangkan tingkat keparahan, frekuensi, cakupan pengguna, kemungkinan pemulihan, serta keberadaan alternatif yang dapat digunakan.
- Bedakan masalah yang wajib diselesaikan sebelum rilis dari perbaikan yang dapat dijadwalkan setelah rilis dengan alasan dan mitigasi yang jelas.
- Tetapkan pemilik, tindakan, target penyelesaian, dan kondisi penerimaan untuk setiap temuan yang ditindaklanjuti.
- Setelah perbaikan, ulangi skenario yang sebelumnya gagal dan periksa kemungkinan regresi pada area terkait.
- Tutup temuan hanya setelah hasil perbaikan diverifikasi atau keputusan penerimaan risiko dicatat oleh pihak yang berwenang.
- Buka kembali temuan apabila masalah tetap terjadi atau muncul kembali pada versi berikutnya.

Retest harus memeriksa hasil yang diharapkan, bukan sekadar memastikan perubahan kode atau visual telah diterapkan. Prioritas dan trade-off harus konsisten dengan Quality Standards pada bagian Anti-Patterns & Quality Standards.

### 16.9 Menetapkan Keputusan dan Persetujuan

Hasil review harus berujung pada keputusan yang eksplisit dan dapat ditelusuri.

- Nyatakan apakah desain atau implementasi disetujui, disetujui dengan tindak lanjut, perlu direvisi, atau belum dapat dinilai.
- Tetapkan kriteria go/no-go yang sesuai dengan risiko dan persyaratan wajib sebelum review dimulai.
- Jangan memberikan persetujuan apabila masalah kritis belum ditangani atau risiko penting belum dievaluasi.
- Dokumentasikan penyimpangan dari rekomendasi SHOULD atau SHOULD NOT beserta alasan, dampak, alternatif, dan pihak yang menyetujuinya.
- Jika ketentuan MUST atau MUST NOT tidak terpenuhi, catat sebagai ketidaksesuaian, jelaskan dampak dan mitigasinya, serta dokumentasikan keputusan pihak yang berwenang. Penerimaan risiko tidak boleh dicatat sebagai pemenuhan ketentuan.
- Pastikan persetujuan diberikan oleh pihak yang memiliki kewenangan dan kompetensi untuk aspek yang dinilai.
- Catat versi artefak atau build yang disetujui agar persetujuan tidak dianggap berlaku otomatis untuk perubahan berikutnya.
- Lakukan review ulang apabila perubahan setelah persetujuan memengaruhi kriteria, alur utama, aksesibilitas, atau risiko yang telah dinilai.

Persetujuan bukan pernyataan bahwa produk bebas dari seluruh masalah. Persetujuan menunjukkan bahwa bukti dan risiko yang diketahui telah dinilai terhadap kriteria yang disepakati dan keputusan tindak lanjut telah ditetapkan.

### 16.10 Memantau Kualitas setelah Rilis dan Melakukan Iterasi

Validasi tidak berhenti ketika produk dirilis. Pengalaman aktual dapat mengungkap masalah yang tidak muncul dalam desain atau lingkungan pengujian.

- Pantau sinyal yang relevan, seperti keberhasilan tugas, tingkat kesalahan, permintaan bantuan, laporan masalah, feedback, dan hambatan aksesibilitas.
- Gabungkan metrik dengan laporan kualitatif dan konteks penggunaan; jangan menggunakan engagement atau jumlah interaksi sebagai satu-satunya indikator keberhasilan.
- Bandingkan hasil dengan baseline dan tujuan yang telah ditetapkan, serta perhatikan perubahan populasi pengguna atau kondisi produk.
- Lindungi privasi pengguna ketika mengumpulkan telemetry, feedback, atau data perilaku; kumpulkan hanya data yang diperlukan dan sesuai kebijakan.
- Tinjau pola masalah yang berulang untuk menentukan apakah penyebabnya berada pada satu komponen, alur, sistem desain, atau asumsi produk.
- Perbarui dokumentasi, kriteria, dan keputusan desain ketika bukti baru menunjukkan perlunya perubahan.
- Jadwalkan evaluasi ulang setelah perubahan besar, penambahan fitur, perubahan platform, atau munculnya pola masalah baru.
- Gunakan hasil pemantauan untuk memperbaiki produk secara bertahap dan memverifikasi dampak perubahan berikutnya.

Temuan pascarilis harus kembali masuk ke siklus review dengan cakupan dan prioritas yang sesuai. Dengan demikian, kualitas desain diperlakukan sebagai tanggung jawab berkelanjutan, bukan pemeriksaan satu kali sebelum rilis.

---

## Referensi

Referensi berikut menjadi landasan untuk terminologi tingkat kewajiban, evaluasi aksesibilitas, dan metode review usability. Gunakan versi resmi terbaru ketika menetapkan persyaratan untuk proyek tertentu.

- Bradner, S. (1997). [RFC 2119 — Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119.html).
- Leiba, B. (2017). [RFC 8174 — Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174.html).
- World Wide Web Consortium (W3C). (2024). [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/).
- W3C Web Accessibility Initiative. [Understanding Conformance](https://www.w3.org/WAI/WCAG22/Understanding/conformance).
- Nielsen Norman Group. [10 Usability Heuristics for User Interface Design](https://www.nngroup.com/articles/ten-usability-heuristics/).
- Moran, K., & Gordon, K. (2023). [Heuristic Evaluations: How to Conduct](https://www.nngroup.com/articles/how-to-conduct-a-heuristic-evaluation/).

## Riwayat Dokumen

- 0.1.0 — 28 Desember 2026: menyelesaikan draf 16 bagian dan review substantif awal; revisi serta final validation dilakukan melalui Draft Pull Request.
