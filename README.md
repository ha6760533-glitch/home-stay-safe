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

### Gambaran Umum Arsitektur PBO

Aplikasi **HomeStay Safe** dirancang menggunakan pendekatan *layered package architecture* yang membagi tanggung jawab sistem ke dalam beberapa lapisan paket. Keempat pilar utama PBO (**Encapsulation, Inheritance, Polymorphism,** dan **Abstraction**) diterapkan secara terpadu mulai dari pemodelan entitas pengguna dan kamar, pengelolaan transaksi basis data PostgreSQL, penanganan eksepsi jadwal bentrok, hingga pembangunan antarmuka pengguna berbasis Java Swing.

### Matriks Pemetaan Empat Pilar PBO

| Pilar PBO | Lokasi Penggunaan di Project | Kegunaan & Dampak Teknis |
| :--- | :--- | :--- |
| **Encapsulation**<br>*(Pengkapsulan)* | • **Package `dao` (DTO):** Atribut `private` dan *getter* pada `TipeKamarSummary`, `PendapatanItem`, `StatistikKamarItem`, `TransaksiReadOnlyItem`, `Menu`, `PesananFBDetail`, `ReservasiDetail`, `RincianFBItem`, dan `RiwayatItem`.<br>• **Package `exception`:** Atribut `private final` (`noKamar`, `checkIn`, `checkout`) tanpa *setter* pada `JadwalBentrokException`.<br>• **Package `util`:** Kredensial DB di `DatabaseConnection`, konstanta dan method `private pbkdf2()` di `PasswordUtil`, serta `IMAGE_CACHE` di `UIHelper`.<br>• **Package `model`:** Atribut identitas entitas pada `User`, `Kamar`, dan kelas turunannya. | • Melindungi data sensitif (kredensial database, *salt & hash password* akun, serta nominal tagihan) dari akses atau perubahan langsung di luar kelas.<br>• Menjamin integritas data laporan audit (seperti `TransaksiReadOnlyItem` pada dashboard Manager) bersifat baca-saja (*read-only*).<br>• Mengisolasi fungsi pembantu internal (*private helper*) agar kelas lain hanya berinteraksi melalui antarmuka method publik yang aman. |
| **Inheritance**<br>*(Pewarisan)* | • **Package `model`:** Subclass `Tamu`, `Resepsionis`, dan `Manager` mewarisi (`extends`) kelas induk `User`; subclass tipe kamar mewarisi kelas induk `Kamar`.<br>• **Package `exception`:** `JadwalBentrokException extends Exception`.<br>• **Package `util` (`UIHelper`):** *Anonymous inner class* yang mewarisi `JButton`, `JPanel`, `MouseAdapter`, `BasicButtonUI`, dan `AbstractBorder`, serta `HiDpiIcon implements Icon`.<br>• **Package `gui`:** `DashboardFrame` dan panel antarmuka yang mewarisi komponen Java Swing (`JFrame`, `JPanel`). | • Menghilangkan duplikasi kode (*code reuse*) karena atribut umum pengguna (`idUser`, `nama`, `username`, `noIdentitas`) cukup didefinisikan satu kali pada kelas induk `User`.<br>• Mengintegrasikan validasi konflik jadwal kamar ke dalam mekanisme penanganan error standar Java (`try-catch-throws`).<br>• Mempercepat kustomisasi elemen visual Swing (tombol melengkung, kartu, *border*) dengan mewarisi perilaku dasar komponen bawaan Java. |
| **Polymorphism**<br>*(Polimorfisme)* | • **Upcasting & Dynamic Binding:** `UserDAO.login()` mengembalikan tipe `User` berupa instansi `Tamu`, `Resepsionis`, atau `Manager`; `KamarDAO.getAllKamar()` memanggil `Kamar.buat(...)` untuk membentuk objek subclass kamar.<br>• **Overloading:** Konstruktor `JadwalBentrokException(...)` dan `Menu(...)`; method `getLaporanPendapatanKamar(...)`, `getLaporanPendapatanMenu(...)`, `tambahMenu(...)`, `updateMenu(...)`, dan `createRoundedButton(...)`.<br>• **Overriding:** `@Override paintComponent(...)` dan `paintBorder(...)` pada `UIHelper`, `HiDpiIcon.paintIcon(..)`, serta perilaku khusus tiap role di model.<br>• **Interface Polymorphism:** Penggunaan tipe `List` untuk `ArrayList`, `Map` untuk `HashMap`, dan ekspresi lambda `Runnable` di `Main.java`. | • Satu alur autentikasi (`UserDAO.login`) dan satu koleksi daftar kamar (`List<Kamar>`) mampu menangani seluruh role pengguna dan variasi tipe kamar secara fleksibel.<br>• Memberikan kemudahan pemanggilan method dengan variasi parameter (misalnya laporan pendapatan bulanan dengan atau tanpa filter bulan tertentu) memakai nama method yang seragam.<br>• Memungkinkan komponen grafis merender tampilan kustom saat *runtime* melalui penimpaan (*overriding*) method lukis komponen Swing. |
| **Abstraction**<br>*(Abstraksi)* | • **Package `dao`:** Method layanan transaksi seperti `simpanReservasiByTipe()`, `checkInDanTetapkanKamar()`, `prosesCheckout()`, `simpanPesananFB()`, dan `getLaporanPendapatanKamar()`.<br>• **Package `util`:** Method `DatabaseConnection.getConnection()`, `PasswordUtil.hash()` & `verify()`, serta `UIHelper.getLogoIcon()`.<br>• **Kelas/Method Abstrak & Interface:** Kerangka kelas induk di `model` (`User` & `Kamar`), `AbstractBorder` pada `UIHelper`, serta kontrak interface `Connection` dan `Icon`. | • Menyembunyikan kompleksitas teknis di balik layar sehingga lapisan antarmuka (`GUI`) cukup memanggil satu method ringkas tanpa perlu mengetahui kueri SQL, pengelolaan transaksi `commit/rollback`, maupun algoritma kriptografi PBKDF2.<br>• Menjaga keterpisahan antar lapisan (*separation of concerns*) agar perubahan skema tabel database tidak merusak kode tampilan.<br>• Menetapkan kontrak perilaku wajib yang harus diimplementasikan oleh setiap kelas turunan. |

