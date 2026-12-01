# LKP 4A - RESTful API dengan Express.js

## Deskripsi

Proyek ini merupakan RESTful API sederhana menggunakan Express.js
untuk mengelola data barang dengan operasi CRUD.

## Alamat API

http://localhost:3000

## Daftar Endpoint

| Method | Endpoint       | Fungsi                          |
| ------ | -------------- | ------------------------------- |
| GET    | /api/items     | Menampilkan semua item          |
| GET    | /api/items/:id | Menampilkan item berdasarkan ID |
| POST   | /api/items     | Menambahkan item                |
| PUT    | /api/items/:id | Mengubah item                   |
| DELETE | /api/items/:id | Menghapus item                  |

## Menjalankan Server

1. Jalankan npm install
2. Jalankan npm run dev
3. Buka alamat API menggunakan Postman.

## Teknologi

- Node.js
- Express.js
- Nodemon

## Penyimpanan Data

Data disimpan sementara menggunakan array (in-memory).
