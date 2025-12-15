<div align="center">

# 📚 Manajemen Buku Perpustakaan (Java OOP)

<img src="./assets/Library - OOP.png" alt="Preview Aplikasi" />

🚀 **Aplikasi desktop berbasis Java** yang menerapkan paradigma **Object-Oriented Programming (OOP)** untuk mengelola data buku perpustakaan secara terstruktur dan terintegrasi dengan **MySQL**.

<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" />
<img src="https://img.shields.io/badge/Java%20Swing-007396?style=for-the-badge&logo=java&logoColor=white" />

</div>

---

## 📌 Deskripsi Singkat

Aplikasi **Manajemen Buku Perpustakaan** dikembangkan sebagai implementasi konsep **OOP dan arsitektur MVC** pada Java. Aplikasi ini menyediakan antarmuka grafis (GUI) untuk melakukan **CRUD (Create, Read, Update, Delete)** serta **pencarian data buku** yang tersimpan di database MySQL.

Fokus utama proyek ini adalah:
- Penerapan konsep **OOP secara nyata**
- Pemisahan tanggung jawab kode (SoC)
- Integrasi **GUI + Database**

---

## 📑 Daftar Isi

1. ✨ [Fitur Utama](#-fitur-utama)
2. 📂 [Struktur Proyek](#-struktur-proyek)
3. 🛠 [Persiapan Lingkungan](#-persiapan-lingkungan)
4. 🚀 [Cara Menjalankan Aplikasi](#-cara-menjalankan-aplikasi)
5. 🔧 [Teknologi yang Digunakan](#-teknologi-yang-digunakan)
6. 🤝 [Kontribusi](#-kontribusi)
7. 📜 [Lisensi](#-lisensi)

---

## ✨ Fitur Utama

✔ **Create** – Menambahkan data buku baru ke database  
✔ **Read** – Menampilkan seluruh data buku dalam tabel  
✔ **Update** – Memperbarui data buku yang sudah ada  
✔ **Delete** – Menghapus data buku berdasarkan ID  
✔ **Search** – Mencari buku berdasarkan judul, penulis, atau keyword  
✔ **Validasi Input** – Mencegah data kosong atau tidak valid  
✔ **GUI Desktop** – Antarmuka berbasis **Java Swing** yang user-friendly  
✔ **Database MySQL** – Penyimpanan data permanen

---

## 📂 Struktur Proyek

Proyek ini menerapkan prinsip **Separation of Concerns** dengan struktur berikut:

```
📁 src/
 ┣ 📁 entity        → Class model (Buku.java)
 ┣ 📁 repository    → Akses database (BukuRepository)
 ┣ 📁 service       → Logika bisnis aplikasi
 ┣ 📁 controller    → Penghubung antara view dan service
 ┣ 📁 validation    → Validasi data input
 ┣ 📁 view          → GUI (Java Swing)
 ┗ 📁 utils         → Helper & utility
```

Struktur ini memudahkan:
- Perawatan kode
- Pengembangan fitur lanjutan
- Pembelajaran arsitektur aplikasi Java

---

## 🛠 Persiapan Lingkungan

Sebelum menjalankan aplikasi, pastikan:

1. **JDK 8 atau lebih baru** sudah terinstall
2. **MySQL Server** aktif (XAMPP / Laragon / MySQL Standalone)
3. Database **Perpustakaan** telah dibuat

### 📌 Setup Database

```sql
CREATE DATABASE Perpustakaan;

USE Perpustakaan;

CREATE TABLE buku (
    id INT AUTO_INCREMENT PRIMARY KEY,
    judul VARCHAR(255) NOT NULL,
    penulis VARCHAR(255) NOT NULL,
    penerbit VARCHAR(255) NOT NULL,
    tahun_terbit INT NOT NULL
);

INSERT INTO buku (judul, penulis, penerbit, tahun_terbit) VALUES
('Bumi Manusia', 'Pramoedya Ananta Toer', 'Gramedia', 1980),
('Orang-Orang Biasa', 'Andrea Hirata', 'Bentang Pustaka', 2022),
('Laskar Pelangi', 'Andrea Hirata', 'Gramedia', 2005);
```

---

## 🚀 Cara Menjalankan Aplikasi

1. Clone atau download repositori ini
2. Buka project menggunakan **IntelliJ IDEA / NetBeans**
3. Pastikan konfigurasi koneksi database sudah benar
4. Jalankan file utama:

```
Responsi2_PPBO_L0123068_SC.java
```

5. Aplikasi GUI akan muncul dan siap digunakan

---

## 🔧 Teknologi yang Digunakan

- ☕ **Java** – Bahasa pemrograman utama
- 🎨 **Java Swing** – Antarmuka grafis aplikasi
- 🗄 **MySQL** – Database relasional
- 🏗 **MVC Architecture** – Struktur aplikasi
- 🧠 **Object-Oriented Programming** – Paradigma utama

---

## 🤝 Kontribusi

Kontribusi sangat terbuka untuk pengembangan lebih lanjut:

1. Fork repositori ini
2. Buat branch baru (`feature/nama-fitur`)
3. Commit perubahan (`git commit -m "Add fitur baru"`)
4. Push ke branch Anda
5. Ajukan Pull Request

---

## 📜 Lisensi

Proyek ini bersifat **open-source** dan dapat digunakan untuk keperluan:
- Pembelajaran
- Tugas akademik
- Pengembangan pribadi

---

**Dikembangkan untuk pembelajaran Java OOP & MVC**  
💻 *Keep learning, keep coding.*

