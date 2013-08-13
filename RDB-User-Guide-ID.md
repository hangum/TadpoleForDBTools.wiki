## Panduan pengguna Tadpole for DB Tool

Selamat Datang di Tadpole! Ini adalah DB Query tool berbasis web. Sekarang kami mendukung - **CUBRID**, **Oracle**, **MySQL**, **MSSQL**, **PostgreSQL**, **SQLite** dan **MongoDB**.

**Daftar yang telah diuji**

- **CUBRID** : 8.4.x ~
- **Oracle** : 10g ~
- **MySQL** : 5.4.x ~
- **MSSQL** : 2000 ~
- **PostgreSQL** : 9.1.x ~
- **SQLite** : 3.7.2 ~
- **MongoDB** : 2.0.5(java driver 2.8.0) ~

## Persyaratan sistem

1. Java 6+
2. Linux, Mac, Windows, Tomcat 6.x
3. [Tadpole](https://code.google.com/p/tadpole-for-db-tools/downloads/list)

## Memulai

### Instalasi

1. Instal `tadpole-for-db-tools\tadpole-standalone.exe`.
2. Setelah install, otomatis Install web-browser (Atau Anda dapat menginstal **TadpoleForDBToolsStartup** dengan klik ganda). **Anda tidak dapat menemukan halaman web-browser. Ini akan terjadi pada Anda ketika baru pertama kali memulainya**. Jangan panik. Mari kita klik `F5` (Refresh).
3. Buka browser dan ketik `http://127.0.0.1:10081/tadpole` pada kolom URL.

### Instalasi Tomcat

1. File WAR harus ada di `webapp` direktori. Tomcat harus terpasang dan berjalan dengan baik.
2. Jika direktori utama adalah `tadpole`, buka `http://127.0.0.1:8080/tadpole/tadpole` di web-browser.

## Login
![Login](https://lh3.googleusercontent.com/-I4pauM8f-Fg/UFQL_AAiRaI/AAAAAAAAGa0/R0fbVV7g-rI/w494-h329-n-k/login.png)

1. Tadpole memiliki **DEFAULT USER** pertama kali dibuat yaitu **Admin**, **Manajer** dan **Pengguna**.
2. Mari kita login sebagai Admin (adi.tadpole@gmail.com/admin), Manajer (manager.tadpole@gmail.com/manajer), Pengguna (guest.tadpole@gmail.com/tamu).

### Otorisasi
1. **Admin** - Dapat melihat semua DB (kecuali password) dan DAFTAR PENGGUNA dalam sistem dan manajemen.
2. **Manajer** - Manajemen anggota kelompok. Manajer - 1:1 pemetaan anggota kelompok dan perlu Admin menerima untuk pertama kalinya.
3. **Pengguna** - Pengguna adalah pengguna nyata. Pengguna harus mendaftar sebagai anggota kelompok. Bila Anda mendaftar sebagai pengguna baru, manajer perlu menerima permintaan pendaftaraan Anda.
4. Cobalah untuk login, Anda akan mendapatkan informasi tentang DB dan informasi kontrol pengguna dengan tombol Toolbar.
(** Ketika membuat grup atau pengguna baru, manajer harus setuju untuk otoritas pengguna. Kemudian mereka dapat menggunakannya. **)

![toolbar-1](https://sites.google.com/site/tadpoleimage/home/toolbar-authority.png?attredirects=0)

![authority-1](https://sites.google.com/site/tadpoleimage/_/rsrc/1347823433345/home/user-authority.png?height=207&width=320)

### Membuat pengguna baru

1. Klik tombol "New".

![new user](https://sites.google.com/site/tadpoleimage/_/rsrc/1347689207067/home/newuser.png?height=117&width=200) 

Pengguna harus mendaftar sebagai anggota kelompok. Kelompok yang menggunakan berbagi "group member" dan "db", "user SQL statement", "ERD". Jika Anda mendaftar sebagai pengguna baru, menggunakan kemungkinan untuk menerima sebagai salah satu dari anggota kelompok.


### Seluruh pandangan Tadpole

![Tadpole part](https://sites.google.com/site/tadpoleimage/_/rsrc/1348040599312/home/tadpole%20all%20part.png?height=327&width=400)

1. **Toolbar** : Koneksi DB, menyimpan, otoritas (jika itu adalah 'manajer' atau 'admin'), lingkungan dan sebagainya.
2. **Connection Manager** : Buat DB baru, menghapus, permintaan pengguna, manajemen ERD.
3. **Object Explorer** : Tampilkan daftar Obyek 'dari pilih ke Connection Manager.
4. **Main UI** : Tampilkan DB QUREY EDITOR, MongoDB penampil profil dan penampil pekerjaan utama.


# Koneksi Manajer
Koneksi Manajer : Membuat dan menghapus dan semua pekerjaan.
Database terdaftar pada Koneksi Manager: Hal ini dimungkinkan untuk berbagi dan menggunakan anggota kelompok.

## Menambah DB and Menggunakannya
Klik tombol pertama pada toolbar atau klik ganda pada database.
Dan atau pilih database -> Lihat halaman koneksi database untuk klik kanan pada mouse.

![connection manager](https://sites.google.com/site/tadpoleimage/_/rsrc/1348041948069/connection-manager/connectijonManager-1.png)

**Tampilan Koneksi Database**

![connection dialog](https://sites.google.com/site/tadpoleimage/_/rsrc/1348041987073/connection-manager/connection%20dialog.png?height=400&width=336)

1. Koneksi ke database
2. Informasi database
3. Daftar database yang terhubung
4. Hapus, tombol simpan
Pemberitahuan) Bila Anda menggunakan SQLite, Tadpole For DB Tools ini adalah path absolut dari direktori lokal instalasi. **Hati-hati! Hal ini bukan paa KOMPUTER PENGGUNA**.

Ketika tersambung ke database, menampilkan database dengan menambahkan koneksi manajer.

![connection-2](https://sites.google.com/site/tadpoleimage/_/rsrc/1348041971437/connection-manager/connectijonManager-2.png)

1. Jika Anda memilih database, menampilkan informasi tabel database di Object Explorer.
2. Setelah Anda memilih Database dan jika Anda mengklik kanan pada mouse, menampilkan tindakan yang dapat Anda lakukan pada database.
  - Buka jendela edit, ketika Anda mengklik "Edit SQL".
  - Tutup database, ketika Anda mengklik "Disconnect Database". Hapus diperbolehkan di "Connection Dialog".
  - Jika Anda mengklik "ERD", Anda dapat melihat ERD untuk semua database dan Anda dapat melihat ERD untuk tabel satuan.
  - Membuat DML yang di jendela sunting dari CREATE TABLE, VIEW, Index, Procedure, Function, Trigger.
3. Ketika Anda mengklik dua kali database, jendela edit terbuka dan itu (SQL dan sebagainya) dapat dijalankan.