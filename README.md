# CodeIgniter REST API

REST API menggunakan CodeIgniter dengan fitur CRUD lengkap.

## Env
Running on php 7.4

## Instalasi

1. Clone repository ini
2. Konfigurasi database di `application/config/database.php`
3. Jalankan aplikasi di web server (Apache/Nginx)

## Running on Local

### Menggunakan PHP Built-in Server

```bash
php -S localhost:8000
```

Akses aplikasi di: `http://localhost:8000`

### Menggunakan XAMPP/WAMP

1. Copy project ke folder `htdocs` (XAMPP) atau `www` (WAMP)
2. Start Apache dan MySQL
3. Akses: `http://localhost/nama-folder-project`

## Database Migration

### 1. Konfigurasi Database

Edit file `application/config/database.php`:

```php
$db['default'] = array(
    'hostname' => 'localhost',
    'username' => 'root',
    'password' => '',
    'database' => 'nama_database',
    // ...
);
```

### 2. Jalankan Migration

Buat controller untuk menjalankan migration. Buat file `application/controllers/Migrate.php`:

```php
<?php
defined('BASEPATH') OR exit('No direct script access allowed');

class Migrate extends CI_Controller
{
    public function index()
    {
        $this->load->library('migration');

        if ($this->migration->current() === FALSE)
        {
            show_error($this->migration->error_string());
        }
        else
        {
            echo "Migration berhasil!";
        }
    }
}
```

### 3. Akses URL Migration

```
http://localhost:8000/migrate
```

atau jika menggunakan XAMPP/WAMP:

```
http://localhost/nama-folder-project/migrate
```

### 4. Verifikasi Table

Cek database Anda, table `users` dan `migrations` sudah terbuat dengan struktur:

**Table: users**
- id (INT, Primary Key, Auto Increment)
- name (VARCHAR 100)
- email (VARCHAR 100)
- password (VARCHAR 255)
- created_at (DATETIME)
- updated_at (DATETIME)

### Catatan Migration

- Migration sudah diaktifkan di `application/config/migration.php`
- File migration ada di `application/migrations/`
- Setelah migration berhasil, sebaiknya hapus atau proteksi controller `Migrate.php` untuk keamanan

## Base URL

```
http://localhost/your-project/
```

## Panduan Penggunaan API dengan Postman

### 1. GET - Ambil Semua Users

**Endpoint:** `GET /api/users/users`

**Postman Setup:**
- Method: `GET`
- URL: `http://localhost:8000/api/users/users`
- Headers: 
  - `Content-Type: application/json`

**Response (200 OK):**
```json
[
  {
    "id": 1,
    "name": "John",
    "email": "john@example.com",
    "fact": "Loves coding"
  },
  {
    "id": 2,
    "name": "Jim",
    "email": "jim@example.com",
    "fact": "Developed on CodeIgniter"
  }
]
```

---

### 2. GET - Ambil User Berdasarkan ID

**Endpoint:** `GET /api/users/users/{id}`

**Postman Setup:**
- Method: `GET`
- URL: `http://localhost:8000/api/users/users/1`
- Headers: 
  - `Content-Type: application/json`

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "John",
  "email": "john@example.com",
  "fact": "Loves coding"
}
```

**Response Error (404 Not Found):**
```json
{
  "status": false,
  "message": "User could not be found"
}
```

---

### 3. POST - Buat User Baru

**Endpoint:** `POST /api/users/users`

**Postman Setup:**
- Method: `POST`
- URL: `http://localhost:8000/api/users/users`
- Headers: 
  - `Content-Type: application/x-www-form-urlencoded`
- Body (x-www-form-urlencoded):
  - `name`: John Doe
  - `email`: johndoe@example.com

**Atau gunakan JSON:**
- Headers: 
  - `Content-Type: application/json`
- Body (raw JSON):
```json
{
  "name": "John Doe",
  "email": "johndoe@example.com"
}
```

**Response (201 Created):**
```json
{
  "id": 100,
  "name": "John Doe",
  "email": "johndoe@example.com",
  "message": "Added a resource"
}
```

---

### 4. PUT - Update User

**Endpoint:** `PUT /api/users/users/{id}`

**Postman Setup:**
- Method: `PUT`
- URL: `http://localhost:8000/api/users/users/1`
- Headers: 
  - `Content-Type: application/x-www-form-urlencoded`
- Body (x-www-form-urlencoded):
  - `name`: John Updated
  - `email`: johnupdated@example.com

**Atau gunakan JSON:**
- Headers: 
  - `Content-Type: application/json`
- Body (raw JSON):
```json
{
  "name": "John Updated",
  "email": "johnupdated@example.com"
}
```

**Response (200 OK):**
```json
{
  "id": 1,
  "name": "John Updated",
  "email": "johnupdated@example.com",
  "message": "Updated the resource"
}
```

---

### 5. DELETE - Hapus User

**Endpoint:** `DELETE /api/users/users/{id}`

**Postman Setup:**
- Method: `DELETE`
- URL: `http://localhost:8000/api/users/users/1`
- Headers: 
  - `Content-Type: application/json`

**Response (204 No Content):**
```json
{
  "id": 1,
  "message": "Deleted the resource"
}
```

---

## Format Response Alternatif

API ini mendukung berbagai format response. Tambahkan extension di URL:

- JSON: `/api/users/users/1.json`
- XML: `/api/users/users/1.xml`
- CSV: `/api/users/users/1.csv`

**Contoh di Postman:**
- URL: `http://localhost:8000/api/users/users/1.xml`

---

## Rate Limiting

API ini memiliki rate limiting per method:
- GET: 500 requests/hour
- POST: 100 requests/hour
- PUT: 100 requests/hour
- DELETE: 50 requests/hour

---

## Error Handling

### 400 Bad Request
```json
null
```
Terjadi ketika ID tidak valid (ID <= 0)

### 404 Not Found
```json
{
  "status": false,
  "message": "User could not be found"
}
```
Terjadi ketika user dengan ID tersebut tidak ditemukan

---

## Tips Postman

1. **Buat Collection**: Simpan semua request dalam satu collection untuk kemudahan testing
2. **Environment Variables**: Gunakan variable `{{base_url}}` untuk base URL
3. **Tests Tab**: Tambahkan test script untuk validasi response otomatis
4. **Pre-request Script**: Gunakan untuk generate data dinamis

### Contoh Environment Variable:
```
base_url = http://localhost:8000
```

Kemudian gunakan di URL: `{{base_url}}/api/users/users`

---

## Lisensi

MIT License