### Rincian Implementasi Kunci pada Alur Bisnis

1. **Manajemen Multi-Role & Autentikasi (`UserDAO` & Package `model`)**
   * **Pewarisan Hierarki Pengguna:** Ketiga aktor utama sistem—`Manager`, `Resepsionis`, dan `Tamu`—diturunkan dari kelas induk `User` sehingga atribut identitas dasar terkelola secara terpusat.
   * **Polimorfisme saat Login:** Method `UserDAO.login(username, password)` memverifikasi kredensial menggunakan `PasswordUtil.verify()`, lalu mengembalikan objek bertipe superclass `User` yang diinstansiasi secara dinamis sebagai `Tamu`, `Resepsionis`, atau `Manager` sesuai kolom `role` di database.

2. **Reservasi Kamar, Validasi Jadwal & Check-Out (`KamarDAO` & `ResepsionisDAO`)**
   * **Custom Exception Berbasis Inheritance:** Kelas `JadwalBentrokException` mewarisi `Exception` dengan dua konstruktor ter-*overload* untuk menangkap konflik tanggal pemesanan pada `simpanReservasiByTipe()` dan `simpanPemesananOffline()`.
   * **Abstraksi Transaksi Atomik:** Proses *check-out* pada `ResepsionisDAO.prosesCheckout()` membungkus tiga pembaruan sekaligus (status reservasi menjadi `Selesai`, status kamar menjadi `Pemeliharaan`, dan status pesanan F&B menjadi `Selesai`) dalam satu blok transaksi `commit/rollback`.

3. **Pelaporan Manajerial & Kustomisasi Antarmuka (`ManajerDAO` & `UIHelper`)**
   * **Method Overloading untuk Laporan:** `ManajerDAO` menyediakan variasi method `getLaporanPendapatanKamar()` dan `getLaporanPendapatanMenu()` (dengan 1 parameter mode periode maupun 2 parameter dengan filter bulan spesifik) yang mengembalikan daftar objek DTO terenkapsulasi `PendapatanItem`.
   * **Kustomisasi Komponen Swing:** `UIHelper` memanfaatkan *anonymous inner class* yang mewarisi `JButton`, `JPanel`, dan `AbstractBorder` dengan meng-*override* `paintComponent()` serta `paintBorder()` untuk menghasilkan tampilan antarmuka seragam di seluruh aplikasi.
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
