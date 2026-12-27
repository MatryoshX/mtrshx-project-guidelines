# Repository Governance Guidelines

Versi 1.1 | 27 Desember 2026\
Status: Berlaku\
Lisensi: CC BY 4.0, kecuali dinyatakan lain

## 1. Tujuan

Dokumen ini menetapkan aturan pengelolaan repository `project-guidelines`.
Tujuannya adalah menjaga agar kumpulan pedoman tetap terstruktur, konsisten,
mudah ditemukan, dapat ditinjau, dan dapat berkembang tanpa mencampuradukkan
aturan umum dengan keputusan khusus suatu proyek.

Dokumen ini mengatur repository pedoman, bukan menggantikan pedoman teknis
yang disimpan di dalam kategori lain.

## 2. Prinsip dasar

1. **Satu tujuan, satu tempat yang jelas.** Setiap dokumen memiliki kategori dan
   lokasi utama yang mudah ditemukan.
2. **Umum tetap umum.** Pedoman lintas proyek tidak boleh dipenuhi keputusan
   yang hanya berlaku untuk satu repository atau satu teknologi.
3. **Sumber dan status harus jelas.** Bedakan praktik yang telah diamati,
   rekomendasi, contoh, dan hal yang belum diverifikasi.
4. **Perubahan dapat ditelusuri.** Perubahan substantif memperbarui versi dokumen
   dan dicatat di `CHANGELOG.md`.
5. **Tidak ada klaim verifikasi tanpa bukti.** Dokumen harus menyebut batasan
   atau hal yang belum diuji bila relevan.
6. **Lisensi dan asal-usul diperiksa.** File baru tidak boleh dimasukkan tanpa
   pemeriksaan hak penggunaan dan atribusi.

## 3. Struktur repository

Struktur awal yang digunakan:

```text
project-guidelines/
├── README.md
├── CHANGELOG.md
├── LICENSE
└── guidelines/
    ├── repository-management/
    │   └── REPOSITORY-GOVERNANCE-GUIDELINES.md
    └── software-development/
        └── CODING-AND-GIT-GUIDELINES.md
```

Kategori baru dapat ditambahkan ketika sudah ada dokumen yang memang menjadi
anggota kategori tersebut. Hindari membuat folder kosong hanya untuk
mengantisipasi kemungkinan yang belum jelas.

### 3.1 Kategori

- `repository-management/`: tata kelola repository, struktur dokumen, versi,
  lisensi, kontribusi, dan proses pemeliharaan.
- `software-development/`: praktik rekayasa perangkat lunak, coding, testing,
  Git, CI/CD, dan dokumentasi proyek.
- Kategori baru harus memiliki batas cakupan yang jelas dan tidak menduplikasi
  kategori yang sudah ada.

## 4. Penamaan file dan direktori

1. Gunakan nama file deskriptif, spesifik, dan konsisten.
2. Untuk dokumen pedoman, gunakan pola `<TOPIC>-GUIDELINES.md`.
3. Gunakan huruf kapital dan tanda hubung untuk nama dokumen utama, misalnya
   `CODING-AND-GIT-GUIDELINES.md`.
4. Hindari nama generik seperti `GUIDELINES.md`, `NOTES.md`, atau `MISC.md`
   jika nama tersebut tidak menjelaskan isi file.
5. Nama direktori kategori menggunakan huruf kecil dan tanda hubung.
6. Jangan memasukkan nomor versi ke nama file; versi diletakkan di metadata
   dokumen agar nama file tetap stabil.

## 5. Metadata dan bahasa dokumen

Setiap dokumen guideline harus mencantumkan sekurang-kurangnya:

- Judul.
- Versi dokumen.
- Tanggal pembaruan.
- Status, jika dokumen masih berupa draf.
- Lisensi atau rujukan ke lisensi default, bila diperlukan.

