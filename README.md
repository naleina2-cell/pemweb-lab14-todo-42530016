
# TaskFlow — CRUD Fetch API

## Identitas Mahasiswa

- Nama: Angelina Sastra Guna
- NIM: 42530016
- Mata Kuliah: Pemrograman Web
- Pertemuan: 14
- Topik: CRUD dengan Fetch API

## Deskripsi Proyek

TaskFlow merupakan aplikasi pengelolaan tugas berbasis web yang dikembangkan menggunakan Express.js, MySQL, dan JavaScript Fetch API.

Aplikasi ini memungkinkan pengguna untuk menambahkan, menampilkan, mengubah, menghapus, mencari, serta mengelompokkan tugas berdasarkan status penyelesaian tanpa melakukan reload halaman secara otomatis.

## Teknologi yang Digunakan

- Node.js
- Express.js
- MySQL
- MySQL2
- HTML5
- CSS3
- JavaScript ES6+
- Fetch API
- Dotenv
- Nodemon
- Git dan GitHub

## Fitur Aplikasi

- Create, Read, Update, dan Delete (CRUD)
- Statistik tugas secara dinamis
- Live Search dengan debounce 300ms
- Filter status Semua, Aktif, dan Selesai
- Validasi judul tugas
- Custom modal konfirmasi penghapusan
- Penutupan modal menggunakan tombol Escape
- Toast notification
- Loading State
- Success State
- Empty State
- Error State dan Retry
- Penyimpanan data permanen menggunakan MySQL
- Pencegahan XSS menggunakan textContent
- Parameterized query untuk membantu mencegah SQL Injection

## Struktur Proyek

```text
crud-fetch-api/
├── config/
│   └── database.js
├── public/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── app.js
│   └── index.html
├── .env.example
├── .gitignore
├── app.js
├── database.sql
├── package.json
├── package-lock.json
└── README.md
```

## Cara Instalasi

### 1. Clone Repository

```bash
git clone [URL_REPOSITORY_GITHUB]
```

Masuk ke folder repository yang telah di-clone.

### 2. Instalasi Dependencies

```bash
npm install
```

### 3. Konfigurasi Database

Buka MySQL Workbench, kemudian jalankan seluruh query yang terdapat pada file database.sql.

Database yang digunakan adalah:

```text
db_todo_lab14
```

### 4. Konfigurasi Environment

Salin file .env.example menjadi .env, kemudian sesuaikan konfigurasi berikut:

```env
PORT=3000
DB_HOST=127.0.0.1
DB_USER=root
DB_PASSWORD=password_mysql_anda
DB_NAME=db_todo_lab14
```

File .env tidak diunggah ke GitHub untuk menjaga kerahasiaan kredensial database.

### 5. Menjalankan Aplikasi

```bash
npm run dev
```

Buka aplikasi melalui browser:

http://localhost:3000

## Dokumentasi REST API

| Method | Endpoint | Deskripsi |
|--------|----------|-----------|
| GET | /api/tasks | Menampilkan seluruh tugas |
| GET | /api/tasks/:id | Menampilkan detail tugas |
| POST | /api/tasks | Menambahkan tugas baru |
| PUT | /api/tasks/:id | Memperbarui tugas |
| DELETE | /api/tasks/:id | Menghapus tugas |

### Query Parameters

| Parameter | Deskripsi |
|-----------|-----------|
| q | Pencarian berdasarkan kata kunci |
| status=all | Menampilkan seluruh tugas |
| status=active | Menampilkan tugas aktif |
| status=done | Menampilkan tugas selesai |

## Lab Challenge — Overdue Highlight

Fitur tambahan yang dipilih adalah Penanda Tenggat Waktu Pintar atau Overdue Highlight.

Fitur ini membandingkan tanggal tenggat tugas dengan tanggal hari ini menggunakan JavaScript.

Apabila tugas belum selesai dan telah melewati tanggal tenggat, aplikasi akan menampilkan:

- Badge merah bertuliskan Terlambat.
- Border merah pada kartu tugas.
- Background kartu berwarna kemerahan.

Tugas yang telah selesai, belum melewati tenggat, atau tidak memiliki tenggat tidak akan mendapatkan penanda keterlambatan.

File yang dimodifikasi:

- public/js/app.js
- public/css/style.css

## Hasil Pengujian

| Pengujian | Hasil |
|-----------|-------|
| GET Request | Berhasil |
| POST Request | Berhasil |
| PUT Request | Berhasil |
| DELETE Request | Berhasil |
| Live Search | Berhasil |
| Filter Status | Berhasil |
| Custom Modal | Berhasil |
| Tombol Escape | Berhasil |
| Validasi Form | Berhasil |
| XSS dengan input percobaan | Berhasil |
| SQL Injection dengan input percobaan | Berhasil |
| Error State Offline | Berhasil |
| Retry API | Berhasil |
| Penyimpanan Data MySQL | Berhasil |
| Overdue Highlight | Berhasil |

## Kesimpulan

Praktikum ini menghasilkan aplikasi TaskFlow berbasis RESTful API yang mengintegrasikan frontend dan backend menggunakan Fetch API.

Seluruh operasi CRUD dapat dilakukan secara dinamis tanpa reload halaman secara otomatis. Aplikasi juga dilengkapi dengan pengelolaan UI State, validasi input, serta fitur tambahan Overdue Highlight untuk membantu pengguna mengidentifikasi tugas yang telah melewati tenggat waktu.

---

Praktikum Pemrograman Web — Pertemuan 14
