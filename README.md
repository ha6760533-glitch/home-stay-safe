# 🏨 Home Stay Safe

**PERANCANGAN SISTEM INFORMASI RESERVASI HOTEL BERBASIS DESKTOP DENGAN JAVA DAN POSTGRESQL MENGGUNAKAN PENDEKATAN OBJECT ORIENTED PROGRAMMING**

---

## 📋 Informasi Akademik

* **Mata Kuliah:** Pemrograman Berorientasi Objek Lanjutan (PBOL)
* **Dosen Pengampu:** Umaya Ramadhani Putri Nasution, S.TI., M.Kom
* **Asisten Laboratorium:** Marco Rivero Hutagaol

### 👥 Anggota Tim & Pembagian Peran

| No | Nama Lengkap | NIM | Peran & Tanggung Jawab |
| :-: | :--- | :---: | :--- |
| 1 | **Hafiz Ahmad Aulia Situmeang** | `251402003` | Project Manager & Modul Role Tamu |
| 2 | **M. Andra Kenzie Sibuea** | `251402024` | Arsitektur Database & Sistem Login/Otentikasi |
| 3 | **Joice Christie Gultom** | `251402100` | Modul Laporan & Role Manajer |
| 4 | **Joel Felix Ananta Saragih Jawak** | `251402109` | Modul Resepsionis & Sistem Registrasi |
| 5 | **Tiara Agnesia Br Siahaan** | `251402136` | Modul Laporan & Role Manajer |

---

## 📖 Latar Belakang

Dalam menjalankan bisnis industri jasa penginapan, khususnya hotel berukuran kecil hingga menengah, manajemen administrasi reservasi dan pengelolaan kamar yang tepat memainkan peran krusial dalam mempertahankan produktivitas operasional serta stabilitas pendapatan. Dua elemen utama yang saling berkaitan erat adalah ketersediaan jadwal kamar dan transparansi rincian transaksi pemesanan.

Banyak penyedia jasa penginapan masih mengandalkan pencatatan manual atau sistem yang belum terintegrasi, yang rentan terhadap kesalahan manusia (*human error*) seperti pemesanan ganda pada tanggal yang sama (*double-booking*), ketidakakuratan pencatatan jam keluar aktual (*check-out*), hingga kesalahan penghitungan denda keterlambatan (*late check-out*). Kondisi ini berpotensi menyebabkan kebocoran pendapatan hotel maupun ketidaksesuaian tagihan yang diterima tamu.

Dalam ranah akademis, pengembangan aplikasi **Home Stay Safe** ini berfungsi sebagai implementasi konkret dari konsep **Pemrograman Berorientasi Objek Lanjutan (PBOL)**. Dengan memanfaatkan prinsip-prinsip OOP (*Encapsulation, Inheritance, Polymorphism, Abstraction, Interface,* dan *Exception Handling*), sistem dibangun menggunakan **Java 21** dan basis data **PostgreSQL** untuk menghadirkan solusi pengelolaan operasional hotel yang modular, akurat, aman, dan terstruktur.

---

## 🎯 Rumusan Masalah, Tujuan, dan Manfaat

### ❓ Rumusan Masalah
1. Bagaimana merancang sistem reservasi hotel yang mampu memvalidasi rentang tanggal pemesanan guna mencegah terjadinya pemesanan ganda (*double-booking*) pada kamar yang sama?
2. Bagaimana mengintegrasikan pemesanan layanan makanan (*room service*) dan menghitung total biaya penginapan serta denda keterlambatan (*late check-out*) secara otomatis dan akurat berbasis waktu server?
3. Bagaimana mengatur alur kerja berbasis 3 hak akses (**Tamu**, **Resepsionis**, dan **Manajer**) mulai dari pengajuan pesanan, verifikasi identitas, *check-in/check-out*, hingga penyajian laporan manajerial?
4. Bagaimana menerapkan prinsip Pemrograman Berorientasi Objek (*Encapsulation, Inheritance, Polymorphism, Abstraction, Interface,* dan *Exception Handling*) pada pengembangan sistem reservasi hotel ini?

### 🚀 Tujuan Pengembangan
1. Merancang dan membangun sistem pemesanan kamar hotel yang terkomputerisasi agar proses pencatatan reservasi berjalan lebih cepat, akurat, dan efisien.
2. Mengimplementasikan algoritma validasi bentrok jadwal untuk meminimalkan risiko *double-booking* pada rentang tanggal yang beririsan.
3. Membuat sistem kalkulasi biaya otomatis yang mengintegrasikan tarif penginapan, akumulasi pemesanan layanan makanan (F&B), serta denda keterlambatan berbasis waktu server.
4. Menyediakan antarmuka pengguna grafis (GUI Desktop) yang interaktif berdasarkan tiga peran pengguna (**Tamu**, **Resepsionis**, dan **Manajer**).
5. Menerapkan prinsip-prinsip OOP lanjut untuk meningkatkan modularitas, keamanan, serta kemudahan pemeliharaan dan pengembangan sistem.
6. Mengelola status ketersediaan kamar dan riwayat transaksi secara terstruktur di basis data PostgreSQL untuk pemantauan hunian secara *real-time*.