Bahasa utama repository adalah Bahasa Indonesia. Istilah teknis dapat tetap
menggunakan bahasa Inggris jika itu merupakan istilah umum atau lebih tepat.
Dokumen yang memang ditujukan untuk audiens bahasa lain boleh menggunakan
bahasa lain, tetapi bahasa dan cakupannya harus dinyatakan dengan jelas.

## 6. Versi dokumen

1. Setiap dokumen mengelola versinya sendiri.
2. Gunakan Semantic Versioning untuk versi dokumen:
   - `MAJOR`: perubahan besar yang mengubah struktur, cakupan, atau makna aturan.
   - `MINOR`: penambahan bagian atau aturan yang tetap kompatibel dengan maksud
     utama dokumen.
   - `PATCH`: koreksi, klarifikasi, atau perbaikan editorial tanpa perubahan
     substantif.
3. Versi dokumen tidak harus sama dengan tag rilis repository.
4. Perubahan versi harus disertai tanggal pembaruan dan catatan ringkas tentang
   perubahan yang relevan.
5. Jangan menaikkan versi hanya untuk perubahan format yang tidak mengubah isi,
   kecuali perubahan itu memang memengaruhi cara dokumen digunakan.

## 7. Versi dan tag repository

Repository menggunakan CalVer dengan format:

`vYYYY.MM.PATCH`

Aturan:

1. `YYYY` adalah tahun rilis.
2. `MM` adalah bulan rilis dengan dua digit.
3. `PATCH` dimulai dari `0` untuk rilis pertama pada bulan tersebut dan
   bertambah untuk rilis berikutnya pada bulan yang sama.
4. Ketika bulan berganti, `PATCH` kembali ke `0`.
5. Contoh: `v2026.12.0`, `v2026.12.1`, kemudian `v2027.01.0`.
6. Tag rilis dibuat sebagai annotated tag dan menunjuk commit yang sudah
   ditinjau.
7. Tag yang sudah dipublikasikan tidak dipindahkan atau ditulis ulang. Kesalahan
   diperbaiki melalui rilis baru.

Tidak setiap perubahan dokumen harus menghasilkan rilis repository. Pemilik
menentukan kapan sekumpulan perubahan layak diterbitkan sebagai rilis.

## 8. README dan CHANGELOG

- `README.md` adalah pintu masuk: menjelaskan tujuan repository, isi, cara
  menggunakan dokumen, skema versi, dan lisensi.
- `CHANGELOG.md` merangkum perubahan repository secara ringkas, terbaru di atas.
- Rincian riwayat perubahan substantif tetap dicatat di dokumen terkait bila
  diperlukan.
- Jangan menyalin seluruh isi guideline ke README.
- Status rilis di README dan CHANGELOG harus sesuai dengan keadaan sebenarnya.

## 9. Kebijakan lisensi dan hak cipta

### 9.1 Lisensi default

Dokumentasi asli dalam repository ini menggunakan **Creative Commons
Attribution 4.0 International (CC BY 4.0)**, kecuali terdapat pemberitahuan
lisensi yang berbeda pada file atau direktori tertentu.

Lisensi ini mengizinkan berbagi dan adaptasi, termasuk penggunaan komersial,
dengan syarat atribusi yang sesuai, tautan ke lisensi, dan keterangan perubahan.
Lisensi ini tidak boleh ditafsirkan sebagai dukungan atau pengesahan dari
pencipta atau pemegang hak.

### 9.1.1 Identitas atribusi dan cara memberikan kredit

Nama repository atau publikasi tidak otomatis sama dengan nama pencipta atau
pemegang hak cipta. Untuk dokumentasi asli dalam repository ini, identitas
atribusi publik yang digunakan adalah **MatryoshX**. Identitas tersebut harus
digunakan secara konsisten pada pemberitahuan hak cipta dan panduan atribusi.
Jangan mencantumkan identitas orang atau organisasi lain tanpa dasar atau izin
yang sesuai.

Format atribusi yang disarankan untuk pengguna ulang:

> **Judul:** [judul dokumen], versi [versi].\
> **Pencipta/atribusi:** MatryoshX.\
> **Sumber:** [tautan ke dokumen asli].\
> **Lisensi:** CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/.\
> **Perubahan:** [tidak ada perubahan / jelaskan perubahan].

Atribusi yang wajar perlu mempertahankan informasi pencipta dan pihak atribusi
yang ditetapkan, pemberitahuan hak cipta dan lisensi, tautan sumber sejauh
praktis, serta keterangan perubahan. Jika ada perubahan sebelumnya yang
diberitahukan pada materi, informasi tersebut juga harus dipertahankan.
Atribusi dapat disesuaikan dengan media dan konteks, tetapi tidak boleh memberi
kesan bahwa pencipta mendukung atau mengesahkan pengguna ulang atau hasil
adaptasinya.

Untuk dokumen yang diterjemahkan, diringkas, diadaptasi, atau digabungkan,
pengguna ulang harus menyatakan bahwa perubahan dilakukan. Judul dan versi
dokumen sebaiknya tetap dicantumkan meskipun judul bukan unsur wajib dalam
setiap keadaan menurut CC BY 4.0, karena hal itu membantu penelusuran sumber.

### 9.2 Lisensi berbeda untuk kategori atau file

1. Kode sumber, skrip, atau perangkat lunak dapat memakai lisensi perangkat
   lunak tersendiri, misalnya MIT atau Apache License 2.0.
2. Lisensi khusus harus dinyatakan secara eksplisit pada file atau direktori
   terkait.
3. Lisensi default dokumentasi tidak otomatis berlaku pada file yang memiliki
   pemberitahuan lisensi khusus.
4. Penambahan file dengan lisensi berbeda tidak otomatis mengubah lisensi
   seluruh repository.

### 9.3 Materi pihak ketiga

Sebelum menambahkan materi pihak ketiga:

1. Identifikasi sumber dan pemilik hak cipta jika dapat diketahui.
2. Periksa lisensi atau izin penggunaan yang berlaku.
3. Pastikan penggunaan yang direncanakan diizinkan, termasuk publikasi ulang,
   modifikasi, dan penggunaan komersial bila relevan.
4. Pertahankan pemberitahuan hak cipta, atribusi, dan teks lisensi yang diwajibkan.
5. Catat sumber, versi, lisensi, dan perubahan yang dilakukan.
6. Jangan menambahkan materi jika hak penggunaannya tidak jelas.

Materi pihak ketiga tidak otomatis dilisensikan ulang di bawah CC BY 4.0.

### 9.4 Perubahan lisensi

1. Lisensi dapat berbeda untuk versi atau distribusi berikutnya jika pihak yang
   melakukan perubahan memiliki kewenangan atas hak terkait.
2. Perubahan lisensi tidak membatalkan hak yang sudah diberikan secara sah
   berdasarkan lisensi sebelumnya.
3. Perubahan harus dicatat di `CHANGELOG.md` dan pemberitahuan lisensi terkait
   harus diperbarui.
4. Jangan mengklaim bahwa pemilik repository dapat mengubah lisensi materi
   kontribusi orang lain tanpa hak atau izin yang diperlukan.

## 10. Menambahkan dokumen baru

Sebelum dokumen baru diterima:

1. Pastikan topik belum tercakup secara memadai oleh dokumen yang ada.
2. Tentukan kategori dan pembaca yang dituju.
3. Tentukan apakah dokumen bersifat umum atau khusus proyek/teknologi.
4. Pisahkan fakta, rekomendasi, contoh, dan asumsi.
5. Cantumkan sumber jika mengambil informasi dari sumber eksternal.
6. Tentukan versi awal dan lisensi.
7. Perbarui README atau indeks bila dokumen perlu ditemukan dari pintu masuk.
8. Catat penambahan di CHANGELOG.

Dokumen khusus proyek sebaiknya tetap berada di repository proyek tersebut,
kecuali ada alasan jelas untuk menjadikannya referensi umum.

