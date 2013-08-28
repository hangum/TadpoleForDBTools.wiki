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

### Toolbar

Toolbar adalah sebuah widget GUI yang tombol pada layar yang menempatkan ikon, menu, atau input / output lainnya. Dan terbatas izin. 'Manajer' dapat menggunakan semua fungsi, 'User' tidak dapat membuat DB, menghapus, fungsi profil.

![toolbar](https://sites.google.com/site/tadpole10image/_/rsrc/1375543100420/commons/toolbar.png)

- Menampilkan jendela koneksi DB.
- Simpan data dalam SQL Editor saat ini.
- Menampilkan SQL Editor dipilih 'Database List' window.
- Jendela Show ERD Editor dipilih 'Database List'.
- Hapus sumber daya bersama dipilih window 'Database List'.
- Menampilkan pengguna, informasi db.
- Menampilkan informasi sejarah semua DB.
- Menampilkan informasi lingkungan.
- Menampilkan bug, masalah permintaan (perlu github akun).
- Menampilkan preferensi sistem.
- Tombol Close (Jika mandiri, Program shutdown, atau menjalankan Tomcat, logout).