### 🌟 Manfaat Proyek
* **Efisiensi Operasional:** Mengurangi beban pencatatan manual dan mempercepat proses administrasi hotel.
* **Minimasi Kerugian:** Mencegah komplain tamu dan kerugian finansial akibat *double-booking* atau kesalahan kalkulasi denda *late check-out*.
* **Transparansi & Akurasi Data:** Memudahkan pelacakan riwayat pemesanan, verifikasi identitas (KTP/SIM), pesanan F&B, hingga penerbitan nota pembayaran.
* **Digitalisasi Layanan:** Meningkatkan citra profesional dan keamanan pengelolaan operasional penginapan.
* **Implementasi Akademis:** Menjadi sarana pembelajaran nyata dalam mengintegrasikan konsep OOP Lanjut dengan sistem manajemen basis data relasional (PostgreSQL).

---

## 🛠️ Teknologi & Penerapan Konsep OOP

### Tech Stack
* **Bahasa Pemrograman:** Java 21 (JDK 21)
* **Antarmuka Pengguna (GUI):** Java Swing / AWT
* **Basis Data:** PostgreSQL (dilengkapi dengan *Database Triggers* dan *Views*)
* **Keamanan:** `PBKDF2-HMAC-SHA256` dengan *Salt* untuk *password hashing*

### Implementasi Pilar OOP Lanjut
* **Encapsulation:** Pembungkusan atribut sensitif pada kelas model (seperti `User`, `Reservasi`, `Kamar`, `Menu`) dengan akses modifier `private` dan kontrol akses melalui *getter/setter*.
* **Abstraction & Inheritance:** Penggunaan kelas abstrak untuk entitas dasar (misalnya struktur pengguna atau transaksi) yang diturunkan ke kelas spesifik (`Tamu`, `Resepsionis`, `Manajer`).
* **Polymorphism:** Penyesuaian perilaku metode berdasarkan peran pengguna maupun tipe kamar/layanan yang diproses saat *runtime*.
* **Interface:**
  * `Dendable`: Kontrak antarmuka yang diimplementasikan oleh objek reservasi untuk melakukan kalkulasi denda keterlambatan dan kerusakan fasilitas.
  * `Cetakable`: Kontrak antarmuka untuk menghasilkan serta mengekspor nota pembayaran akhir ke dalam format HTML yang siap cetak.
* **Custom Exception Handling:** Penerapan `JadwalBentrokException` untuk menangkap dan menangani kesalahan secara spesifik apabila tamu mengajukan jadwal pemesanan yang bertabrakan dengan data di PostgreSQL.

---

## ⚙️ Alur Kerja Sistem (System Workflow)

Sistem **Home Stay Safe** membagi hak akses ke dalam tiga peran utama (**Tamu**, **Resepsionis**, dan **Manajer**) dengan alur operasional terintegrasi sebagai berikut:

### 1. Otentikasi dan Manajemen Hak Akses
* Pengguna memasukkan `username` dan `password` pada halaman login (pengguna baru dapat melakukan registrasi akun sebagai **Tamu**).
* Kata sandi diamankan menggunakan metode *hashing* **PBKDF2-HMAC-SHA256** dengan *salt*.
* Setelah berhasil masuk, sistem mengidentifikasi peran dari tabel `users` dan mengarahkan pengguna ke dasbor masing-masing (**Tamu**, **Resepsionis**, atau **Manajer**).

### 2. Pemilihan Kamar dan Pengajuan Reservasi (Tamu)
* Tamu menjelajahi katalog tipe kamar (*Standard, Deluxe, Executive, Junior Suite, Presidential Suite*) beserta rincian fasilitas dan harga per malam.
* Tamu memilih tipe kamar serta mengisi tanggal *check-in* dan *check-out*.
* Sistem memvalidasi rentang tanggal dan mengecek ketersediaan di PostgreSQL. Jika terjadi bentrok, sistem melemparkan `JadwalBentrokException` dan meminta tamu memilih tanggal lain.
* Reservasi yang valid disimpan ke tabel `reservasi` dengan status `Pending` dan sumber pemesanan `Online`.