## 11. Meninjau dan memperbarui dokumen

Perubahan dokumen ditinjau berdasarkan dampaknya:

- Koreksi editorial: perbaiki tanpa mengubah maksud aturan.
- Klarifikasi: jelaskan aturan yang berpotensi disalahpahami.
- Penambahan: pastikan tidak bertentangan dengan aturan yang sudah ada.
- Penghapusan: jelaskan alasan jika aturan tersebut sebelumnya menjadi bagian
  penting dari pedoman.
- Perubahan substantif: naikkan versi dokumen sesuai aturan versi dan catat
  dampaknya.

Jangan mengubah rekomendasi menjadi kewajiban tanpa menyatakan perubahan
tingkat normatifnya.

## 12. Git dan proses perubahan

1. Gunakan branch `main` sebagai branch utama.
2. Commit harus menjelaskan perubahan secara singkat dan spesifik.
3. Periksa diff sebelum commit untuk memastikan tidak ada file yang tidak
   dimaksudkan, materi rahasia, atau file sementara.
4. Perubahan yang saling berkaitan sebaiknya dikelompokkan secara logis.
5. Jangan menulis ulang riwayat yang sudah dipublikasikan kecuali ada alasan
   kuat dan koordinasi yang sesuai.
6. Tag rilis harus menunjuk commit yang telah ditinjau.
7. Pull request dan issue bersifat opsional selama repository dikelola sendiri;
   kebijakan dapat diperbarui jika kontributor bertambah.
8. Bila ada pihak selain pemilik yang memiliki izin tulis (orang, asisten AI,
   atau aplikasi), `main` wajib dilindungi: perubahan masuk lewat pull request,
   serta force push dan penghapusan branch diblokir. Ketentuan ini mengalahkan
   butir 7 untuk pull request.

## 13. Pemeriksaan sebelum rilis

Sebelum membuat tag rilis:

- [ ] Struktur dan nama file konsisten.
- [ ] Semua dokumen memiliki judul dan metadata versi yang sesuai.
- [ ] README dan CHANGELOG sudah diperbarui.
- [ ] Tautan internal dan eksternal yang penting sudah diperiksa.
- [ ] Lisensi dan atribusi setiap file sudah ditinjau.
- [ ] Tidak ada materi pihak ketiga tanpa izin atau atribusi yang diperlukan.
- [ ] Perubahan sudah ditinjau melalui diff Git.
- [ ] Tag mengikuti format CalVer dan menunjuk commit yang benar.

## 14. Hubungan dengan repository proyek lain

Repository ini menyediakan pedoman umum, bukan sumber status atau keputusan
operasional bagi setiap proyek.

- Keputusan khusus proyek, roadmap, checkpoint, arsitektur, dan status pekerjaan
  tetap dikelola di repository proyek masing-masing.
- Proyek boleh mengadopsi, menyesuaikan, atau menyimpang dari pedoman ini.
- Penyimpangan yang penting sebaiknya dicatat dalam dokumen acuan proyek beserta
  alasan dan dampaknya.
- Perubahan pedoman umum tidak otomatis mengubah aturan proyek yang telah
  mengadopsinya; pemilik proyek menentukan kapan melakukan pembaruan.

## 15. Pemeliharaan repository

Pemilik repository bertanggung jawab untuk:

1. Meninjau dokumen saat ada perubahan praktik atau sumber yang relevan.
2. Menjaga indeks dan struktur agar tetap mudah dinavigasi.
3. Memastikan perubahan lisensi dan hak cipta terdokumentasi.
4. Mengarsipkan atau menandai dokumen yang sudah usang, bukan membiarkannya
   tampak masih berlaku.
5. Menjaga agar README menyatakan status repository secara jujur.

---

## Riwayat dokumen

- 1.1 — 27 Desember 2026: proteksi branch `main` (bagian 12).
- 1.0 — 25 Desember 2026: pedoman tata kelola repository ditetapkan berlaku.
