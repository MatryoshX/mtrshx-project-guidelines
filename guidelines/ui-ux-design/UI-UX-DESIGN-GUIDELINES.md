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

Untuk membedakan tingkat kewajiban setiap ketentuan, dokumen ini menggunakan istilah berikut:

| Istilah | Makna |
|---|---|
| MUST | Ketentuan wajib yang harus dipenuhi. |
| MUST NOT | Ketentuan yang tidak diperbolehkan. |
| SHOULD | Rekomendasi kuat yang sebaiknya diikuti, kecuali terdapat alasan yang dapat dipertanggungjawabkan. |
| SHOULD NOT | Praktik yang sebaiknya dihindari, kecuali terdapat alasan yang dapat dipertanggungjawabkan. |
| MAY | Ketentuan opsional yang dapat diterapkan sesuai kebutuhan dan konteks. |

Penggunaan istilah tersebut bertujuan untuk memperjelas perbedaan antara persyaratan wajib, rekomendasi, dan pilihan dalam penerapan guidelines.

### 1.7 Cara Menggunakan Dokumen

Guidelines ini harus digunakan sebagai referensi sepanjang proses perancangan dan pengembangan produk digital.

Penggunaannya mencakup:

1. **Planning:** memahami kebutuhan pengguna, tujuan produk, dan konteks penggunaan.
2. **Design:** menerapkan prinsip visual, layout, komponen, dan interaksi.
3. **Implementation:** menerjemahkan keputusan desain ke dalam implementasi sesuai platform dan teknologi.
4. **Review:** mengevaluasi konsistensi, usability, accessibility, dan kualitas visual.
5. **Maintenance:** mempertahankan kualitas dan konsistensi desain seiring perkembangan produk.

Tidak semua rekomendasi harus diterapkan secara identik pada setiap produk. Penerapannya harus mempertimbangkan kebutuhan, kompleksitas, dan batasan masing-masing proyek.

Namun, setiap penyimpangan dari ketentuan MUST atau MUST NOT harus memiliki alasan yang jelas dan dapat dipertanggungjawabkan.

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

Setiap penyimpangan dari ketentuan wajib harus memiliki alasan yang jelas dan dapat dipertanggungjawabkan. Keputusan tersebut juga sebaiknya didokumentasikan apabila berdampak terhadap konsistensi atau pengalaman pengguna dalam jangka panjang.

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

*Bagian ini akan disusun pada tahap berikutnya.*

## 5. Layout & Composition

*Bagian ini akan disusun pada tahap berikutnya.*

## 6. Visual Hierarchy

*Bagian ini akan disusun pada tahap berikutnya.*

## 7. Typography

*Bagian ini akan disusun pada tahap berikutnya.*

## 8. Color System

*Bagian ini akan disusun pada tahap berikutnya.*

## 9. Spacing & Sizing

*Bagian ini akan disusun pada tahap berikutnya.*

## 10. Components & Patterns

*Bagian ini akan disusun pada tahap berikutnya.*

## 11. Interaction Design

*Bagian ini akan disusun pada tahap berikutnya.*

## 12. Motion & Animation

*Bagian ini akan disusun pada tahap berikutnya.*

## 13. Accessibility & Inclusivity

*Bagian ini akan disusun pada tahap berikutnya.*

## 14. Responsive & Adaptive Design

*Bagian ini akan disusun pada tahap berikutnya.*

## 15. Anti-Patterns & Quality Standards

*Bagian ini akan disusun pada tahap berikutnya.*

## 16. Design Review & Validation

*Bagian ini akan disusun pada tahap berikutnya.*

---

## Riwayat Dokumen

- 0.1.0 — 28 Desember 2026: membuat struktur awal 16 bagian dan draf Section 1.