### 3. Verifikasi dan Persetujuan Reservasi (Resepsionis)
* Resepsionis memeriksa daftar reservasi berstatus `Pending` beserta data identitas tamu (KTP/SIM) dan rincian biaya.
* Resepsionis dapat **Menolak** (status menjadi `Ditolak`) atau **Menyetujui** pesanan (status menjadi `Disetujui`). *Catatan: Penetapan nomor kamar fisik dilakukan pada tahap check-in.*

### 4. Proses Check-In dan Penetapan Nomor Kamar (Resepsionis)
* Saat tamu tiba, Resepsionis membuka halaman *Check-In* untuk melihat daftar pesanan berstatus `Disetujui`.
* Sistem menampilkan daftar nomor kamar fisik yang tersedia sesuai tipe kamar yang dipesan dan bebas dari bentrok jadwal.
* Setelah nomor kamar dipilih dan dikonfirmasi, sistem menyimpan `id_kamar`, mengubah status reservasi menjadi `Check-in`, dan memicu *trigger* PostgreSQL `fn_sync_status_kamar()` untuk mengubah status kamar menjadi `Terisi` secara otomatis.

### 5. Pemesanan Makanan dan Minuman / F&B (Tamu)
* Tamu yang berstatus `Check-in` dapat memesan layanan kamar melalui halaman F&B berdasarkan kategori menu (*makanan pembuka, makanan utama, pencuci mulut, cemilan, kopi, minuman non-kopi, jus, dan menu khas hotel*).
* Pesanan masuk ke keranjang, dihitung subtotalnya, dan disimpan ke tabel `pesanan_makanan` dengan alur status: `Terkirim ke Dapur` $\rightarrow$ `Diproses` $\rightarrow$ `Diantar` $\rightarrow$ `Selesai`.
* Seluruh pesanan F&B yang tidak dibatalkan otomatis diakumulasikan ke tagihan reservasi tamu.

### 6. Proses Check-Out, Perhitungan Denda, dan Penerbitan Nota (Resepsionis)
* Sistem mengecek waktu aktual saat proses *check-out* terhadap batas waktu pukul **12.00 WIB**.
* Jika melewati batas waktu, sistem menghitung denda keterlambatan secara otomatis sebesar **Rp50.000 per jam** (pembulatan ke atas). Resepsionis juga dapat menambahkan denda kerusakan fasilitas jika ditemukan.
* Data denda dicatat pada tabel `denda_reservasi` (jenis: `Keterlambatan` atau `Kerusakan`).
* Menggunakan *interface* `Dendable`, sistem menghitung total tagihan akhir (Biaya Kamar + Tagihan F&B + Total Denda), lalu menggunakan *interface* `Cetakable` untuk menerbitkan nota pembayaran berformat **HTML**.
* Status reservasi diperbarui menjadi `Selesai`, waktu *check-out* aktual dicatat, pesanan F&B aktif diselesaikan, dan status kamar diubah menjadi `Pemeliharaan` untuk pembersihan.

### 7. Pemantauan Laporan dan Statistik (Manajer)
* Manajer mengakses dasbor manajerial untuk memantau laporan pendapatan kamar dan F&B berdasarkan periode tertentu melalui *view* PostgreSQL `laporan_pemasukan`.
* Manajer dapat meninjau riwayat transaksi keseluruhan, mengelola data menu F&B (CRUD), serta menganalisis statistik kamar berdasarkan frekuensi pemesanan dan total omzet.

---

## Drive
**Link**
https://drive.google.com/drive/u/1/folders/17AmeGv96DXXlIEXf1ACUZiEKtn6GsMGV

---

## 💻 Panduan Instalasi & Menjalankan Aplikasi

1. **Clone Repositori**
   ```bash
   git clone https://github.com/username-anda/home-stay-safe.git
   cd home-stay-safe
   ```

2. **Konfigurasi Database PostgreSQL**
   * Buat database baru di PostgreSQL (misal: `homestaysafe`).
   * Jalankan skrip SQL schema yang tersedia di folder `/database` untuk membuat tabel, *view* (`laporan_pemasukan`), dan *trigger* (`fn_sync_status_kamar()`).
   * Sesuaikan konfigurasi koneksi database (`URL`, `USER`, `PASSWORD`) pada kelas konfigurasi koneksi Java Anda.

3. **Kompilasi & Jalankan Proyek**
   * Buka proyek menggunakan IDE favorit Anda (IntelliJ IDEA, NetBeans, atau Eclipse) yang telah dikonfigurasi dengan **JDK 21** dan library **PostgreSQL JDBC Driver**.
   * Jalankan kelas utama (`Main.java`) untuk memulai aplikasi.
