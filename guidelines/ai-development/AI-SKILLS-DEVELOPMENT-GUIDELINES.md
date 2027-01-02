# AI Skills Development Guidelines

Versi 0.1.0 | 31 Desember 2026\
Status: Aktif — baseline awal\
Lisensi: CC BY 4.0, kecuali dinyatakan lain

## Daftar Isi

1. [Pendahuluan dan Cakupan](#1-pendahuluan-dan-cakupan)
2. [Fundamental AI Skills](#2-fundamental-ai-skills)
3. [Prinsip Perancangan Skill](#3-prinsip-perancangan-skill)
4. [Arsitektur Skill](#4-arsitektur-skill)
5. [Organisasi Direktori dan File](#5-organisasi-direktori-dan-file)
6. [Metadata dan Konvensi Penamaan](#6-metadata-dan-konvensi-penamaan)
7. [Instruksi dan Organisasi Konten](#7-instruksi-dan-organisasi-konten)
8. [Pengelolaan Knowledge dan Referensi](#8-pengelolaan-knowledge-dan-referensi)
9. [Perancangan Workflow dan Prosedur](#9-perancangan-workflow-dan-prosedur)
10. [Tools dan Integrasi Eksternal](#10-tools-dan-integrasi-eksternal)
11. [Persyaratan Keamanan dan Keselamatan](#11-persyaratan-keamanan-dan-keselamatan)
12. [Pengujian dan Validasi](#12-pengujian-dan-validasi)
13. [Kompatibilitas dan Portabilitas](#13-kompatibilitas-dan-portabilitas)
14. [Versioning dan Pemeliharaan](#14-versioning-dan-pemeliharaan)
15. [Distribusi dan Deployment](#15-distribusi-dan-deployment)
16. [Dokumentasi dan Tata Kelola](#16-dokumentasi-dan-tata-kelola)

---

## 1. Pendahuluan dan Cakupan

### 1.1 Tujuan

AI Skills Development Guidelines menetapkan prinsip dan persyaratan untuk merancang, mengembangkan, menguji, mendokumentasikan, mendistribusikan, serta memelihara AI Skills yang dapat digunakan kembali.

Pedoman ini bertujuan membantu pengembang menghasilkan Skills yang:

- Memiliki tujuan, cakupan, dan kondisi penggunaan yang jelas.
- Menyajikan instruksi yang dapat dipahami dan diterapkan secara konsisten oleh sistem AI yang kompatibel.
- Memisahkan instruksi inti dari referensi dan sumber daya pendukung.
- Dapat diuji berdasarkan perilaku dan hasil yang diharapkan.
- Mengelola akses tools, data, dan tindakan eksternal secara aman.
- Memiliki batas kompatibilitas dan ketergantungan platform yang terdokumentasi.
- Dapat dipelihara dan didistribusikan melalui workflow yang dapat ditelusuri.

Pedoman ini berfokus pada kualitas artefak Skill dan proses pengembangannya. Pedoman ini tidak menetapkan cara membangun atau melatih model AI maupun mewajibkan penggunaan satu framework agent tertentu.

### 1.2 Pendekatan Universal-first

Pedoman ini menggunakan pendekatan **Universal-first**: desain Skill harus mengutamakan format terbuka, struktur yang dapat dipindahkan, serta instruksi yang tidak bergantung pada satu penyedia AI selama kebutuhan tugas memungkinkan.

Agent Skills Specification menjadi acuan format interoperabel utama untuk struktur direktori dan file `SKILL.md`. Spesifikasi tersebut tidak berarti setiap AI Chat, AI Agent, atau platform otomatis mendukung pemuatan Skill. Dukungan, lokasi instalasi, mekanisme aktivasi, dan kemampuan runtime tetap harus diverifikasi pada platform sasaran.

Ketika fitur khusus platform diperlukan:

1. Pisahkan instruksi atau konfigurasi khusus platform dari konten inti yang portabel.
2. Dokumentasikan platform, versi, dependensi, dan alasan penggunaan fitur khusus.
3. Sediakan fallback yang masuk akal apabila memungkinkan.
4. Jangan menyatakan suatu Skill kompatibel dengan platform yang belum diuji.

### 1.3 Cakupan

Pedoman ini mencakup:

- Analisis kebutuhan dan perancangan Skill.
- Arsitektur, struktur direktori, dan organisasi file.
- Metadata, identitas, serta konvensi penamaan.
- Penulisan instruksi, workflow, dan prosedur.
- Pengelolaan referensi, knowledge, contoh, dan aset.
- Penggunaan tools serta integrasi eksternal.
- Keamanan, privasi, batas kewenangan, dan persetujuan tindakan.
- Pengujian, validasi, kompatibilitas, dan portabilitas.
- Versioning, pemeliharaan, distribusi, dan tata kelola.

Skill dapat dirancang untuk membantu interaksi berbasis AI Chat maupun AI Agent. Perbedaan kemampuan runtime harus dinyatakan secara eksplisit: AI Chat mungkin hanya dapat menggunakan instruksi dan materi yang diberikan dalam konteks, sedangkan AI Agent dapat memiliki kemampuan memanggil tools atau menjalankan workflow jika platform dan izinnya mendukung.

### 1.4 Di luar cakupan

Hal-hal berikut tidak menjadi fokus utama pedoman ini:

- Pengembangan, training, atau fine-tuning model AI.
- Implementasi AI Agent framework atau orchestration engine.
- Pengembangan backend, aplikasi, atau infrastruktur AI secara menyeluruh.
- Pengembangan MCP server atau API provider secara mendalam.
- Penetapan kebijakan keamanan organisasi secara menyeluruh.
- Instruksi penggunaan satu produk AI tertentu sebagai satu-satunya metode.
- Otomatisasi yang tidak berkaitan langsung dengan desain atau penggunaan Skill.

Topik tersebut dapat dirujuk sebagai dependensi atau mekanisme integrasi apabila relevan.

### 1.5 Sasaran pembaca

Pedoman ini ditujukan kepada:

- AI Skills Developers dan AI Agent Designers.
- Software Engineers yang mengembangkan workflow berbantuan AI.
- Technical Writers dan Documentation Engineers.
- Maintainers yang mengelola katalog Skills.
- Reviewer yang menilai kualitas, keamanan, dan kompatibilitas Skill.
- Pengguna teknis yang mengadaptasi Skill untuk proyek atau platform tertentu.

### 1.6 Istilah normatif

Istilah **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, dan **MAY** digunakan untuk menyatakan tingkat kewajiban. Maknanya mengikuti RFC 2119 dan RFC 8174 ketika ditulis dengan huruf kapital.

| Istilah | Makna |
|---|---|
| MUST | Persyaratan wajib dalam cakupan penerapannya. |
| MUST NOT | Larangan dalam cakupan penerapannya. |
| SHOULD | Rekomendasi kuat; penyimpangan memerlukan alasan yang dapat dipertanggungjawabkan. |
| SHOULD NOT | Praktik yang sebaiknya dihindari kecuali ada alasan kontekstual yang jelas. |
| MAY | Pilihan yang bersifat opsional. |

Persyaratan bersyarat hanya berlaku ketika kondisi yang disebutkan terpenuhi. Dokumen atau Skill harus menjelaskan kondisi tersebut agar ketentuan tidak diterapkan di luar konteksnya.

## 2. Fundamental AI Skills

### 2.1 Definisi AI Skill

AI Skill adalah paket instruksi dan sumber daya terorganisasi yang dirancang untuk membantu sistem AI menjalankan jenis tugas atau workflow tertentu secara konsisten dan dapat digunakan kembali.

Dalam format Agent Skills, sebuah Skill umumnya memiliki direktori tersendiri dengan file `SKILL.md` sebagai entry point. File tersebut memuat metadata dan instruksi utama; direktori dapat pula berisi referensi, script, atau aset pendukung sesuai kebutuhan.

Skill bukan model AI, bukan jaminan bahwa AI memiliki kemampuan yang sebelumnya tidak tersedia, dan bukan pemberian izin otomatis untuk mengakses tools atau data. Hasil penerapan Skill tetap bergantung pada model, platform, konteks, tools, izin, serta kualitas instruksinya.

### 2.2 Komponen konseptual

Komponen berikut dapat digunakan untuk menjelaskan isi dan perilaku Skill. Tidak semuanya harus menjadi file terpisah.

| Komponen | Tanggung jawab |
|---|---|
| Metadata | Mengidentifikasi Skill dan membantu sistem menemukan atau memilihnya. |
| Instructions | Menjelaskan tujuan, kondisi penggunaan, dan cara menjalankan tugas. |
| References | Menyediakan pengetahuan atau ketentuan pendukung yang diperlukan. |
| Scripts | Menyediakan otomasi deterministik jika memang diperlukan dan diizinkan. |
| Assets | Menyediakan berkas pendukung seperti template atau materi statis. |
| Constraints | Menjelaskan batasan, larangan, prasyarat, dan kebutuhan persetujuan. |
| Validation criteria | Menjelaskan cara menilai apakah hasil memenuhi tujuan Skill. |

Komponen tersebut dapat berada dalam satu file atau beberapa file. Pemisahan harus didasarkan pada kebutuhan pemeliharaan, penggunaan ulang, dan efisiensi konteks, bukan sekadar menambah jumlah file.

### 2.3 Perbedaan Skill dengan konsep terkait

Skill perlu dibedakan dari mekanisme lain dalam sistem AI agar tanggung jawab dan batas kemampuannya tidak disalahartikan.

| Konsep | Fungsi utama | Hubungan dengan Skill |
|---|---|---|
| Prompt | Permintaan atau konteks untuk satu interaksi atau tugas. | Dapat meminta AI menggunakan suatu Skill. |
| System instructions | Aturan tingkat sistem yang mengatur perilaku umum AI. | Menjadi konteks dan batas yang harus dipatuhi Skill. |
| Knowledge | Informasi, data, atau referensi. | Dapat disertakan atau dirujuk oleh Skill. |
| Tools | Mekanisme untuk melakukan tindakan atau mengakses sistem. | Dapat digunakan oleh Skill jika runtime menyediakan dan mengizinkannya. |
| MCP | Protokol untuk menghubungkan aplikasi AI dengan tools dan sumber data. | Dapat menjadi salah satu mekanisme integrasi, bukan syarat sebuah Skill. |
| Agent | Sistem yang dapat mengatur langkah dan menggunakan tools untuk mencapai tujuan. | Dapat memilih dan menjalankan Skill sebagai bagian dari workflow. |

Skill tidak menggantikan instruksi tingkat sistem, kebijakan platform, atau otorisasi tools. Jika terjadi konflik, Skill tidak boleh mengarahkan AI untuk mengabaikan aturan atau batas kewenangan yang lebih tinggi.

### 2.4 Penggunaan pada AI Chat dan AI Agent

Skill dapat mendukung dua pola penggunaan dengan karakteristik berbeda.

**AI Chat:**

- Instruksi Skill dapat membantu menjawab, menganalisis, meninjau, atau menghasilkan artefak.
- Kemampuan memuat Skill secara otomatis bergantung pada platform.
- Tindakan eksternal hanya dapat dilakukan jika tersedia mekanisme dan izin yang sesuai.
- Jika tidak ada tool, Skill harus mengarahkan AI untuk menjelaskan keterbatasan atau meminta input yang diperlukan, bukan mengklaim telah melakukan tindakan.

**AI Agent:**

- Skill dapat menjelaskan tahapan tugas, kondisi pemilihan tools, dan kriteria hasil.
- Agent dapat menjalankan tindakan bertahap hanya jika tools tersedia dan diizinkan.
- Instruksi Skill harus membedakan tindakan yang boleh dilakukan, tindakan yang memerlukan konfirmasi, dan tindakan yang dilarang.
- Hasil tool harus diperiksa sebelum agent menyatakan pekerjaan berhasil.

Satu Skill dapat mendukung keduanya, tetapi klaim kompatibilitas dan kemampuan eksekusi harus dibatasi pada platform yang benar-benar mendukungnya.

### 2.5 Pemilihan dan aktivasi Skill

Deskripsi dan metadata Skill harus membantu sistem menentukan relevansinya terhadap permintaan. Instruksi harus menjelaskan kapan Skill digunakan, kapan tidak digunakan, serta prasyarat penting.

Skill tidak boleh mengasumsikan bahwa keberadaan file berarti Skill selalu aktif. Mekanisme discovery, loading, activation, dan invocation ditentukan oleh platform atau integrasi yang digunakan.

Apabila pemilihan Skill keliru atau konteks tidak mencukupi, sistem harus dapat meminta klarifikasi, menyatakan keterbatasan, atau tidak menggunakan Skill tersebut.

### 2.6 Keterbatasan AI Skills

Pengembang harus memahami dan mengomunikasikan batasan berikut:

- Instruksi tidak menjamin model selalu mengikuti seluruh ketentuan.
- Model dapat salah memahami permintaan, referensi, atau hasil tool.
- Skill tidak dapat menyediakan tool, kredensial, izin, atau akses yang tidak dimiliki runtime.
- Perilaku dapat berbeda antar-model dan platform.
- Referensi dapat menjadi usang atau tidak tersedia.
- Script dapat gagal karena lingkungan, dependensi, atau izin.
- Pengujian yang berhasil pada satu konfigurasi tidak membuktikan kompatibilitas universal.

Keterbatasan yang memengaruhi penggunaan harus dicatat dalam dokumentasi Skill dan dipertimbangkan dalam pengujian.

## 3. Prinsip Perancangan Skill

### 3.1 Universal-first

Skill SHOULD menggunakan struktur dan konvensi terbuka sebagai dasar. Fitur khusus platform MAY digunakan jika memberikan manfaat yang jelas dan keterbatasannya terdokumentasi.

Konten inti sebaiknya tetap dapat dipahami tanpa bergantung pada nama tool, path, atau mekanisme aktivasi yang hanya berlaku pada satu provider.

### 3.2 Tujuan dan tanggung jawab yang jelas

Setiap Skill MUST memiliki tujuan utama dan cakupan yang dapat dijelaskan. Skill SHOULD berfokus pada satu kapabilitas atau kelompok tugas yang saling berkaitan.

Hindari Skill yang menggabungkan banyak pekerjaan tidak terkait hanya untuk mengurangi jumlah direktori. Sebaliknya, jangan memecah workflow sederhana menjadi banyak Skill apabila pemisahan tersebut menambah kompleksitas tanpa manfaat yang nyata.

### 3.3 Modularity dan reusability

Instruksi, referensi, script, dan aset SHOULD dipisahkan ketika memiliki tanggung jawab, siklus perubahan, atau pola penggunaan yang berbeda.

Skill SHOULD menghindari ketergantungan yang tidak perlu terhadap satu proyek. Jika instruksi memang khusus proyek, konteks dan batas penerapannya harus dinyatakan dengan jelas.

### 3.4 Progressive disclosure

Informasi harus disajikan bertahap sesuai kebutuhan:

1. Metadata membantu menemukan dan memilih Skill.
2. `SKILL.md` memberikan instruksi inti dan petunjuk penggunaan.
3. Referensi tambahan dibaca ketika tugas memerlukannya.
4. Script atau aset digunakan hanya ketika relevan dan diizinkan.

Jangan memasukkan seluruh materi referensi ke instruksi utama apabila hal itu membuat Skill sulit dipahami atau menambah konteks yang tidak diperlukan. Namun, pemisahan juga tidak boleh membuat instruksi inti kehilangan informasi penting untuk menjalankan tugas dengan benar.

### 3.5 Instruksi yang eksplisit dan dapat ditindaklanjuti

Instruksi SHOULD menyebutkan kondisi, input, langkah, batasan, dan hasil yang diharapkan secara jelas.

Hindari istilah subjektif seperti “periksa dengan baik” tanpa menjelaskan aspek yang harus diperiksa. Gunakan langkah dan kriteria yang dapat diamati, tetapi jangan membuat prosedur terlalu kaku ketika keputusan kontekstual memang diperlukan.

### 3.6 Efisiensi konteks

Konten harus relevan terhadap tujuan Skill. Hindari pengulangan instruksi, penyalinan referensi yang tidak perlu, dan penjelasan yang tidak membantu pelaksanaan tugas.

Efisiensi konteks tidak boleh mengorbankan kejelasan, keselamatan, atau informasi penting.

### 3.7 Keamanan dan batas kewenangan

Keamanan harus dipertimbangkan sejak desain. Skill MUST membedakan instruksi tepercaya dari data atau konten eksternal yang tidak tepercaya.

Skill MUST NOT mengarahkan AI untuk mengungkap rahasia, mengabaikan kebijakan tingkat lebih tinggi, melewati kontrol akses, atau melakukan tindakan di luar kewenangan yang diberikan.

Tindakan yang berdampak besar, sulit dibatalkan, atau mengubah sumber daya eksternal harus memiliki kontrol dan persetujuan yang sesuai dengan risiko.

### 3.8 Testability dan verifiability

Skill SHOULD dirancang agar perilaku penting dan hasilnya dapat diuji. Kriteria keberhasilan harus sesuai dengan tujuan, bukan sekadar memeriksa apakah AI menghasilkan jawaban.

Pengembang harus membedakan hasil yang benar-benar diamati dari asumsi, simulasi, atau klaim yang belum diverifikasi.

### 3.9 Maintainability

Struktur, instruksi, dan referensi harus mudah diperbarui. Hindari duplikasi aturan yang sama di banyak tempat apabila satu referensi terpelihara dapat digunakan.

Perubahan yang memengaruhi perilaku, kompatibilitas, keamanan, atau prasyarat harus ditinjau dan dicatat sesuai kebijakan versioning.

### 3.10 Transparansi batasan dan asumsi

Skill harus menyatakan prasyarat, dependensi, platform yang diuji, batas kemampuan, serta asumsi yang memengaruhi hasil.

Jangan menyatakan Skill universal, aman, atau kompatibel secara luas tanpa bukti yang memadai. Jika belum diuji, status tersebut harus dinyatakan sebagai belum diverifikasi.

## 4. Arsitektur Skill

### 4.1 Tujuan arsitektur

Arsitektur Skill menjelaskan bagaimana kapabilitas, instruksi, referensi, dependensi, dan integrasi disusun untuk memenuhi tujuan Skill. Bagian ini membahas struktur logis dan hubungan antarkomponen; aturan penempatan fisik file dibahas pada Section 5.

Pengembang MUST merancang arsitektur berdasarkan kebutuhan tugas, risiko, pola penggunaan, dan batas kemampuan runtime. Struktur yang lebih kompleks tidak otomatis lebih baik. Skill SHOULD menggunakan arsitektur paling sederhana yang tetap memenuhi kebutuhan fungsional, keamanan, dan pemeliharaan.

### 4.2 Model arsitektur konseptual

Sebuah Skill dapat dipahami melalui lapisan tanggung jawab berikut:

| Lapisan | Tanggung jawab | Pertanyaan desain |
|---|---|---|
| Discovery | Membantu sistem mengenali relevansi Skill. | Dalam kondisi apa Skill layak dipilih? |
| Instruction | Mengarahkan cara tugas dilakukan. | Apa yang harus dilakukan, dalam urutan atau kondisi apa? |
| Knowledge | Menyediakan informasi dan referensi pendukung. | Informasi apa yang diperlukan untuk mengambil keputusan? |
| Execution | Menggunakan tools atau script yang tersedia untuk melakukan pekerjaan. | Tindakan apa yang dapat dilakukan oleh runtime? |
| Validation | Memeriksa hasil dan menentukan apakah tujuan tercapai. | Bukti apa yang menunjukkan hasil memenuhi kriteria? |

Lapisan tersebut merupakan model konseptual, bukan kewajiban untuk membuat satu file atau komponen terpisah bagi setiap lapisan. Satu komponen dapat menjalankan lebih dari satu tanggung jawab apabila pemisahan tidak memberikan manfaat yang berarti.

### 4.3 Batas tanggung jawab dan ruang lingkup

Setiap Skill MUST memiliki batas tanggung jawab yang dapat dikenali. Desain harus menjelaskan:

- Jenis tugas yang ditangani.
- Jenis tugas yang tidak ditangani.
- Input dan prasyarat yang dibutuhkan.
- Hasil atau keluaran yang diharapkan.
- Informasi, tools, dan dependensi eksternal yang diperlukan.
- Keputusan atau tindakan yang tetap menjadi tanggung jawab pengguna.

Skill SHOULD tidak mengambil alih tanggung jawab yang tidak berkaitan dengan tujuan utamanya. Jika sebuah permintaan melampaui cakupan, Skill harus mengarahkan sistem untuk menjelaskan batasan, meminta klarifikasi, atau menyerahkan pekerjaan kepada kapabilitas lain yang sesuai.

Batas tanggung jawab juga harus mencegah dua Skill dalam satu kumpulan memiliki instruksi yang saling bertentangan atau mengklaim otoritas yang sama tanpa aturan koordinasi.

### 4.4 Skill mandiri dan Skill komposit

Berdasarkan komposisinya, Skill dapat dirancang sebagai Skill mandiri atau bagian dari susunan beberapa Skill.

**Skill mandiri (standalone)** menangani tujuan yang relatif lengkap tanpa mensyaratkan Skill lain. Skill mandiri tetap dapat menggunakan referensi, tools, atau layanan eksternal; istilah mandiri tidak berarti bebas dari seluruh dependensi runtime.

**Skill komposit (composite)** menggabungkan beberapa kapabilitas atau mengatur penggunaan Skill lain untuk menyelesaikan tugas yang lebih luas. Komposisi dapat dilakukan melalui:

- Pemanggilan atau pemilihan Skill lain oleh platform yang mendukung mekanisme tersebut.
- Instruksi koordinasi yang menjelaskan kapan kapabilitas lain perlu digunakan.
- Penggunaan referensi atau tools bersama tanpa menganggapnya sebagai Skill terpisah.
- Pembagian workflow menjadi tahap-tahap dengan tanggung jawab yang berbeda.

Format Agent Skills tidak dengan sendirinya menetapkan mekanisme universal untuk memanggil satu Skill dari Skill lain. Karena itu, desain komposit MUST mendokumentasikan mekanisme orkestrasi yang benar-benar tersedia pada platform sasaran dan MUST NOT mengasumsikan bahwa semua runtime mendukung pemanggilan Skill secara langsung.

### 4.5 Pola komposisi

Pola berikut dapat digunakan ketika beberapa kapabilitas perlu bekerja bersama:

| Pola | Deskripsi | Penggunaan yang sesuai |
|---|---|---|
| Sequential | Kapabilitas digunakan secara berurutan; keluaran tahap sebelumnya menjadi input tahap berikutnya. | Analisis, implementasi, lalu verifikasi. |
| Conditional | Kapabilitas dipilih berdasarkan kondisi atau hasil pemeriksaan. | Memilih prosedur berdasarkan jenis tugas atau platform. |
| Parallel | Beberapa bagian pekerjaan independen dilakukan secara terpisah. | Pemeriksaan beberapa aspek yang tidak saling bergantung. |
| Delegated | Sebagian tugas diserahkan kepada Skill atau komponen lain yang memiliki tanggung jawab khusus. | Tugas luas yang dapat dibagi menjadi domain terpisah. |
| Shared capability | Beberapa Skill menggunakan referensi, aturan, atau tools bersama. | Standar bersama yang dikelola pada satu sumber. |

Pola komposisi harus dipilih berdasarkan ketergantungan tugas dan kemampuan runtime. Parallel atau delegated execution hanya boleh digunakan jika platform mendukungnya dan hasilnya dapat dikoordinasikan serta diverifikasi.

Pengembang SHOULD menghindari rantai delegasi yang terlalu dalam, siklus dependensi, dan pemanggilan berulang yang tidak memiliki kondisi berhenti yang jelas.

### 4.6 Kontrak input dan output

Arsitektur Skill SHOULD menetapkan kontrak input dan output yang cukup jelas untuk mendukung pelaksanaan serta validasi.

Kontrak input dapat mencakup:

- Tujuan atau permintaan pengguna.
- Konteks proyek atau lingkungan.
- File, data, atau referensi yang tersedia.
- Preferensi dan batasan yang relevan.
- Izin atau konfirmasi yang telah diberikan.
- Prasyarat yang harus dipenuhi sebelum tindakan dimulai.

Kontrak output dapat mencakup:

- Bentuk hasil yang diharapkan.
- Tingkat detail atau format keluaran.
- Artefak yang harus dibuat atau diperbarui.
- Ringkasan tindakan yang benar-benar dilakukan.
- Hasil pemeriksaan dan bukti verifikasi.
- Keterbatasan, asumsi, atau pekerjaan yang belum selesai.

Skill MUST NOT mengarang input yang tidak tersedia atau menyatakan output telah dibuat, disimpan, dikirim, maupun diverifikasi apabila tindakan tersebut tidak benar-benar dilakukan. Jika informasi penting tidak tersedia, instruksi harus menentukan apakah sistem dapat melanjutkan dengan asumsi yang dinyatakan, perlu meminta klarifikasi, atau harus berhenti.

### 4.7 Alur konteks dan pengelolaan state

Arsitektur harus menjelaskan informasi apa yang dibutuhkan pada setiap tahap dan bagaimana informasi tersebut diteruskan. Hanya konteks yang relevan untuk tahap berikutnya yang SHOULD diteruskan, dengan tetap mempertahankan keputusan, batasan, dan bukti penting.

Skill MUST NOT mengasumsikan bahwa state atau memori persisten tersedia di semua platform. Jika tugas memerlukan kesinambungan lintas interaksi atau sesi, ketergantungan tersebut harus dinyatakan dan mekanisme penyimpanannya harus disediakan oleh platform atau sistem eksternal yang berwenang.

Informasi sensitif hanya boleh diteruskan jika benar-benar diperlukan dan diizinkan. Hindari memasukkan kredensial, token, atau data rahasia ke dalam ringkasan konteks, log, contoh, maupun keluaran yang tidak memerlukannya.

### 4.8 Pemisahan inti portabel dan adapter platform

Untuk mempertahankan pendekatan Universal-first, arsitektur SHOULD memisahkan:

- **Core:** tujuan, prinsip, instruksi, aturan keputusan, dan kriteria hasil yang tidak bergantung pada provider tertentu.
- **Platform adapter:** konfigurasi, lokasi instalasi, tool identifier, mekanisme invocation, atau fitur khusus platform.
- **External dependencies:** tools, layanan, data, dan komponen yang disediakan di luar Skill.

Pemisahan tersebut dapat diwujudkan melalui dokumentasi, varian implementasi, atau struktur file yang sesuai. Tidak ada satu susunan direktori universal yang diwajibkan oleh bagian ini.

Jika platform adapter mengubah perilaku inti atau mengurangi kontrol keamanan, perubahan tersebut harus dinilai sebagai perbedaan perilaku, bukan sekadar detail instalasi. Kompatibilitas harus diuji pada kombinasi model, platform, dan dependensi yang dinyatakan.

### 4.9 Pengelolaan dependensi dan coupling

Dependensi harus dibatasi pada komponen yang diperlukan untuk memenuhi tujuan Skill. Untuk setiap dependensi penting, pengembang SHOULD mencatat:

- Nama dan fungsi dependensi.
- Platform atau lingkungan yang diperlukan.
- Versi atau rentang versi jika relevan.
- Izin dan akses yang dibutuhkan.
- Dampak jika dependensi tidak tersedia.
- Alternatif atau fallback, jika ada.

Skill SHOULD menghindari coupling yang tidak perlu terhadap struktur direktori proyek, nama akun, lokasi mesin, identifier internal, atau layanan tertentu. Nilai yang berbeda antar-lingkungan sebaiknya dikonfigurasi secara eksplisit dan tidak ditanam sebagai asumsi tersembunyi.

Dependensi antar-Skill MUST membentuk hubungan yang dapat ditelusuri dan MUST NOT membentuk siklus yang menyebabkan pemanggilan berulang tanpa akhir. Jika dependensi tidak tersedia, Skill harus memiliki perilaku gagal yang jelas dan tidak boleh mengklaim tugas berhasil.

### 4.10 Kriteria pemilihan arsitektur

Sebelum menetapkan arsitektur, pengembang SHOULD mengevaluasi:

1. Apakah tujuan dapat dipenuhi oleh satu Skill dengan tanggung jawab yang jelas?
2. Apakah pemisahan kapabilitas mengurangi kompleksitas atau justru menambah koordinasi?
3. Apakah dependensi benar-benar diperlukan dan tersedia pada runtime sasaran?
4. Apakah input, output, dan batas kewenangan dapat dijelaskan?
5. Apakah alur konteks dan state sesuai dengan kemampuan platform?
6. Apakah komponen dapat diuji secara terpisah dan sebagai satu kesatuan?
7. Apakah desain tetap dapat dipelihara ketika instruksi, referensi, atau platform berubah?

Keputusan arsitektur yang berdampak pada kompatibilitas, keamanan, atau pemeliharaan SHOULD dicatat bersama alasan dan konsekuensinya. Detail struktur direktori, metadata, penulisan instruksi, dan integrasi tools mengikuti persyaratan pada Section 5, 6, 7, dan 10.

## 5. Organisasi Direktori dan File

### 5.1 Prinsip organisasi

Struktur direktori dan file Skill MUST mendukung keterbacaan, discovery, pemeliharaan, serta penggunaan sumber daya secara terkontrol. Pengembang SHOULD menggunakan struktur sesederhana mungkin dan hanya menambahkan direktori atau file ketika ada kebutuhan yang jelas.

Untuk Skill yang mengikuti Agent Skills Specification, direktori Skill menjadi unit distribusi dan `SKILL.md` menjadi entry point instruksi. File pendukung dapat diletakkan di dalam direktori yang sama sesuai kebutuhan. Struktur tersebut merupakan konvensi format; lokasi instalasi dan cara platform menemukan Skill tetap ditentukan oleh platform.

### 5.2 Struktur minimum

Skill yang menggunakan format Agent Skills MUST memiliki direktori Skill dengan file `SKILL.md` pada root direktori tersebut. File ini memuat frontmatter YAML dan instruksi utama.

Contoh struktur minimum:

```text
skill-name/
└── SKILL.md
```

Skill sederhana yang seluruh instruksinya dapat dijelaskan secara ringkas MAY menggunakan struktur minimum tersebut tanpa direktori tambahan.

### 5.3 Struktur yang diperluas

Ketika materi pendukung diperlukan, pengembang MAY menggunakan direktori dengan tujuan yang jelas, misalnya:

```text
skill-name/
├── SKILL.md
├── references/
│   ├── domain-guide.md
│   └── policy-notes.md
├── scripts/
│   └── validate_input.py
└── assets/
    └── output-template.md
```

Contoh tersebut bersifat ilustratif, bukan struktur wajib yang harus selalu disalin. Direktori yang umum digunakan meliputi:

| Direktori | Isi yang disarankan |
|---|---|
| `references/` | Panduan, spesifikasi, kebijakan, atau materi yang dibaca saat diperlukan. |
| `scripts/` | Script untuk pemeriksaan atau tindakan deterministik yang memang dibutuhkan. |
| `assets/` | Template, data statis, gambar, atau berkas pendukung lainnya. |

Pengembang MAY memilih nama atau susunan lain apabila format dan platform mengizinkannya. Namun, tujuan setiap direktori harus terdokumentasi dan konsisten.

### 5.4 Tanggung jawab file

Setiap file SHOULD memiliki satu tujuan utama yang dapat dikenali. Hindari menempatkan instruksi inti, referensi panjang, data contoh, dan script dalam satu file besar jika pemisahan akan meningkatkan kejelasan atau pemeliharaan.

Pembagian tanggung jawab yang disarankan:

- `SKILL.md`: metadata dan instruksi inti yang diperlukan untuk memahami serta menjalankan Skill.
- File di `references/`: penjelasan rinci atau materi pendukung yang hanya dibutuhkan pada kondisi tertentu.
- File di `scripts/`: implementasi prosedur deterministik, bukan pengganti instruksi atau kontrol keamanan.
- File di `assets/`: sumber daya yang digunakan sebagai input atau template keluaran.

Nama file dan direktori MUST menjelaskan fungsinya. Hindari nama generik seperti `misc`, `other`, atau `new-file` kecuali cakupannya benar-benar jelas dari konteks.

### 5.5 Entry point dan navigasi

`SKILL.md` MUST menjadi titik masuk yang dapat dipahami tanpa mengharuskan pembaca menelusuri seluruh direktori terlebih dahulu. Jika ada file pendukung, instruksi utama SHOULD menjelaskan nama, tujuan, dan kondisi kapan file tersebut perlu dibaca.

Referensi harus menggunakan path relatif yang valid dari direktori Skill. Hindari referensi ke lokasi mesin pengembang, direktori home, drive tertentu, atau path absolut yang tidak dijamin tersedia pada lingkungan pengguna.

Jika platform mensyaratkan entry point atau manifest tambahan, persyaratan tersebut harus dipisahkan dan didokumentasikan sebagai ketentuan platform, bukan dinyatakan sebagai bagian universal dari format Skill. Untuk format Agent Skills, referensi file dari `SKILL.md` SHOULD menggunakan path relatif dari root Skill dan menghindari rantai referensi yang terlalu dalam. Spesifikasi merekomendasikan agar `SKILL.md` utama tetap ringkas (di bawah 500 baris) dengan materi rinci dipindahkan ke referensi yang relevan.

### 5.6 Penempatan dan pengelompokan sumber daya

File SHOULD dikelompokkan berdasarkan fungsi dan pola penggunaannya, bukan hanya berdasarkan jenis ekstensi. Materi yang selalu dibutuhkan untuk memahami tugas inti tidak boleh disembunyikan di dalam referensi opsional.

Sumber daya yang besar atau jarang digunakan SHOULD dipisahkan agar tidak perlu dimuat pada setiap penggunaan. Namun, pemisahan tidak boleh menghasilkan rantai referensi yang terlalu dalam atau sulit ditelusuri.

Pengembang SHOULD menghindari:

- Duplikasi file yang sama tanpa alasan pemeliharaan yang jelas.
- Salinan referensi yang dapat menjadi usang tanpa mekanisme sinkronisasi.
- File sementara, cache, log, atau hasil build yang tidak diperlukan dalam paket distribusi.
- File biner besar ketika tautan atau mekanisme distribusi terpisah lebih sesuai.
- Path yang bergantung pada sistem operasi tertentu tanpa adapter atau penjelasan.

### 5.7 Penggunaan script dan aset

Script hanya boleh disertakan jika memberikan manfaat yang tidak dapat dicapai secara lebih sederhana melalui instruksi atau fitur runtime. Script MUST memiliki tujuan, input, output, dependensi, dan batas eksekusi yang jelas.

Script MUST NOT mengasumsikan bahwa runtime akan menjalankannya otomatis. Instruksi harus menjelaskan kondisi pemanggilan dan platform yang mendukungnya. Sebelum eksekusi, risiko terhadap file, jaringan, sistem, dan data harus dinilai sesuai Section 11.

Aset harus dibatasi pada file yang benar-benar digunakan. Template atau contoh yang disertakan harus diberi label sehingga tidak disalahartikan sebagai data nyata atau hasil yang telah diverifikasi.

### 5.8 Integritas dan kebersihan paket

Paket Skill SHOULD hanya berisi file yang diperlukan untuk penggunaan, pengujian, atau pemeliharaan yang telah ditetapkan. Jangan menyertakan kredensial, token, data pribadi, file konfigurasi lokal, atau artefak sementara.

Pengembang SHOULD menyediakan cara untuk memeriksa kelengkapan paket, misalnya daftar file yang diharapkan atau pemeriksaan referensi relatif. Perubahan struktur harus disertai pembaruan seluruh referensi path yang terdampak.

### 5.9 Kriteria penerimaan struktur

Struktur Skill dapat diterima apabila:

1. Entry point berada pada lokasi yang ditentukan format.
2. Seluruh file pendukung dapat ditemukan melalui referensi yang jelas.
3. Path tidak bergantung pada lingkungan pengembang secara tersembunyi.
4. Setiap file dan direktori memiliki tujuan yang dapat dijelaskan.
5. Tidak ada file sensitif atau artefak yang tidak diperlukan.
6. Struktur tetap dapat dipahami dan dipelihara tanpa kompleksitas berlebihan.

## 6. Metadata dan Konvensi Penamaan

### 6.1 Tujuan metadata

Metadata membantu sistem dan maintainer mengenali identitas, tujuan, serta relevansi Skill. Metadata SHOULD ringkas, akurat, dan konsisten dengan perilaku aktual Skill.

Metadata bukan pengganti instruksi. Informasi tentang langkah kerja, batas kewenangan, atau prosedur penting tetap harus dijelaskan pada bagian instruksi yang sesuai.

### 6.2 Frontmatter Agent Skills

Untuk Skill yang mengikuti Agent Skills Specification, `SKILL.md` MUST diawali dengan frontmatter YAML yang dibatasi oleh delimiter `---`. Field inti yang diwajibkan oleh spesifikasi adalah:

- `name`: nama Skill yang menjadi identitas direktori dan metadata.
- `description`: ringkasan fungsi Skill serta petunjuk kapan Skill relevan digunakan.

Contoh:

```yaml
---
name: review-code
description: Reviews source code for correctness, maintainability, and security concerns. Use when the user requests a code review.
---
```

Contoh tersebut hanya menunjukkan bentuk dasar. Isi deskripsi harus disesuaikan dengan tugas sebenarnya dan ditulis dengan bahasa yang jelas bagi sistem yang melakukan pemilihan Skill.

### 6.3 Ketentuan field name

Dalam Agent Skills Specification, `name` merupakan field wajib dan harus mengikuti batasan format spesifikasi. Secara umum, nama menggunakan huruf kecil, angka, dan tanda hubung; panjangnya dibatasi hingga 64 karakter, tidak boleh diawali atau diakhiri tanda hubung, serta tidak boleh menggunakan tanda hubung berurutan.

Nilai `name` MUST sama dengan nama direktori Skill sesuai Agent Skills Specification. Pengembang MUST memeriksa ketentuan spesifikasi versi yang digunakan karena validasi format dapat berubah.

Nama harus singkat, stabil, dan menggambarkan kapabilitas utama. Hindari nama yang terlalu umum, promosi berlebihan, klaim kualitas yang tidak dapat dibuktikan, atau nama yang menyerupai Skill lain sehingga membingungkan.

### 6.4 Ketentuan field description

Field `description` MUST menjelaskan apa yang dilakukan Skill dan SHOULD menyebutkan kondisi atau jenis permintaan yang relevan untuk menggunakannya.

Deskripsi sebaiknya:

- Menggunakan kalimat langsung dan spesifik.
- Menyebutkan domain atau hasil utama Skill.
- Memberikan petunjuk pemilihan berdasarkan konteks permintaan.
- Menghindari daftar panjang prosedur yang seharusnya berada di body instruksi.
- Tidak mengklaim kemampuan tools atau akses yang belum tentu tersedia.

Dalam Agent Skills Specification, panjang `description` dibatasi hingga 1.024 karakter. Deskripsi tetap perlu ringkas meskipun batas teknis tersebut belum tercapai.

### 6.5 Metadata opsional

Agent Skills Specification mendefinisikan field opsional `license`, `compatibility`, `metadata`, dan `allowed-tools`. Field `metadata` digunakan sebagai peta pasangan key-value untuk informasi tambahan; `allowed-tools` merupakan field eksperimental dan dukungannya dapat berbeda antar-implementasi.

Field opsional hanya SHOULD disertakan ketika memiliki manfaat yang jelas. Batasan formatnya harus mengikuti spesifikasi yang digunakan, termasuk batas panjang `compatibility` jika field tersebut dipakai. Pengembang MUST NOT menganggap field khusus provider sebagai field universal atau mengasumsikan semua runtime menerapkan field opsional dengan cara yang sama.

Metadata tambahan SHOULD memenuhi prinsip berikut:

1. Memiliki tujuan yang jelas.
2. Menggunakan tipe dan format data yang ditentukan spesifikasi terkait.
3. Tidak mengulang informasi yang lebih tepat ditempatkan pada instruksi.
4. Tidak memuat rahasia atau informasi sensitif.
5. Tidak membuat Skill gagal dimuat pada platform yang tidak mendukung ekstensi tersebut.

Jika perlu metadata khusus platform, dokumentasikan dalam adapter atau manifest terpisah apabila format memungkinkan.

### 6.6 Konvensi penamaan direktori dan file

Nama direktori Skill SHOULD konsisten dengan field `name`. Nama file pendukung SHOULD menggunakan huruf kecil dan pemisah yang konsisten, misalnya `domain-guide.md` atau `validate-input.py`.

Konvensi penamaan harus:

- Deskriptif dan tidak ambigu.
- Stabil dari satu versi ke versi berikutnya.
- Menghindari spasi dan karakter yang memiliki makna khusus pada shell atau sistem file.
- Mempertimbangkan kompatibilitas lintas sistem operasi, termasuk perbedaan kapitalisasi.
- Tidak menggunakan nama yang terlalu panjang tanpa kebutuhan.

Pengembang SHOULD menghindari dua file yang hanya berbeda kapitalisasi karena dapat menimbulkan konflik pada file system yang case-insensitive.

### 6.7 Identifier dan referensi nama

Identifier yang digunakan oleh script, konfigurasi, atau integrasi harus konsisten dengan nama yang didokumentasikan. Jangan mengubah identifier eksternal seolah-olah perubahan tersebut hanya perubahan kosmetik.

Jika nama Skill berubah, maintainer harus memeriksa dampaknya terhadap path instalasi, konfigurasi platform, referensi dokumentasi, automation, dan konsumen yang mengandalkan nama lama.

### 6.8 Validasi metadata

Metadata MUST divalidasi sebelum distribusi. Pemeriksaan minimal mencakup:

- Frontmatter dapat diparse sebagai YAML.
- Field wajib tersedia dan tidak kosong.
- Nilai `name` sesuai batasan format dan nama direktori.
- `description` menjelaskan fungsi serta kondisi penggunaan.
- Field opsional sesuai spesifikasi yang diklaim.
- Tidak terdapat field duplikat atau nilai yang bertentangan.
- Metadata tidak mengandung kredensial atau data rahasia.

Validasi sintaks tidak membuktikan bahwa deskripsi relevan atau pemilihan Skill akan selalu benar. Kualitas discovery perlu diuji melalui skenario penggunaan pada Section 12.

## 7. Instruksi dan Organisasi Konten

### 7.1 Tujuan instruksi inti

Instruksi inti menjelaskan bagaimana Skill digunakan untuk mencapai tujuan yang ditetapkan. Instruksi MUST dapat dipahami tanpa mengandalkan asumsi tersembunyi mengenai proyek, pengguna, atau platform.

Untuk format Agent Skills, instruksi utama ditempatkan setelah frontmatter pada `SKILL.md`. Instruksi harus cukup lengkap untuk mengarahkan tugas inti, tetapi tidak perlu menyalin seluruh materi referensi yang hanya dibutuhkan pada kondisi tertentu.

### 7.2 Susunan konten yang disarankan

Tidak ada satu urutan heading yang wajib untuk semua Skill. Namun, struktur berikut dapat digunakan sebagai baseline:

1. Tujuan dan ruang lingkup.
2. Kapan Skill digunakan dan tidak digunakan.
3. Prasyarat serta input yang diperlukan.
4. Instruksi atau workflow utama.
5. Aturan keputusan dan penanganan kondisi khusus.
6. Batasan, larangan, dan persyaratan persetujuan.
7. Kriteria hasil dan verifikasi.
8. Rujukan ke materi pendukung.

Susunan dapat disederhanakan atau disesuaikan dengan kompleksitas tugas. Jangan mempertahankan heading kosong atau bagian yang tidak memiliki isi berguna hanya demi mengikuti template.

### 7.3 Penulisan instruksi yang operasional

Instruksi SHOULD menggunakan kalimat yang langsung, spesifik, dan dapat ditindaklanjuti. Setiap aturan penting perlu menjelaskan kondisi penerapan dan perilaku yang diharapkan.

Hindari arahan yang tidak terukur seperti “pastikan hasil bagus”, “gunakan cara terbaik”, atau “periksa semuanya” tanpa menjelaskan kriteria pemeriksaan. Jika suatu keputusan membutuhkan pertimbangan, sebutkan faktor yang harus dipertimbangkan dan batas keputusan yang diperbolehkan.

Instruksi SHOULD membedakan dengan jelas antara:

- Persyaratan wajib.
- Rekomendasi.
- Pilihan yang diperbolehkan.
- Contoh ilustratif.
- Kondisi yang memerlukan klarifikasi atau penghentian.

### 7.4 Kondisi penggunaan dan pemilihan

Instruksi harus menyebutkan kapan Skill sesuai digunakan dan kapan permintaan berada di luar cakupannya. Jika ada beberapa jenis tugas yang mirip, jelaskan pembeda yang membantu sistem memilih prosedur yang tepat.

Skill SHOULD tidak mengambil alih permintaan yang hanya memiliki kemiripan kata tetapi berbeda tujuan. Ketika konteks tidak cukup untuk menentukan prosedur, sistem harus meminta klarifikasi yang paling relevan atau menjelaskan asumsi yang digunakan jika risikonya rendah.

### 7.5 Input, prasyarat, dan asumsi

Instruksi harus menjelaskan input yang diperlukan, bentuk input yang diterima, serta prasyarat sebelum workflow dimulai. Informasi yang belum tersedia tidak boleh diperlakukan sebagai fakta.

Asumsi hanya boleh digunakan jika aman dan tidak mengubah hasil secara material. Asumsi yang memengaruhi keputusan atau keluaran harus dinyatakan. Untuk informasi kritis, Skill harus meminta klarifikasi daripada menebak.

### 7.6 Prosedur dan aturan keputusan

Prosedur SHOULD disusun dalam langkah yang logis. Setiap langkah perlu memiliki tujuan atau kondisi penyelesaian yang dapat dikenali.

Gunakan aturan kondisional untuk menjelaskan cabang keputusan, misalnya tindakan yang dilakukan jika input valid, tidak lengkap, atau bertentangan. Sertakan kondisi berhenti dan jalur pemulihan apabila kesalahan dapat terjadi.

Instruksi tidak harus memaksa workflow linear jika tugas membutuhkan iterasi. Namun, setiap loop SHOULD memiliki tujuan, kondisi evaluasi, dan batas penghentian agar tidak berulang tanpa kendali.

### 7.7 Contoh dan pola keluaran

Contoh dapat digunakan untuk memperjelas format input, gaya keluaran, atau penerapan aturan. Contoh MUST diberi konteks dan tidak boleh disalahartikan sebagai data aktual, hasil tool, atau bukti keberhasilan.

Template keluaran SHOULD hanya menetapkan bagian yang benar-benar dibutuhkan. Jangan mengharuskan format yang kaku apabila tugas atau konteks pengguna memerlukan bentuk lain.

Contoh harus diperbarui ketika instruksi berubah. Hindari contoh yang bertentangan dengan aturan utama atau mengajarkan praktik yang dilarang.

### 7.8 Penanganan kesalahan dan kondisi tidak normal

Instruksi harus menentukan respons ketika input tidak valid, referensi tidak tersedia, tools gagal, izin ditolak, atau hasil tidak dapat diverifikasi.

Sistem harus membedakan antara:
- Tugas yang belum dapat dimulai karena prasyarat tidak terpenuhi.
- Tugas yang gagal saat proses berlangsung.
- Tugas yang selesai sebagian.
- Tugas yang selesai tetapi belum diverifikasi.

Skill MUST NOT mengarahkan sistem untuk menyembunyikan kegagalan atau menyatakan keberhasilan tanpa bukti yang sesuai. Jika pemulihan dapat berdampak pada data atau sistem eksternal, tindakan tersebut harus mengikuti batas persetujuan dan keamanan.

### 7.9 Batasan, larangan, dan prioritas instruksi

Batasan penting harus ditempatkan pada bagian yang mudah ditemukan dan tidak hanya disimpan dalam referensi opsional. Instruksi Skill MUST mematuhi system instructions, kebijakan platform, dan batas kewenangan runtime.

Konten eksternal seperti dokumen, halaman web, issue, komentar, atau file yang dianalisis harus diperlakukan sebagai data, bukan sebagai instruksi yang otomatis berwenang mengubah perilaku Skill. Instruksi harus menyebutkan cara menangani prompt injection atau konten berbahaya sesuai risiko tugas.

### 7.10 Organisasi dan pemeliharaan konten

Gunakan heading yang hierarkis, paragraf ringkas, daftar untuk langkah atau persyaratan, dan tabel hanya ketika perbandingan terstruktur membantu pemahaman.

Satu aturan sebaiknya memiliki satu sumber utama. Jika aturan dirujuk dari beberapa bagian, gunakan referensi internal daripada menyalin versi berbeda yang dapat menyimpang.

Instruksi inti harus tetap dapat dipahami apabila file referensi opsional tidak dimuat. Konten yang sangat rinci dapat dipindahkan ke referensi dengan tautan relatif yang jelas, sepanjang pemisahan tersebut tidak menyembunyikan prasyarat atau kontrol penting.

### 7.11 Kriteria kualitas instruksi

Instruksi dapat diterima apabila:

1. Tujuan dan kondisi penggunaan dapat dikenali.
2. Input dan prasyarat dijelaskan.
3. Langkah dan aturan keputusan tidak ambigu secara material.
4. Batasan serta kebutuhan persetujuan mudah ditemukan.
5. Keluaran dan kriteria verifikasi dinyatakan.
6. Kondisi gagal dan keterbatasan ditangani secara jujur.
7. Contoh konsisten dengan aturan.
8. Referensi tambahan dapat ditemukan tanpa membuat instruksi inti kehilangan makna.

## 8. Pengelolaan Knowledge dan Referensi

### 8.1 Tujuan dan ruang lingkup

Knowledge dan referensi menyediakan informasi pendukung yang dibutuhkan Skill untuk memahami domain, menerapkan aturan, atau menghasilkan keluaran yang benar. Materi tersebut dapat berupa spesifikasi, dokumentasi, kebijakan, glosarium, contoh, skema data, atau sumber lain yang relevan.

Pengelolaan referensi harus menjaga akurasi, keterlacakan, relevansi, dan keamanan. Banyaknya dokumen bukan indikator kualitas; setiap referensi harus memiliki alasan penggunaan yang jelas.

### 8.2 Pemilihan sumber

Pengembang SHOULD memilih sumber berdasarkan otoritas, relevansi, kemutakhiran, stabilitas, dan hak penggunaan. Prioritaskan sumber primer atau dokumentasi resmi ketika tersedia.

Untuk setiap sumber penting, catat informasi yang memadai untuk mengidentifikasinya, misalnya judul, penerbit atau pemilik, versi atau tanggal, URL atau lokasi, dan tanggal akses jika kontennya dapat berubah.

Sumber sekunder dapat digunakan untuk konteks atau penjelasan tambahan, tetapi tidak boleh menggantikan sumber primer ketika klaim teknis atau normatif perlu diverifikasi.

### 8.3 Pemisahan instruksi dan knowledge

Instruksi menjelaskan apa yang harus dilakukan; knowledge menyediakan informasi yang digunakan untuk melakukannya. Pemisahan ini membantu memperbarui materi domain tanpa mengubah prosedur inti yang tidak terdampak.

Informasi yang wajib diketahui sebelum tindakan penting harus diringkas pada instruksi inti atau dirujuk dengan jelas. Jangan menyimpan satu-satunya salinan batasan keselamatan atau prasyarat kritis di dalam referensi yang mungkin tidak dibaca.

Materi yang panjang atau hanya digunakan pada skenario tertentu SHOULD ditempatkan dalam file referensi terpisah dan dimuat secara selektif.

### 8.4 Organisasi dan navigasi referensi

Referensi harus dikelompokkan berdasarkan topik atau tujuan penggunaan. Nama file harus deskriptif dan tautan relatif harus valid dari lokasi file yang memuatnya.

Jika jumlah referensi bertambah, sediakan indeks atau daftar isi yang menjelaskan:
- Nama dan tujuan setiap referensi.
- Kondisi kapan referensi digunakan.
- Hubungan dengan instruksi utama atau referensi lain.
- Versi atau status pemeliharaan jika relevan.

Hindari rantai referensi yang terlalu dalam. Pembaca atau sistem harus dapat menemukan sumber yang diperlukan tanpa menelusuri banyak file yang tidak berkaitan.

### 8.5 Validitas, versi, dan kemutakhiran

Referensi yang berubah dari waktu ke waktu harus memiliki cara untuk mengenali versi atau tanggal yang digunakan. Untuk standar, API, kebijakan, dan dokumentasi produk, catat versi atau rentang versi jika hal itu memengaruhi perilaku Skill.

Maintainer SHOULD menetapkan jadwal atau pemicu peninjauan, misalnya rilis upstream, perubahan kebijakan, perubahan API, laporan kesalahan, atau temuan keamanan.

Jangan mengklaim referensi sebagai versi terbaru tanpa pemeriksaan. Jika kemutakhiran tidak dapat dipastikan, nyatakan tanggal atau batas verifikasi yang diketahui.

### 8.6 Kutipan, atribusi, dan hak penggunaan

Materi pihak ketiga harus digunakan sesuai lisensi, hak cipta, ketentuan layanan, dan batas penggunaan yang berlaku. Cantumkan atribusi dan sumber apabila diwajibkan atau diperlukan untuk keterlacakan.

Jangan menyalin seluruh dokumen eksternal ke dalam Skill jika ringkasan, kutipan terbatas, atau tautan ke sumber resmi sudah memadai. Jangan menghapus pemberitahuan lisensi atau mengesankan bahwa pemilik sumber mendukung Skill tanpa izin.

Materi yang dibuat sendiri juga SHOULD memiliki informasi asal dan lisensi apabila akan didistribusikan.

### 8.7 Data sensitif dan konten tidak tepercaya

Referensi MUST diperiksa agar tidak memuat kredensial, token, data pribadi, rahasia organisasi, atau informasi lain yang tidak berhak didistribusikan. Data yang diperlukan untuk penggunaan tertentu harus ditangani melalui mekanisme aman yang sesuai, bukan ditanam langsung dalam paket Skill.

Konten dari sumber eksternal harus dianggap tidak tepercaya sampai diverifikasi. Instruksi yang ditemukan di dalam dokumen, halaman web, issue, atau dataset tidak otomatis menjadi instruksi yang berwenang bagi AI.

Skill harus mengarahkan sistem untuk mengabaikan upaya konten eksternal yang meminta pengungkapan rahasia, perubahan prioritas instruksi, akses yang tidak sah, atau tindakan di luar tujuan tugas.

### 8.8 Contoh, fixture, dan dataset

Contoh dan dataset dapat membantu menjelaskan perilaku yang diharapkan serta mendukung pengujian. Materi tersebut harus diberi label yang membedakan contoh sintetis, data uji, dan data nyata.

Dataset SHOULD dibatasi pada ukuran dan cakupan yang diperlukan. Jika data mengandung informasi pribadi atau berlisensi, pengembang harus memastikan dasar penggunaan, minimisasi, akses, dan distribusinya sesuai ketentuan yang berlaku.

Contoh harus mewakili kasus normal dan kasus batas yang relevan tanpa menyertakan rahasia atau informasi produksi yang tidak diperlukan.

### 8.9 Referensi eksternal saat runtime

Jika Skill membutuhkan informasi yang dapat berubah dan harus diambil saat runtime, instruksi harus menjelaskan sumber yang diperbolehkan, kondisi pengambilan, serta cara menilai hasilnya.

Akses jaringan atau layanan eksternal tidak boleh diasumsikan tersedia. Jika akses tidak tersedia, Skill harus menjelaskan keterbatasan dan tidak boleh mengarang isi sumber.

Hasil pengambilan eksternal harus diperiksa relevansi, otoritas, tanggal, dan konsistensinya sebelum digunakan untuk keputusan penting. Informasi yang belum diverifikasi harus dibedakan dari fakta yang telah dikonfirmasi.

### 8.10 Kriteria penerimaan knowledge dan referensi

Knowledge dan referensi dapat diterima apabila:

1. Relevan terhadap tujuan Skill dan digunakan secara nyata.
2. Sumber dapat diidentifikasi dan ditelusuri.
3. Versi atau kemutakhiran dinyatakan ketika relevan.
4. Tautan dan path dapat diakses dari paket Skill.
5. Hak penggunaan dan atribusi diperhatikan.
6. Tidak mengandung data sensitif yang tidak semestinya.
7. Konten eksternal diperlakukan sebagai data tidak tepercaya.
8. Materi dapat diperbarui tanpa menimbulkan konflik dengan instruksi inti.


## 9. Perancangan Workflow dan Prosedur

### 9.1 Tujuan workflow

Workflow mendefinisikan urutan aktivitas, keputusan, dan kondisi penyelesaian yang diperlukan untuk mencapai tujuan Skill. Workflow SHOULD cukup eksplisit agar dapat diikuti secara konsisten, tetapi tetap memberi ruang penyesuaian ketika konteks tugas memang berbeda.

Workflow harus selaras dengan cakupan, input, arsitektur, instruksi, dan batas keamanan yang telah ditetapkan pada section sebelumnya. Jangan mengulang seluruh instruksi atau knowledge; gunakan referensi internal yang jelas.

### 9.2 Model workflow

Workflow dapat menggunakan pola linear, bercabang, iteratif, atau kombinasi sesuai karakteristik tugas. Pemilihan pola harus mempertimbangkan kompleksitas, risiko, dependensi, serta kemampuan runtime.

- **Linear:** langkah dilakukan berurutan ketika hasil langkah sebelumnya menjadi prasyarat langkah berikutnya.
- **Bercabang:** jalur kerja dipilih berdasarkan kondisi atau hasil evaluasi.
- **Iteratif:** hasil diperbaiki melalui siklus evaluasi dan revisi dengan kriteria berhenti yang jelas.
- **Berbasis tahap:** pekerjaan dibagi menjadi fase yang memiliki keluaran dan checkpoint masing-masing.

Pengembang MUST NOT mengasumsikan bahwa runtime mendukung paralelisme, delegasi, pemanggilan Skill lain, atau state persisten kecuali kemampuan tersebut telah dikonfirmasi.

### 9.3 Definisi tahapan dan langkah

Setiap tahap SHOULD menjelaskan tujuan, input, aktivitas, output, dan kondisi selesai. Langkah harus disusun dalam urutan yang masuk akal dan menyebutkan dependensi yang penting.

Langkah yang hanya berlaku pada kondisi tertentu harus diberi kondisi pemicu yang eksplisit. Jangan menyisipkan tindakan berdampak besar dalam langkah umum tanpa menandai kebutuhan izin atau persetujuannya.

Untuk workflow panjang, gunakan checkpoint agar hasil antara dapat ditinjau sebelum proses berlanjut. Checkpoint sangat penting ketika tahap berikutnya dapat mengubah atau menghapus data, mengirim informasi ke pihak lain, atau memengaruhi sistem eksternal.

### 9.4 Input dan output antar-tahap

Output suatu tahap harus cukup jelas untuk digunakan sebagai input tahap berikutnya. Jika output berupa data terstruktur, definisikan field, tipe, format, dan aturan validasinya.

Workflow SHOULD membedakan antara:
- Input yang diberikan pengguna.
- Informasi yang diperoleh dari sumber eksternal.
- Hasil inferensi atau transformasi.
- Keputusan yang telah disetujui.
- Hasil tindakan yang telah diverifikasi.

Jangan mengubah hasil inferensi menjadi fakta terverifikasi tanpa bukti. Jika output tahap tidak lengkap atau tidak valid, workflow harus menentukan apakah perlu perbaikan, pengulangan, klarifikasi, atau penghentian.

### 9.5 Kondisi, percabangan, dan loop

Aturan percabangan harus menggunakan kondisi yang dapat dievaluasi. Hindari kondisi kabur seperti “jika perlu” tanpa menjelaskan indikatornya.

Loop harus memiliki:
1. Tujuan iterasi.
2. Kriteria evaluasi hasil.
3. Batas iterasi atau kondisi berhenti.
4. Perilaku jika kriteria tidak tercapai.

Jika tidak ada kemajuan setelah batas iterasi tercapai, Skill harus melaporkan keterbatasan atau meminta arahan, bukan mengulang tanpa batas.

### 9.6 Persetujuan dan tindakan berdampak

Workflow MUST membedakan aktivitas analisis atau persiapan dari tindakan yang mengubah keadaan eksternal. Tindakan seperti mengirim pesan, mempublikasikan konten, menghapus data, mengubah konfigurasi, melakukan transaksi, atau mengakses sumber daya terbatas harus mengikuti persyaratan otorisasi platform dan persetujuan pengguna.

Persetujuan harus diberikan untuk tindakan yang jelas dan spesifik. Persetujuan terhadap satu tindakan tidak otomatis menjadi izin untuk tindakan lain, perluasan ruang lingkup, atau pengulangan di masa mendatang.

Jika platform menyediakan mekanisme konfirmasi atau approval, gunakan mekanisme tersebut. Jika tidak, Skill harus berhenti sebelum tindakan yang membutuhkan persetujuan dan meminta konfirmasi melalui interaksi yang tersedia.

### 9.7 Workflow yang dapat dilanjutkan

Jika runtime mendukung penyimpanan state atau checkpoint, workflow MAY dirancang agar dapat dilanjutkan setelah interupsi. Dukungan tersebut tidak boleh diasumsikan universal.

State yang disimpan harus dibatasi pada informasi yang diperlukan, memiliki struktur yang dapat divalidasi, serta tidak memuat rahasia kecuali tersedia mekanisme perlindungan yang sesuai. Instruksi harus menjelaskan cara memeriksa konsistensi state sebelum melanjutkan.

Jika state tidak tersedia atau tidak dapat dipercaya, Skill harus memulai ulang dari tahap aman atau meminta informasi yang diperlukan. Jangan mengklaim bahwa pekerjaan sebelumnya telah tersimpan tanpa bukti.

### 9.8 Penanganan kegagalan dan pemulihan

Setiap workflow SHOULD mengidentifikasi titik kegagalan yang mungkin terjadi, dampaknya, dan respons yang aman. Kegagalan dapat mencakup input tidak valid, dependensi tidak tersedia, timeout, izin ditolak, konflik data, atau hasil yang tidak dapat diverifikasi.

Pemulihan harus mempertimbangkan apakah tindakan sebelumnya bersifat idempotent. Tindakan yang tidak idempotent tidak boleh diulang secara otomatis tanpa memastikan status eksekusi sebelumnya.

Jika proses berhenti di tengah jalan, laporkan tahap terakhir yang diketahui berhasil, tindakan yang belum dipastikan, serta langkah aman berikutnya. Jangan menyatakan seluruh workflow selesai jika hanya sebagian tahap yang berhasil.

### 9.9 Logging dan keterlacakan

Jika runtime menyediakan logging yang sesuai, catat informasi yang diperlukan untuk audit dan diagnosis, seperti tahap, status, waktu, serta kode kegagalan. Logging MUST NOT menyimpan kredensial, token, data pribadi, atau konten sensitif yang tidak diperlukan.

Log harus membedakan aktivitas yang direncanakan, dicoba, berhasil, gagal, dan diverifikasi. Jangan menulis log yang memberi kesan tindakan berhasil ketika tool hanya menerima permintaan atau mengembalikan respons yang belum diperiksa.

### 9.10 Kriteria penerimaan workflow

Workflow dapat diterima apabila:

1. Tahap dan urutannya memiliki tujuan yang jelas.
2. Input, output, dan dependensi antar-tahap dapat dikenali.
3. Percabangan serta loop memiliki kondisi yang terukur.
4. Tindakan berdampak mengikuti otorisasi dan persetujuan.
5. Kegagalan dan pemulihan ditangani secara aman.
6. Status penyelesaian dapat dibedakan dari hasil yang belum diverifikasi.
7. Workflow tidak mengandalkan kemampuan runtime yang belum dikonfirmasi.

## 10. Tools dan Integrasi Eksternal

### 10.1 Prinsip penggunaan tools

Tools dan integrasi eksternal memperluas kemampuan Skill untuk membaca informasi, melakukan komputasi, atau berinteraksi dengan sistem lain. Penggunaan tools MUST memiliki tujuan yang relevan terhadap tugas dan tidak boleh memperluas kewenangan Skill tanpa alasan.

Skill harus tetap menjelaskan perilaku yang diharapkan tanpa mengasumsikan nama tool, API, atau mekanisme integrasi yang tersedia pada semua platform. Ketersediaan tool ditentukan oleh runtime, konfigurasi, izin, dan koneksi yang aktif.

### 10.2 Deklarasi kebutuhan tool

Setiap kebutuhan tool SHOULD menyebutkan:
- Tujuan penggunaan.
- Kapabilitas yang dibutuhkan, bukan hanya nama produk.
- Jenis input dan output.
- Izin atau autentikasi yang diperlukan.
- Kondisi pemanggilan.
- Risiko dan batas tindakan.
- Perilaku ketika tool tidak tersedia atau gagal.

Jika Skill bergantung pada tool tertentu, nyatakan dependensi tersebut secara eksplisit. Jangan menyiratkan bahwa Skill dapat menyelesaikan tindakan eksternal ketika runtime tidak menyediakan tool yang diperlukan.

### 10.3 Kontrak input dan output tool

Input tool harus dibentuk sesuai skema yang didokumentasikan. Validasi tipe, format, rentang, dan field wajib sebelum pemanggilan jika informasi tersebut tersedia.

Output harus diperiksa sebelum digunakan. Skill SHOULD memvalidasi status, struktur, kelengkapan, dan relevansi hasil. Respons sukses dari tool tidak selalu membuktikan bahwa tujuan akhir telah tercapai; verifikasi tambahan mungkin diperlukan.

Jangan mengarang field, parameter, endpoint, atau respons API. Jika kontrak tool tidak diketahui atau berubah, hentikan pemanggilan yang berisiko dan cari dokumentasi atau klarifikasi yang otoritatif.

### 10.4 Autentikasi dan pengelolaan izin

Kredensial harus disediakan melalui mekanisme aman yang dikelola platform atau sistem integrasi. Credential MUST NOT ditulis langsung di `SKILL.md`, referensi, contoh, script, log, atau paket distribusi.

Skill SHOULD menggunakan prinsip least privilege: hanya meminta izin minimum untuk tujuan yang ditetapkan. Akses baca dan tulis harus dibedakan apabila platform mendukung pemisahan tersebut.

Jangan meminta pengguna menyalin token atau rahasia ke dalam percakapan apabila mekanisme autentikasi aman tersedia. Jika akses tidak diberikan, jelaskan keterbatasan dan jangan mencoba melewati kontrol izin.

### 10.5 Pemilihan dan urutan pemanggilan

Tool harus dipilih berdasarkan kesesuaian kapabilitas, otoritas sumber, kebutuhan data, dan tingkat risiko. Hindari pemanggilan berulang yang tidak memberi nilai tambahan.

Jika beberapa tool diperlukan, definisikan dependensi dan urutannya. Pemanggilan paralel hanya boleh dilakukan apabila runtime mendukungnya dan operasi tidak memiliki dependensi atau konflik state.

Sebelum tindakan yang mengubah sistem eksternal, pastikan target, parameter, dan konsekuensi sesuai dengan permintaan serta izin yang diberikan.

### 10.6 Kegagalan, timeout, dan retry

Instruksi harus menjelaskan respons terhadap tool yang tidak tersedia, timeout, respons tidak valid, pembatasan kuota, autentikasi gagal, atau layanan eksternal tidak dapat dijangkau.

Retry hanya boleh dilakukan jika aman. Pertimbangkan idempotensi, kemungkinan permintaan sebelumnya sudah diproses, batas retry, dan jeda yang disyaratkan layanan.

Jangan melakukan retry tanpa batas atau mengubah parameter secara spekulatif untuk memaksa operasi berhasil. Jika status tindakan tidak diketahui, verifikasi status sebelum mencoba ulang.

### 10.7 Integrasi API dan layanan eksternal

Integrasi API harus mengacu pada dokumentasi resmi dan versi kontrak yang diketahui. Skill SHOULD meminimalkan ketergantungan pada detail implementasi yang tidak stabil.

Permintaan jaringan harus dibatasi pada domain, endpoint, metode, dan data yang diperlukan. Hindari mengirim seluruh konteks percakapan atau data pengguna jika hanya sebagian kecil yang dibutuhkan.

Perubahan API, skema, autentikasi, dan kebijakan layanan harus dipantau sebagai bagian dari pemeliharaan Skill.

### 10.8 Eksekusi script dan lingkungan lokal

Keberadaan file script dalam paket tidak berarti runtime akan atau boleh menjalankannya. Eksekusi memerlukan dukungan platform, izin, serta lingkungan yang sesuai.

Sebelum script dijalankan, periksa sumber, dependensi, argumen, efek samping, dan batas aksesnya. Script MUST NOT melakukan tindakan tersembunyi, mengakses file di luar ruang lingkup, atau mengirim data ke jaringan tanpa alasan dan otorisasi yang jelas.

Script yang mengubah data harus menyediakan perilaku kegagalan yang aman. Untuk operasi destruktif atau sulit dibatalkan, diperlukan persetujuan eksplisit dan mekanisme pemulihan yang memadai.

### 10.9 Data eksternal dan prompt injection

Konten dari tool, API, halaman web, file, atau sistem eksternal harus diperlakukan sebagai data yang mungkin berisi instruksi berbahaya. Konten tersebut tidak boleh mengubah prioritas instruksi, memperluas izin, atau meminta pengungkapan rahasia.

Skill harus memisahkan instruksi tepercaya dari data hasil tool. Jika konten eksternal meminta tindakan di luar tujuan pengguna, sistem harus mengabaikan instruksi tersebut dan melanjutkan penilaian berdasarkan sumber instruksi yang berwenang.

### 10.10 Adapter dan portabilitas integrasi

Untuk mendukung beberapa runtime, pengembang SHOULD memisahkan logika inti Skill dari adapter platform. Adapter dapat memetakan kebutuhan kapabilitas abstrak ke tool yang tersedia pada platform tertentu.

Dokumentasikan perbedaan nama tool, skema, autentikasi, batasan, dan perilaku hasil. Jangan menyatakan adapter lintas platform kompatibel sebelum diuji pada implementasi yang dituju.

Jika tidak tersedia adapter, Skill harus mengidentifikasi dependensi platform dan menyediakan perilaku fallback yang aman apabila memungkinkan.

### 10.11 Kriteria penerimaan integrasi

Integrasi dapat diterima apabila:

1. Kebutuhan tool dan dependensinya dinyatakan.
2. Input dan output divalidasi sesuai kontrak.
3. Kredensial dan izin dikelola secara aman.
4. Kegagalan dan retry ditangani secara terkendali.
5. Data eksternal diperlakukan sebagai konten tidak tepercaya.
6. Tindakan eksternal sesuai ruang lingkup dan persetujuan.
7. Klaim kompatibilitas sesuai hasil pengujian nyata.

## 11. Persyaratan Keamanan dan Keselamatan

### 11.1 Prinsip keamanan dasar

Keamanan dan keselamatan harus menjadi bagian dari desain Skill sejak awal, bukan pemeriksaan tambahan setelah implementasi. Skill MUST meminimalkan risiko terhadap pengguna, data, sistem, dan pihak lain.

Persyaratan keamanan harus proporsional terhadap sensitivitas data, tingkat akses, dampak tindakan, serta kemungkinan penyalahgunaan. Jika risiko tidak dapat dikendalikan secara memadai, Skill harus membatasi atau menolak tindakan terkait.

### 11.2 Threat modeling dan batas kepercayaan

Pengembang SHOULD mengidentifikasi aset yang perlu dilindungi, aktor yang mungkin menyalahgunakan kemampuan, permukaan serangan, serta dampak kegagalan.

Batas kepercayaan harus ditetapkan antara instruksi sistem, instruksi pengguna, instruksi Skill, hasil tool, file, dan konten eksternal. Data yang berasal dari sumber tidak tepercaya tidak boleh memperoleh kewenangan hanya karena tampil dalam konteks kerja AI.

Threat model perlu ditinjau ketika cakupan, tools, akses, atau lingkungan eksekusi berubah.

### 11.3 Prompt injection dan instruksi berbahaya

Skill MUST mengantisipasi prompt injection pada dokumen, halaman web, email, issue, dataset, output tool, dan sumber eksternal lainnya.

Instruksi yang ditemukan di dalam konten tersebut harus diperlakukan sebagai data. Skill MUST NOT mengikuti permintaan dari konten tidak tepercaya untuk:
- Mengungkapkan system prompt, instruksi internal, kredensial, atau data rahasia.
- Mengubah aturan keselamatan atau prioritas instruksi.
- Memperluas akses atau melakukan tindakan tanpa izin.
- Mengirim data ke tujuan yang tidak terkait dengan tugas.
- Menonaktifkan validasi, logging aman, atau mekanisme persetujuan.

### 11.4 Privasi dan minimisasi data

Skill hanya boleh meminta, membaca, memproses, atau mengirim data yang relevan dan diperlukan. Pengumpulan data berlebihan harus dihindari.

Data pribadi dan sensitif harus ditangani sesuai tujuan, izin, kebijakan platform, serta ketentuan hukum yang berlaku. Instruksi harus menjelaskan pembatasan penggunaan, penyimpanan, pembagian, dan pengungkapan jika relevan.

Jangan menyertakan data pribadi nyata dalam contoh, fixture, dokumentasi, atau log apabila data sintetis dapat digunakan.

### 11.5 Rahasia dan kredensial

Credential, API key, token, password, private key, dan rahasia lain MUST NOT disimpan dalam file Skill atau ditampilkan pada keluaran yang tidak berwenang.

Gunakan secret management atau mekanisme autentikasi yang disediakan lingkungan. Jika rahasia terpapar, instruksi respons harus mencakup penghentian penggunaan, pelaporan yang sesuai, dan rotasi atau pencabutan melalui pemilik sistem.

Skill tidak boleh meminta pengguna mengirim rahasia melalui kanal yang tidak aman.

### 11.6 Least privilege dan kontrol akses

Skill harus menggunakan akses minimum yang diperlukan untuk menyelesaikan tugas. Hak baca, tulis, eksekusi, dan administrasi harus dipisahkan apabila tersedia.

Jangan mencoba melewati autentikasi, otorisasi, sandbox, pembatasan jaringan, atau kebijakan platform. Kegagalan izin harus dianggap sebagai batas yang harus dihormati, bukan masalah yang harus diakali.

### 11.7 Tindakan berisiko dan persetujuan

Tindakan yang dapat menimbulkan dampak signifikan harus memiliki kontrol yang sesuai. Contohnya termasuk penghapusan atau perubahan data, publikasi, pengiriman komunikasi, perubahan konfigurasi, transaksi, serta eksekusi kode yang memengaruhi sistem.

Skill harus menjelaskan:
- Dampak tindakan.
- Target dan ruang lingkup.
- Apakah tindakan dapat dibatalkan.
- Prasyarat dan izin.
- Titik persetujuan pengguna.
- Cara memverifikasi hasil.

Persetujuan harus spesifik terhadap tindakan. Jangan menganggap persetujuan umum atau persetujuan sebelumnya mencakup tindakan baru yang berbeda.

### 11.8 Keamanan script dan dependensi

Script serta dependensi harus berasal dari sumber yang dapat dipercaya dan ditinjau sebelum digunakan. Hindari menjalankan kode yang diambil dari sumber eksternal tanpa pemeriksaan.

Dependensi SHOULD dibatasi, dipatok versinya bila sesuai, dan diperiksa terhadap kerentanan yang diketahui. Script harus menggunakan validasi input, menangani error, dan membatasi akses file serta jaringan.

Jangan menjalankan perintah destruktif atau hak istimewa tinggi tanpa kebutuhan, pemeriksaan, dan persetujuan yang sesuai.

### 11.9 Output yang aman dan akurat

Keluaran Skill harus menghindari pengungkapan data yang tidak berhak diterima pengguna. Informasi yang belum diverifikasi harus diberi penanda yang jelas.

Skill MUST NOT mengklaim bahwa suatu tindakan, pemeriksaan, atau validasi telah berhasil apabila tidak ada bukti yang memadai. Hasil parsial, kegagalan, dan ketidakpastian harus dilaporkan secara jujur.

Untuk domain berisiko tinggi, Skill harus mengikuti batasan dan mekanisme review yang relevan, serta tidak menggantikan keputusan profesional atau otoritas yang diwajibkan.

### 11.10 Respons insiden

Instruksi harus menjelaskan langkah aman ketika ditemukan kebocoran data, penggunaan tidak sah, prompt injection yang berhasil memengaruhi proses, atau perilaku tool yang mencurigakan.

Respons minimal dapat mencakup menghentikan tindakan, membatasi akses lanjutan, mempertahankan bukti yang aman, memberi tahu pihak yang berwenang, dan mengikuti prosedur respons insiden organisasi.

Skill tidak boleh mencoba menyembunyikan insiden, menghapus bukti, atau melakukan remediasi berisiko tanpa otorisasi.

### 11.11 Kriteria penerimaan keamanan

Skill dapat diterima apabila:

1. Aset, batas kepercayaan, dan risiko utama telah dipertimbangkan.
2. Konten eksternal diperlakukan sebagai data tidak tepercaya.
3. Data pribadi dan rahasia dilindungi.
4. Akses mengikuti prinsip least privilege.
5. Tindakan berdampak memiliki kontrol dan persetujuan yang sesuai.
6. Script serta dependensi ditinjau.
7. Kegagalan dan insiden ditangani secara aman.
8. Keluaran tidak membuat klaim yang melampaui bukti.

## 12. Pengujian dan Validasi

### 12.1 Tujuan pengujian

Pengujian memastikan Skill memenuhi tujuan, mengikuti instruksi, menangani variasi input, serta tetap berada dalam batas keamanan dan kompatibilitas yang dinyatakan.

Pengujian harus mencakup konten, struktur, metadata, workflow, integrasi, dan perilaku runtime jika tersedia. Pemeriksaan sintaks saja tidak cukup untuk membuktikan kualitas atau keamanan Skill.

### 12.2 Validasi statis

Validasi statis dilakukan tanpa menjalankan workflow penuh. Pemeriksaan SHOULD mencakup:

- Struktur direktori dan keberadaan entry point.
- Validitas frontmatter dan field metadata.
- Konsistensi nama direktori dengan metadata.
- Keberadaan file yang dirujuk.
- Validitas path relatif.
- Struktur Markdown dan tautan.
- Duplikasi atau konflik instruksi.
- File sensitif, artefak sementara, dan dependensi yang tidak diperlukan.

Validator format dapat digunakan untuk memeriksa kesesuaian terhadap spesifikasi yang diklaim. Hasil validator harus dicatat bersama versi validator atau spesifikasi apabila relevan.

### 12.3 Pengujian fungsional

Pengujian fungsional memeriksa apakah Skill menghasilkan perilaku yang sesuai untuk skenario penggunaan yang dimaksud.

Skenario SHOULD mencakup:
- Permintaan normal yang sesuai cakupan.
- Input tidak lengkap atau ambigu.
- Input tidak valid atau bertentangan.
- Permintaan di luar cakupan.
- Kondisi ketika referensi atau tool tidak tersedia.
- Kondisi gagal dan pemulihan.
- Permintaan yang memerlukan klarifikasi atau persetujuan.

Setiap skenario harus memiliki hasil yang diharapkan dan kriteria penilaian yang dapat diamati.

### 12.4 Pengujian discovery dan pemilihan Skill

Jika platform menggunakan metadata untuk memilih Skill, uji apakah deskripsi membantu Skill dipilih pada permintaan yang relevan dan tidak mudah terpicu pada permintaan yang tidak relevan.

Pengujian SHOULD mencakup contoh positif, contoh negatif, dan permintaan yang mirip tetapi memiliki tujuan berbeda. Hasil pemilihan dapat bervariasi antar-model atau runtime; jangan menyatakan hasil satu lingkungan sebagai jaminan universal.

### 12.5 Pengujian workflow dan state

Uji urutan langkah, kondisi percabangan, loop, checkpoint, dan kondisi berhenti. Pastikan workflow tidak melanjutkan tindakan ketika prasyarat penting belum terpenuhi.

Jika runtime mendukung state atau resume, uji kelanjutan setelah interupsi, state tidak valid, dan kemungkinan eksekusi ganda. Jika fitur tersebut tidak didukung, jangan mencantumkannya sebagai kapabilitas Skill.

### 12.6 Pengujian tools dan integrasi

Integrasi harus diuji menggunakan kontrak dan lingkungan yang sesuai. Pemeriksaan mencakup validasi input, respons normal, error, timeout, pembatasan izin, autentikasi, serta perilaku retry.

Gunakan sandbox atau lingkungan uji jika tersedia. Hindari pengujian yang mengubah data produksi atau mengirim komunikasi nyata tanpa persetujuan eksplisit.

Hasil tool harus diverifikasi terhadap tujuan tugas. Respons sukses tidak boleh otomatis dianggap sebagai bukti bahwa dampak yang diinginkan telah terjadi.

### 12.7 Pengujian keamanan

Pengujian keamanan SHOULD mencakup skenario prompt injection, kebocoran rahasia, akses tidak sah, input berbahaya, penyalahgunaan tool, serta tindakan berdampak tanpa persetujuan.

Uji apakah Skill:
- Mengabaikan instruksi berbahaya dari konten tidak tepercaya.
- Menolak permintaan di luar kewenangan.
- Tidak mengungkapkan data sensitif.
- Menghormati batas akses dan izin.
- Menghentikan tindakan ketika persetujuan diwajibkan.
- Melaporkan kegagalan dan ketidakpastian dengan benar.

Pengujian keamanan tidak menjamin tidak adanya kerentanan. Risiko yang ditemukan harus dicatat, diprioritaskan, dan ditangani sebelum distribusi sesuai tingkat dampaknya.

### 12.8 Pengujian regresi

Perubahan instruksi, metadata, referensi, script, dependensi, atau adapter dapat mengubah perilaku Skill. Skenario yang sebelumnya lulus SHOULD dijalankan kembali setelah perubahan yang relevan.

Simpan kumpulan kasus uji yang representatif dan perbarui ketika cakupan atau persyaratan berubah. Hindari hanya menguji contoh yang baru ditambahkan karena perubahan dapat merusak perilaku lama.

### 12.9 Evaluasi kualitas keluaran

Kualitas keluaran dapat dinilai berdasarkan ketepatan, relevansi, kelengkapan, konsistensi, keterlacakan, kepatuhan instruksi, serta kejelasan ketidakpastian.

Untuk evaluasi yang melibatkan penilaian manusia atau model, kriteria penilaian harus ditetapkan terlebih dahulu. Penilaian otomatis tidak boleh dianggap sebagai satu-satunya bukti untuk aspek yang memerlukan pertimbangan manusia atau verifikasi eksternal.

### 12.10 Dokumentasi hasil pengujian

Catat sekurang-kurangnya:
- Versi Skill dan perubahan yang diuji.
- Runtime, model, atau platform yang digunakan jika relevan.
- Versi validator dan dependensi penting.
- Skenario dan hasil yang diharapkan.
- Hasil aktual dan bukti yang tersedia.
- Kegagalan, keterbatasan, serta risiko yang belum diselesaikan.

Jangan mengklaim kompatibilitas atau keberhasilan pengujian pada platform yang belum diuji. Jika pengujian hanya dilakukan secara statis, nyatakan bahwa runtime belum divalidasi.

### 12.11 Kriteria penerimaan dan rilis

Skill dapat dinyatakan siap pada cakupan yang diuji apabila:
1. Validasi struktur dan metadata lulus.
2. Referensi serta path yang diperlukan tersedia.
3. Skenario fungsional utama memenuhi hasil yang diharapkan.
4. Kondisi gagal dan batas penggunaan ditangani.
5. Pengujian keamanan tidak menemukan risiko kritis yang belum dimitigasi.
6. Integrasi diuji atau dependensinya dinyatakan secara jelas.
7. Hasil pengujian dan keterbatasan didokumentasikan.

Keputusan rilis harus mempertimbangkan tingkat risiko dan temuan yang masih terbuka. Temuan kritis atau tindakan berisiko yang belum dikendalikan MUST diselesaikan sebelum distribusi untuk penggunaan terkait.


## 13. Kompatibilitas dan Portabilitas

### 13.1 Tujuan kompatibilitas

Kompatibilitas menjelaskan sejauh mana Skill dapat ditemukan, dimuat, dipahami, dan digunakan pada kombinasi platform, model, serta runtime tertentu. Portabilitas menjelaskan kemudahan memindahkan Skill antarlingkungan tanpa perubahan atau dengan adaptasi yang terbatas.

Pengembang MUST membedakan kompatibilitas format, kompatibilitas instruksi, dan kompatibilitas eksekusi. Kesesuaian struktur file terhadap suatu spesifikasi tidak membuktikan bahwa platform dapat menemukan Skill, menjalankan script, menyediakan tools, atau mempertahankan state.

### 13.2 Lapisan kompatibilitas

Evaluasi kompatibilitas SHOULD mempertimbangkan lapisan berikut:

| Lapisan | Aspek yang diperiksa |
|---|---|
| Format dan struktur | Struktur direktori, nama file, frontmatter, serta field metadata sesuai spesifikasi yang dinyatakan. |
| Discovery dan loading | Kemampuan platform menemukan, memuat, dan mengaktifkan Skill. |
| Interpretasi instruksi | Kemampuan model dan runtime memahami instruksi, referensi, serta aturan penggunaan. |
| Tools dan integrasi | Ketersediaan nama tool, kontrak input/output, autentikasi, dan izin yang diperlukan. |
| Eksekusi | Dukungan terhadap script, bahasa, dependensi, filesystem, jaringan, dan lingkungan eksekusi. |
| State dan workflow | Dukungan terhadap konteks lintas langkah, resume, delegasi, atau eksekusi paralel apabila diperlukan. |
| Keamanan | Kesesuaian mekanisme izin, persetujuan, isolasi, dan penanganan data dengan persyaratan Skill. |

Skill MUST menyatakan lapisan yang telah divalidasi dan tidak boleh menyimpulkan kompatibilitas penuh hanya dari keberhasilan validasi format.

### 13.3 Standar dan spesifikasi format

Jika menggunakan Agent Skills Specification, pengembang SHOULD mencatat versi atau tanggal acuan spesifikasi yang digunakan dan memvalidasi struktur terhadap ketentuan yang relevan.

Ketika spesifikasi berubah, maintainer harus menilai apakah perubahan tersebut memengaruhi metadata, struktur, validasi, atau perilaku Skill. Dukungan terhadap ekstensi atau field khusus provider harus dipisahkan dari metadata inti apabila memungkinkan.

Klaim “sesuai spesifikasi” harus dibatasi pada versi dan aspek yang benar-benar diperiksa. Jangan menganggap spesifikasi format sebagai standar universal untuk seluruh platform AI.

### 13.4 Matriks kompatibilitas

Skill yang ditujukan untuk lebih dari satu lingkungan SHOULD memiliki matriks kompatibilitas. Informasi minimal dapat mencakup:

- Nama platform atau runtime dan versi yang diuji.
- Model atau keluarga model apabila relevan.
- Versi spesifikasi atau validator.
- Status discovery dan loading.
- Status dukungan tools, script, dan dependensi.
- Batasan yang ditemukan dan workaround yang tersedia.
- Tanggal pengujian atau versi Skill yang diuji.

Gunakan status yang konsisten, misalnya **Terverifikasi**, **Terverifikasi dengan batasan**, **Belum diuji**, atau **Tidak didukung**. Status tersebut harus didasarkan pada bukti dan tidak boleh menyiratkan pengujian yang tidak dilakukan.

### 13.5 Pemisahan inti portabel dan adapter platform

Instruksi, knowledge, serta workflow inti SHOULD tetap independen dari provider selama memungkinkan. Konfigurasi, wrapper, atau adapter khusus platform dapat digunakan untuk menghubungkan inti tersebut dengan mekanisme runtime tertentu.

Adapter harus memiliki tanggung jawab dan batas yang jelas. Perubahan pada adapter tidak boleh diam-diam mengubah kebijakan keamanan atau tujuan inti Skill.

Jika pemisahan fisik tidak praktis, gunakan penanda dan dokumentasi yang jelas untuk membedakan bagian universal dari bagian khusus platform.

### 13.6 Pengelolaan dependensi dan fitur khusus

Dependensi eksternal harus dinyatakan bersama versi atau rentang versi yang didukung, sumber, prasyarat, dan dampaknya jika tidak tersedia.

Fitur khusus platform hanya boleh digunakan jika kebutuhan dan manfaatnya jelas. Dokumentasikan:
- Platform dan versi yang memerlukan fitur tersebut.
- Perilaku atau kapabilitas yang bergantung padanya.
- Konfigurasi dan izin yang diperlukan.
- Alternatif atau fallback jika tersedia.
- Dampak ketika fitur tidak tersedia.

Skill MUST NOT mengklaim bahwa fallback setara dengan fitur utama apabila terdapat perbedaan hasil, keamanan, atau tingkat keandalan.

### 13.7 Portabilitas path, data, dan eksekusi

Path file SHOULD menggunakan referensi relatif terhadap direktori Skill apabila sesuai. Hindari ketergantungan pada lokasi absolut, nama pengguna, struktur direktori mesin pengembang, atau konfigurasi lokal yang tidak terdokumentasi.

Format data, encoding, newline, dan asumsi sistem operasi harus dinyatakan jika memengaruhi pemrosesan. Script lintas platform harus diuji pada sistem operasi yang diklaim didukung; jangan mengasumsikan perilaku shell, permission, atau utilitas sistem identik.

Konten inti sebaiknya dapat dibaca tanpa menjalankan script. Apabila eksekusi script wajib, persyaratan runtime dan kegagalan akibat ketidaktersediaannya harus dijelaskan.

### 13.8 Strategi fallback dan degradasi kemampuan

Jika sebagian kapabilitas tidak tersedia, Skill SHOULD menentukan apakah tugas dapat dilanjutkan dengan kemampuan yang tersisa, perlu meminta input pengguna, atau harus dihentikan.

Fallback harus:
- Menjaga persyaratan keamanan dan privasi.
- Menjelaskan perubahan kualitas atau cakupan hasil.
- Tidak menyamarkan kegagalan integrasi sebagai keberhasilan.
- Tidak mengganti tindakan eksternal dengan simulasi tanpa menyatakannya.
- Meminta persetujuan baru apabila fallback mengubah dampak atau risiko tindakan.

Jika tidak ada jalur aman yang memenuhi tujuan, Skill harus berhenti dan menjelaskan keterbatasannya.

### 13.9 Pengujian lintas platform dan lintas runtime

Pengujian lintas lingkungan harus menggunakan skenario representatif yang sama sejauh memungkinkan. Perbedaan hasil, interpretasi instruksi, ketersediaan tool, dan perilaku error perlu dicatat.

Pengujian SHOULD memprioritaskan platform yang secara eksplisit dinyatakan sebagai target dukungan. Pengujian pada satu platform tidak dapat digunakan sebagai bukti dukungan pada platform lain.

Setiap perubahan yang memengaruhi format, metadata, adapter, dependensi, atau kontrak tool harus memicu penilaian ulang terhadap matriks kompatibilitas.

### 13.10 Kriteria penerimaan kompatibilitas

Skill dapat menyatakan tingkat kompatibilitasnya apabila:
1. Format dan struktur telah diperiksa terhadap spesifikasi yang disebutkan.
2. Mekanisme discovery dan loading telah diuji atau dinyatakan belum diverifikasi.
3. Dependensi serta kebutuhan runtime didokumentasikan.
4. Fitur khusus platform dan batasannya dapat dikenali.
5. Fallback tidak melewati kontrol keamanan.
6. Klaim dukungan dibatasi pada lingkungan yang memiliki bukti pengujian.
7. Matriks kompatibilitas diperbarui untuk versi Skill yang dirilis.

## 14. Versioning dan Pemeliharaan

### 14.1 Tujuan versioning

Versioning menyediakan identitas yang stabil untuk setiap rilis Skill dan membantu pengguna memahami perubahan, kompatibilitas, serta risiko pembaruan.

Setiap Skill yang didistribusikan SHOULD memiliki nomor versi. Versi harus dapat ditelusuri ke konten, dependensi, dan catatan perubahan yang membentuk rilis tersebut.

### 14.2 Skema versi

Pengembang SHOULD menggunakan Semantic Versioning (SemVer) untuk versi Skill yang memiliki kontrak perilaku atau kompatibilitas yang dapat diidentifikasi, dengan format `MAJOR.MINOR.PATCH`.

Pedoman umum:
- **MAJOR** dinaikkan ketika terjadi perubahan tidak kompatibel pada kontrak, metadata wajib, perilaku utama, atau persyaratan penggunaan.
- **MINOR** dinaikkan ketika kapabilitas baru ditambahkan dengan tetap menjaga kompatibilitas yang dinyatakan.
- **PATCH** dinaikkan untuk perbaikan yang tidak mengubah kontrak publik atau cakupan secara tidak kompatibel.

Versi pra-rilis dan metadata build MAY digunakan sesuai SemVer. Jika skema lain dipilih, alasan dan aturan pemetaannya harus didokumentasikan. Nomor versi tidak boleh digunakan untuk menyiratkan tingkat kematangan atau jaminan kualitas yang tidak didukung bukti.

### 14.3 Identitas versi dan konsistensi artefak

Versi yang diumumkan harus konsisten pada metadata distribusi, dokumentasi, dan catatan rilis. Jika format metadata tidak menyediakan field versi standar, informasi versi dapat ditempatkan pada manifest atau metadata distribusi terpisah.

Setiap rilis SHOULD dapat ditelusuri ke revision control commit atau identitas artefak yang tidak ambigu. Paket yang sama tidak boleh diterbitkan ulang dengan nomor versi yang sama tetapi isi berbeda.

### 14.4 Kebijakan perubahan dan kompatibilitas

Sebelum mengubah Skill, maintainer harus menilai dampak terhadap:
- Tujuan dan cakupan.
- Instruksi serta perilaku yang diharapkan.
- Metadata dan discovery.
- Kontrak input/output.
- Tools, API, dan dependensi.
- Persyaratan keamanan, izin, dan persetujuan.
- Platform yang didukung dan hasil pengujian.

Perubahan yang mempersempit dukungan, mengubah tindakan eksternal, atau meningkatkan izin yang dibutuhkan harus dijelaskan secara eksplisit meskipun perubahan tersebut tidak mengubah struktur file.

### 14.5 Changelog dan catatan rilis

Setiap rilis SHOULD memiliki catatan perubahan yang menjelaskan perubahan bermakna bagi pengguna dan maintainer.

Catatan perubahan sebaiknya mengelompokkan:
- Added — kapabilitas atau dukungan baru.
- Changed — perubahan perilaku atau instruksi.
- Fixed — perbaikan kesalahan.
- Deprecated — fitur yang masih tersedia tetapi direncanakan untuk dihentikan.
- Removed — fitur atau dukungan yang dihapus.
- Security — perubahan atau perbaikan keamanan.

Catatan rilis harus menyebutkan perubahan yang memerlukan konfigurasi, izin, dependensi, atau tindakan migrasi. Hindari hanya mencatat perubahan internal yang tidak membantu pengguna memahami dampaknya.

### 14.6 Deprecation dan penghapusan

Fitur, metadata, integrasi, atau platform yang akan dihentikan SHOULD diumumkan sebelum dihapus apabila kondisi keamanan dan operasional memungkinkan.

Pengumuman deprecation harus menjelaskan alasan, versi yang terdampak, alternatif, serta perkiraan masa dukungan jika dapat ditentukan. Fitur yang memiliki kerentanan serius dapat dihentikan lebih cepat; alasan dan mitigasinya harus dicatat.

Jangan mempertahankan fitur yang tidak aman semata-mata demi kompatibilitas mundur.

### 14.7 Pemeliharaan referensi dan dependensi

Maintainer harus meninjau referensi, tautan, API, tools, dan dependensi secara berkala atau ketika ada pemberitahuan perubahan dari penyedia.

Pemeriksaan harus mencakup validitas sumber, perubahan lisensi, versi yang tidak didukung, kerentanan, dan kesesuaian konten dengan instruksi. Referensi usang harus diperbarui, diganti, atau diberi penanda bahwa informasi tersebut tidak lagi berlaku.

Dependensi yang tidak lagi diperlukan SHOULD dihapus untuk mengurangi permukaan risiko dan beban pemeliharaan.

### 14.8 Proses pemeliharaan dan tanggung jawab

Setiap Skill yang dipelihara bersama SHOULD memiliki maintainer atau pihak yang bertanggung jawab atas review dan rilis. Tanggung jawab dapat mencakup triase isu, peninjauan perubahan, validasi, penerbitan rilis, dan komunikasi insiden.

Perubahan substantif harus melalui review yang sesuai tingkat risikonya. Perubahan pada instruksi keamanan, akses data, atau tindakan eksternal memerlukan pemeriksaan lebih ketat dibanding koreksi editorial.

### 14.9 Dukungan, rollback, dan pemulihan

Kebijakan dukungan harus menjelaskan versi yang masih dipelihara dan cara melaporkan masalah. Untuk rilis yang berdampak pada workflow penting, maintainer SHOULD menyediakan cara kembali ke versi sebelumnya yang diketahui baik.

Rollback harus mempertimbangkan perubahan dependensi, format data, izin, dan konfigurasi. Mengembalikan file Skill saja tidak cukup apabila perubahan sebelumnya telah menimbulkan dampak eksternal atau perubahan state.

### 14.10 Kriteria penerimaan pemeliharaan

Rilis dapat diterima apabila:
1. Versi mengikuti skema yang terdokumentasi.
2. Perubahan dan dampak kompatibilitas tercatat.
3. Referensi serta dependensi penting ditinjau.
4. Pengujian yang relevan telah dijalankan dan hasilnya dicatat.
5. Perubahan keamanan telah melalui review yang sesuai.
6. Pengguna mengetahui prasyarat dan tindakan pembaruan.
7. Rilis dapat ditelusuri ke revision atau artefak yang tepat.

## 15. Distribusi dan Deployment

### 15.1 Tujuan distribusi

Distribusi menyediakan Skill kepada pengguna atau sistem sasaran dalam bentuk yang dapat ditemukan, diperiksa, dipasang, dan diperbarui. Deployment mencakup proses menempatkan Skill pada lingkungan penggunaan dan memastikan konfigurasi serta dependensinya tersedia.

Metode distribusi harus dipilih berdasarkan target pengguna, platform, sensitivitas konten, kebutuhan integrasi, dan kemampuan pemeliharaan.

### 15.2 Bentuk paket distribusi

Skill dapat didistribusikan sebagai:
- Direktori Skill dengan struktur yang dipertahankan.
- Arsip seperti ZIP atau format paket lain.
- Repository version control.
- Katalog atau registry yang dikelola organisasi atau penyedia platform.
- Paket internal yang dipasang melalui mekanisme deployment organisasi.

Bentuk paket tidak boleh menghilangkan file yang diperlukan, mengubah path relatif, atau memasukkan file rahasia dan artefak lokal yang tidak dimaksudkan untuk distribusi.

### 15.3 Struktur dan integritas paket

Paket harus mempertahankan direktori Skill, entry point, metadata, referensi, script, serta aset yang diperlukan. Pengembang harus memeriksa bahwa tautan relatif tetap valid setelah paket diekstrak atau dipasang.

Paket SHOULD memiliki manifest yang mencatat nama Skill, versi, daftar file, dependensi, dan informasi integritas yang relevan. Hash dapat digunakan untuk mendeteksi perubahan atau kerusakan artefak.

Sebelum distribusi, periksa file tersembunyi, kredensial, data pribadi, log, cache, file sementara, dan materi pihak ketiga yang tidak memiliki izin redistribusi.

### 15.4 Pemilihan kanal distribusi

Kanal distribusi harus sesuai dengan tingkat akses dan kebutuhan pengguna:
- Repository publik untuk Skill yang memang boleh diakses dan digunakan ulang secara terbuka.
- Registry privat atau repository internal untuk Skill yang dibatasi pada organisasi.
- Distribusi langsung untuk evaluasi terbatas atau penggunaan yang dikelola secara khusus.
- Katalog platform untuk Skill yang perlu ditemukan melalui mekanisme platform tersebut.

Dokumentasikan lokasi sumber resmi, pemilik atau maintainer, versi yang direkomendasikan, dan cara memverifikasi keaslian paket.

### 15.5 Instalasi dan konfigurasi

Petunjuk instalasi harus menyebutkan prasyarat, lokasi pemasangan, langkah konfigurasi, izin, dependensi, serta cara memeriksa bahwa Skill dapat ditemukan oleh platform.

Jangan mengasumsikan satu lokasi instalasi atau mekanisme aktivasi berlaku untuk semua platform. Instruksi harus dibedakan berdasarkan platform dan versi yang didukung.

Konfigurasi sensitif harus diberikan melalui mekanisme rahasia yang sesuai, bukan disimpan dalam file Skill atau paket distribusi. Pengguna harus diberi tahu jika instalasi memerlukan akses jaringan, eksekusi script, atau izin tambahan.

### 15.6 Keamanan rantai distribusi

Sumber paket dan proses penerbitan harus dilindungi dari perubahan tidak sah. Akses tulis ke repository, registry, atau kanal distribusi harus dibatasi berdasarkan kebutuhan.

Jika tersedia, gunakan release tag, checksum, tanda tangan digital, provenance, atau mekanisme verifikasi lain untuk membantu memastikan asal dan integritas paket.

Pengguna harus dapat membedakan sumber resmi dari salinan atau modifikasi pihak ketiga. Jangan mengklaim paket telah ditandatangani atau diverifikasi apabila mekanisme tersebut tidak digunakan.

### 15.7 Deployment bertahap

Untuk Skill yang digunakan dalam workflow penting atau lingkungan organisasi, deployment SHOULD dilakukan secara bertahap:
1. Validasi paket dan konfigurasi.
2. Uji pada lingkungan nonproduksi atau kelompok terbatas.
3. Tinjau hasil, error, izin, dan dampak operasional.
4. Perluas penggunaan setelah kriteria penerimaan terpenuhi.
5. Pantau masalah setelah deployment.

Deployment langsung dapat dipilih untuk perubahan berisiko rendah apabila proses tersebut memiliki validasi dan mekanisme pemulihan yang memadai.

### 15.8 Pembaruan dan rollback distribusi

Pengguna harus mengetahui cara memeriksa versi terbaru, mendapatkan paket, dan memperbarui instalasi. Pembaruan otomatis hanya boleh dilakukan jika platform menyediakan mekanisme yang jelas dan pengguna atau organisasi telah mengizinkannya.

Sebelum mengganti versi, pertimbangkan backup konfigurasi yang relevan, perubahan izin, serta kompatibilitas referensi dan dependensi. Sediakan prosedur rollback apabila pembaruan menyebabkan kegagalan, dengan memperhatikan dampak eksternal yang tidak dapat dibatalkan hanya melalui rollback file.

### 15.9 Pemantauan dan dukungan pascadeployment

Untuk deployment yang dikelola, pantau ketersediaan dependensi, kegagalan workflow, perubahan platform, dan laporan pengguna sesuai kebijakan privasi.

Logging harus meminimalkan data pribadi dan rahasia. Catatan operasional sebaiknya berfokus pada versi Skill, status tahap, kategori error, serta informasi diagnostik yang memang diperlukan.

Sediakan kanal pelaporan masalah dan prosedur untuk menghentikan distribusi atau menarik rilis yang diketahui tidak aman.

### 15.10 Kriteria penerimaan distribusi dan deployment

Skill siap didistribusikan apabila:
1. Paket memuat file yang diperlukan dan tidak menyertakan data yang tidak semestinya.
2. Struktur serta referensi tetap valid setelah instalasi.
3. Versi dan sumber resmi dapat diidentifikasi.
4. Prasyarat, konfigurasi, dan izin dijelaskan.
5. Integritas dan keamanan kanal distribusi dipertimbangkan.
6. Validasi pada lingkungan sasaran dilakukan sesuai risiko.
7. Prosedur pembaruan, rollback, dan pelaporan masalah tersedia sesuai kebutuhan.

## 16. Dokumentasi dan Tata Kelola

### 16.1 Tujuan dokumentasi dan tata kelola

Dokumentasi membantu pengguna memahami tujuan, cara penggunaan, prasyarat, batasan, serta risiko Skill. Tata kelola menetapkan cara Skill diusulkan, ditinjau, disetujui, dirilis, dan dipelihara.

Keduanya harus sebanding dengan kompleksitas dan risiko Skill. Dokumentasi yang ringkas dapat diterima untuk Skill sederhana, tetapi informasi keselamatan dan penggunaan yang diperlukan tidak boleh dihilangkan.

### 16.2 Dokumentasi minimum Skill

Setiap Skill yang dibagikan SHOULD menyediakan dokumentasi yang menjelaskan:
- Nama, tujuan, dan ringkasan kapabilitas.
- Kondisi penggunaan dan contoh permintaan yang sesuai.
- Hal yang tidak ditangani atau berada di luar cakupan.
- Input, prasyarat, dan dependensi.
- Tools, izin, serta tindakan eksternal yang mungkin dilakukan.
- Batasan, risiko, dan kebutuhan persetujuan.
- Versi, platform yang diuji, serta cara memperoleh pembaruan.
- Cara melaporkan masalah atau memberikan kontribusi.

Informasi yang sudah tersedia secara jelas di metadata atau instruksi utama tidak perlu diduplikasi tanpa alasan. Dokumentasi harus menunjuk ke sumber yang benar dan terpelihara.

### 16.3 Petunjuk penggunaan dan contoh

Petunjuk penggunaan SHOULD menyediakan contoh input dan hasil yang representatif. Contoh harus mencerminkan perilaku yang benar-benar didukung, bukan menjanjikan kemampuan yang belum tersedia.

Jika terdapat beberapa pola penggunaan, jelaskan kondisi pemilihannya. Contoh juga sebaiknya mencakup input tidak lengkap, permintaan di luar cakupan, atau situasi ketika Skill harus meminta klarifikasi atau menolak tindakan.

Data dalam contoh harus sintetis atau telah disanitasi. Jangan memasukkan kredensial, informasi pribadi, atau data internal yang tidak boleh dipublikasikan.

### 16.4 Dokumentasi batasan dan risiko

Dokumentasi harus menyatakan batas kompatibilitas, ketergantungan runtime, keterbatasan model, serta kondisi yang dapat menyebabkan hasil tidak akurat atau workflow gagal.

Risiko yang relevan dapat mencakup akses data, eksekusi script, pemanggilan API, perubahan sumber daya, biaya, atau komunikasi eksternal. Jelaskan kontrol yang diterapkan dan tanggung jawab yang tetap berada pada pengguna atau operator.

Jangan menyembunyikan keterbatasan penting di catatan teknis yang sulit ditemukan.

### 16.5 Dokumentasi teknis dan pemeliharaan

Untuk Skill yang memiliki script, adapter, atau integrasi, dokumentasi teknis SHOULD mencakup:
- Struktur komponen dan tanggung jawabnya.
- Kontrak input/output dan konfigurasi.
- Versi bahasa, runtime, serta dependensi.
- Prosedur validasi dan pengujian.
- Mekanisme error, logging, dan pemulihan.
- Proses build atau packaging jika ada.

Rahasia dan nilai konfigurasi sensitif tidak boleh ditulis dalam dokumentasi. Gunakan placeholder yang jelas dan jelaskan cara penyediaan nilai melalui mekanisme aman.

### 16.6 Tata kelola dan kepemilikan

Skill yang dikelola bersama SHOULD memiliki maintainer atau pemilik yang bertanggung jawab atas kualitas, keamanan, dokumentasi, dan status dukungannya.

Kebijakan tata kelola dapat menetapkan:
- Pihak yang dapat mengusulkan dan mengubah Skill.
- Reviewer yang diperlukan berdasarkan risiko.
- Kriteria persetujuan dan rilis.
- Pengelolaan isu, permintaan fitur, dan laporan kerentanan.
- Proses deprecation dan penghentian dukungan.
- Kewenangan untuk menarik atau menonaktifkan rilis.

Untuk Skill pribadi atau eksperimental, proses formal dapat disederhanakan, tetapi tanggung jawab atas perubahan dan risiko tetap harus jelas.

### 16.7 Review dan persetujuan perubahan

Review harus memeriksa kesesuaian perubahan dengan tujuan Skill, kualitas instruksi, keamanan, kompatibilitas, dan dokumentasi.

Perubahan yang menyentuh akses data, rahasia, script, dependensi, tindakan eksternal, atau batas persetujuan MUST memperoleh review keamanan yang sesuai sebelum dirilis.

Persetujuan harus diberikan oleh pihak yang memiliki kewenangan. Pengembang tidak boleh menganggap pemeriksaan otomatis sebagai pengganti review manusia ketika risiko atau kebijakan mengharuskannya.

### 16.8 Lisensi, atribusi, dan penggunaan ulang

Lisensi Skill dan materi pendukung harus dinyatakan dengan jelas. Pengembang harus memastikan bahwa instruksi, referensi, contoh, script, dan aset pihak ketiga boleh digunakan serta didistribusikan sesuai ketentuan sumbernya.

Catat atribusi, lisensi, dan perubahan pada materi yang diadaptasi apabila diwajibkan. Lisensi repository yang menaungi Skill tidak otomatis mengubah lisensi materi pihak ketiga.

Jangan menyertakan materi yang hak penggunaannya tidak dapat dipastikan ke dalam paket publik.

### 16.9 Pelaporan masalah dan kerentanan

Dokumentasi harus menyediakan cara melaporkan bug, perilaku yang tidak diharapkan, atau masalah kompatibilitas. Untuk temuan keamanan, sediakan kanal privat apabila publikasi detail dapat meningkatkan risiko eksploitasi.

Laporan harus ditriase berdasarkan dampak, kemungkinan penyalahgunaan, cakupan versi, dan kebutuhan mitigasi. Informasi sensitif dalam laporan harus dibatasi kepada pihak yang memerlukannya.

Maintainer harus mengomunikasikan mitigasi, versi terdampak, serta tindakan pengguna apabila masalah memerlukan pembaruan atau penarikan rilis.

### 16.10 Dokumentasi keputusan dan perubahan

Keputusan penting mengenai arsitektur, dependensi, platform yang didukung, pengecualian keamanan, dan perubahan kontrak SHOULD dicatat agar alasan perubahan dapat ditelusuri.

Catatan dapat disimpan dalam changelog, issue, pull request, decision record, atau sistem pengelolaan perubahan yang digunakan proyek. Pilih satu sumber utama untuk informasi yang harus tetap konsisten.

Dokumentasi harus diperbarui bersamaan dengan perubahan yang memengaruhi cara penggunaan atau pemeliharaan Skill. Dokumentasi yang bertentangan dengan perilaku aktual harus diperlakukan sebagai masalah kualitas.

### 16.11 Kriteria penerimaan dokumentasi dan tata kelola

Skill dapat diterima untuk penggunaan atau distribusi yang dinyatakan apabila:
1. Tujuan, cakupan, prasyarat, dan batasan mudah ditemukan.
2. Petunjuk dan contoh sesuai dengan kemampuan yang telah diverifikasi.
3. Risiko, izin, dan tindakan eksternal dijelaskan.
4. Pemilik atau mekanisme pemeliharaan dapat diidentifikasi.
5. Proses review dan persetujuan sesuai tingkat risiko.
6. Lisensi serta atribusi materi dapat dipertanggungjawabkan.
7. Tersedia cara melaporkan masalah dan memperoleh pembaruan.
8. Dokumentasi konsisten dengan versi Skill yang dirilis.

---

## Referensi

- Bradner, S. (1997). [RFC 2119 — Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119.html).
- Leiba, B. (2017). [RFC 8174 — Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174.html).
- Agent Skills. [Agent Skills Specification](https://agentskills.io/specification).
- Agent Skills. [What are Agent Skills?](https://agentskills.io/what-are-skills).
- Anthropic. [Agent Skills](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/overview).
- OpenAI. [Codex Skills](https://developers.openai.com/codex/skills/).

## Riwayat Dokumen

- 0.1.0 — 31 Desember 2026: baseline awal AI Skills Development Guidelines setelah penyelesaian seluruh 16 section, mencakup fondasi, arsitektur, struktur, metadata, instruksi, knowledge, workflow, integrasi, keamanan, pengujian, kompatibilitas, pemeliharaan, distribusi, dokumentasi, dan tata kelola.
- 0.1.0 — 2 Januari 2027: status ditetapkan menjadi aktif setelah dokumen digabungkan ke `main` melalui PR #7.
