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
