# AI Skills Development Guidelines

Versi 0.3.0 | 31 Desember 2026\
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

Jika platform mensyaratkan entry point atau manifest tambahan, persyaratan tersebut harus dipisahkan dan didokumentasikan sebagai ketentuan platform, bukan dinyatakan sebagai bagian universal dari format Skill.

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

Nilai `name` SHOULD sama dengan nama direktori Skill agar identitasnya mudah ditelusuri. Pengembang MUST memeriksa ketentuan spesifikasi versi yang digunakan karena validasi format dapat berubah.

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

Field tambahan MAY digunakan jika didukung oleh format dan platform sasaran. Agent Skills Specification mendefinisikan metadata opsional tertentu, tetapi dukungan dan perilaku field tambahan dapat berbeda antar-implementasi.

Contoh metadata opsional yang dapat relevan mencakup informasi lisensi, kompatibilitas lingkungan, dependensi metadata, atau identifier tambahan yang ditetapkan implementasi. Pengembang MUST NOT menganggap field khusus provider sebagai field universal.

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

- 0.3.0 — 31 Desember 2026: menyelesaikan Batch 2 dengan penambahan organisasi direktori dan file, metadata dan konvensi penamaan, instruksi, serta pengelolaan knowledge dan referensi.
- 0.2.0 — 31 Desember 2026: menyelesaikan Batch 1 dengan penambahan arsitektur Skill.
- 0.1.0 — 31 Desember 2026: membuat draf awal, menetapkan cakupan Universal-first, terminologi, fundamental AI Skills, dan prinsip perancangan.
