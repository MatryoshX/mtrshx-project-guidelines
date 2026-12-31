# AI Skills Development Guidelines

Versi 0.2.0 | 31 Desember 2026\
Status: Draf — dalam pengembangan\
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

Bagian ini akan dikembangkan pada batch berikutnya.

## 6. Metadata dan Konvensi Penamaan

Bagian ini akan dikembangkan pada batch berikutnya.

## 7. Instruksi dan Organisasi Konten

Bagian ini akan dikembangkan pada batch berikutnya.

## 8. Pengelolaan Knowledge dan Referensi

Bagian ini akan dikembangkan pada batch berikutnya.

## 9. Perancangan Workflow dan Prosedur

Bagian ini akan dikembangkan pada batch berikutnya.

## 10. Tools dan Integrasi Eksternal

Bagian ini akan dikembangkan pada batch berikutnya.

## 11. Persyaratan Keamanan dan Keselamatan

Bagian ini akan dikembangkan pada batch berikutnya.

## 12. Pengujian dan Validasi

Bagian ini akan dikembangkan pada batch berikutnya.

## 13. Kompatibilitas dan Portabilitas

Bagian ini akan dikembangkan pada batch berikutnya.

## 14. Versioning dan Pemeliharaan

Bagian ini akan dikembangkan pada batch berikutnya.

## 15. Distribusi dan Deployment

Bagian ini akan dikembangkan pada batch berikutnya.

## 16. Dokumentasi dan Tata Kelola

Bagian ini akan dikembangkan pada batch berikutnya.

---

## Referensi

- Bradner, S. (1997). [RFC 2119 — Key words for use in RFCs to Indicate Requirement Levels](https://www.rfc-editor.org/rfc/rfc2119.html).
- Leiba, B. (2017). [RFC 8174 — Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words](https://www.rfc-editor.org/rfc/rfc8174.html).
- Agent Skills. [Agent Skills Specification](https://agentskills.io/specification).
- Agent Skills. [What are Agent Skills?](https://agentskills.io/what-are-skills).
- Anthropic. [Agent Skills](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills/overview).
- OpenAI. [Codex Skills](https://developers.openai.com/codex/skills/).

## Riwayat Dokumen

- 0.2.0 — 31 Desember 2026: menyelesaikan Batch 1 dengan penambahan arsitektur Skill.
- 0.1.0 — 31 Desember 2026: membuat draf awal, menetapkan cakupan Universal-first, terminologi, fundamental AI Skills, dan prinsip perancangan.
