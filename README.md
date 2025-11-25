# Toko Kita Diaz

Aplikasi mobile sederhana berbasis Flutter untuk manajemen produk (CRUD) yang mencakup fitur Login, Registrasi, dan pengelolaan data barang. Aplikasi ini dibuat sebagai pemenuhan tugas **Pertemuan 10** Mata Kuliah Mobile Programming.

**Identitas Pengembang:**
* **Nama:** Khafriza Diaz Permana
* **NIM:** H1D023072
* **Shift:** D
* **Shift KRS:** F

## Screenshot Aplikasi

| Login Page | Registrasi Page | List Produk |
| :---: | :---: | :---: |
| ![Login Page](![WhatsApp Image 2025-11-25 at 23 38 08](https://github.com/user-attachments/assets/9b6c052f-2a65-4701-887d-b74e550b1013)
) | ![Registrasi Page](![WhatsApp Image 2025-11-25 at 23 38 12](https://github.com/user-attachments/assets/c1f17de8-a77b-4afb-a9e7-8c4eaa79cebf)
) | ![List Produk](![WhatsApp Image 2025-11-25 at 23 39 46](https://github.com/user-attachments/assets/c520c4a3-3814-4267-b605-0f56d0e10599)
) |

| Detail Produk | Form Tambah/Ubah |
| :---: | :---: |
| ![Detail Produk](![WhatsApp Image 2025-11-25 at 23 39 51](https://github.com/user-attachments/assets/1d6a8fd2-80fd-4f42-8145-b74275e18d14)
) | ![Form Produk](![WhatsApp Image 2025-11-25 at 23 41 18](https://github.com/user-attachments/assets/c2fe9628-50bf-4761-89b6-c392e83d1b0a)
) |
| *Detail informasi produk* | *Form dinamis untuk Tambah/Edit* |

---

## Penjelasan Struktur Kode (`lib/`)

Berikut adalah penjelasan singkat mengenai fungsi dari setiap file utama dalam folder `lib`:

### 1. `main.dart`
Titik masuk (*entry point*) aplikasi.
* Mengatur tema aplikasi secara global menggunakan `primarySwatch: Colors.indigo`.
* Menetapkan `LoginPage` sebagai halaman awal yang muncul saat aplikasi dibuka.

### 2. `ui/login_page.dart`
Halaman autentikasi pengguna.
* Berisi form input **Email** dan **Password** yang dilengkapi dengan ikon (`Icons.email`, `Icons.lock`).
* Memiliki validasi form dasar (tidak boleh kosong).
* Terdapat tombol "Login" dan tautan navigasi menuju halaman **Registrasi**.

### 3. `ui/registrasi_page.dart`
Halaman pendaftaran pengguna baru.
* Memuat form input: **Nama**, **Email**, **Password**, dan **Konfirmasi Password**.
* Validasi logika: Nama min. 3 karakter, Email harus valid, Password min. 6 karakter, dan Konfirmasi Password harus cocok.

### 4. `ui/produk_page.dart`
Halaman utama (Dashboard) setelah login berhasil.
* Menampilkan daftar produk menggunakan widget `ListView` dan `Card`.
* Setiap item produk menampilkan inisial kode produk dalam `CircleAvatar`.
* Memiliki **Drawer** (menu samping) yang menampilkan akun pengguna ("Khafriza Diaz Permana") dan tombol Logout.
* Tombol tambah (`+`) di pojok kanan atas untuk navigasi ke halaman `ProdukForm`.

### 5. `ui/produk_detail.dart`
Halaman untuk melihat rincian lengkap sebuah produk.
* Menampilkan data **Kode Produk**, **Nama Produk**, dan **Harga**.
* Menyediakan tombol aksi:
    * **EDIT:** Membuka `ProdukForm` dengan data yang sudah terisi untuk diedit.
    * **DELETE:** Menghapus produk dengan memunculkan dialog konfirmasi (*WarningDialog*) terlebih dahulu.

### 6. `ui/produk_form.dart`
Halaman formulir yang bersifat dinamis (Reusable).
* Judul halaman berubah otomatis menjadi **"TAMBAH PRODUK DIAZ"** atau **"UBAH PRODUK DIAZ"** tergantung apakah data produk dikirimkan ke halaman ini.
* Digunakan untuk menangani input data produk baru maupun pengeditan data lama.

### 7. `bloc/produk_bloc.dart` (Opsional/Backend)
* Berisi logika bisnis untuk menghubungkan aplikasi Flutter dengan API (CodeIgniter 4).
* Menangani fungsi CRUD: `getProduks`, `addProduk`, `updateProduk`, dan `deleteProduk` menggunakan library `http`.

### 8. `model/produk.dart`
* Kelas model data yang merepresentasikan struktur objek Produk (id, kode, nama, harga) untuk mapping data dari format JSON.
