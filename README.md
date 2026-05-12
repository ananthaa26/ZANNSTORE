# 🚀 Panduan Integrasi API ZANNSTORE

Dokumentasi ini menjelaskan cara menggunakan API ZANNSTORE untuk reseller, website lain, bot WhatsApp, panel sendiri, atau aplikasi pihak ketiga.

API ini dipakai untuk:

- 👤 Cek profile dan saldo reseller.
- 📦 Mengambil daftar produk.
- 💎 Mengambil daftar varian/nominal produk.
- 🛒 Membuat order topup memakai saldo reseller.
- 🔎 Mengecek status order.
- 💰 Membuat request deposit saldo.

## 🌐 Base URL Resmi

Gunakan domain resmi ZANNSTORE berikut:

```text
https://zannstore.com/api
```

Semua contoh endpoint di dokumentasi ini langsung memakai domain:

```text
https://zannstore.com
```

## 🔐 Autentikasi API Key

Semua request wajib mengirim `api_key`.

API key bisa dikirim lewat header:

```http
api_key: API_KEY_RESELLER
```

Atau lewat body:

```json
{
  "api_key": "API_KEY_RESELLER"
}
```

Rekomendasi: gunakan header agar request lebih rapi.

Contoh header wajib:

```http
Accept: application/json
Content-Type: application/json
api_key: API_KEY_RESELLER
```

## 📋 Format Response

Response sukses:

```json
{
  "success": true,
  "code": 200,
  "message": "Sukses",
  "data": {}
}
```

Response gagal:

```json
{
  "success": false,
  "code": 401,
  "message": "Invalid API Key",
  "errors": {
    "api_key": "Invalid API Key"
  }
}
```

## 🧭 Langkah Cepat Integrasi Order

Urutan integrasi yang disarankan:

1. 📦 Panggil `POST https://zannstore.com/api/get-product` untuk mengambil daftar produk.
2. 💎 Panggil `POST https://zannstore.com/api/get-variant` untuk mengambil daftar varian/nominal.
3. 🔗 Cocokkan produk dan varian memakai field `code`.
4. 🛒 Saat user checkout, kirim order ke `POST https://zannstore.com/api/order`.
5. 🧾 Simpan `order_id` dari response.
6. 🔎 Cek status melalui `POST https://zannstore.com/api/check-status`.
7. ✅ Tampilkan hasil transaksi ke customer.

Flow sederhana:

```text
Ambil produk -> Ambil varian -> Customer pilih nominal -> Order -> Simpan order_id -> Cek status
```

## 🔌 Daftar Endpoint

| Icon | Endpoint | Method | Fungsi |
| --- | --- | --- | --- |
| 👤 | `/profile` | POST | Cek profile, saldo, dan level akun |
| 📦 | `/get-product` | POST | Ambil daftar produk aktif |
| 💎 | `/get-variant` | POST | Ambil daftar varian/nominal aktif |
| 🛒 | `/order` | POST | Membuat order topup memakai saldo |
| 🔎 | `/check-status` | POST | Mengecek status order |
| 💰 | `/deposit` | POST | Membuat request deposit saldo |

Semua endpoint di atas memakai base URL `/api`.

Contoh lengkap:

```text
POST https://zannstore.com/api/order
```

## 👤 1. Cek Profile

Endpoint:

```text
POST /api/profile
```

Contoh cURL:

```bash
curl -X POST "https://zannstore.com/api/profile" \
  -H "Accept: application/json" \
  -H "api_key: API_KEY_RESELLER"
```

Contoh response:

```json
{
  "success": true,
  "code": 200,
  "message": "Success get profile",
  "data": {
    "username": "reseller01",
    "name": "Reseller 01",
    "email": "reseller@mail.com",
    "balance": 150000,
    "whatsapp": "628123456789",
    "level": "Reseller"
  }
}
```

Keterangan:

| Field | Arti |
| --- | --- |
| `balance` | Saldo akun reseller |
| `level` | Level harga reseller |
| `whatsapp` | Nomor WhatsApp akun |

## 📦 2. Ambil Daftar Produk

Endpoint:

```text
POST /api/get-product
```

Contoh cURL:

```bash
curl -X POST "https://zannstore.com/api/get-product" \
  -H "Accept: application/json" \
  -H "api_key: API_KEY_RESELLER"
```

Contoh response:

```json
{
  "success": true,
  "code": 200,
  "message": "Success get product data",
  "data": [
    {
      "title": "Mobile Legends",
      "code": "MLBB",
      "category": "Games"
    },
    {
      "title": "Free Fire",
      "code": "FF",
      "category": "Games"
    }
  ]
}
```

Keterangan:

| Field | Arti |
| --- | --- |
| `title` | Nama produk |
| `code` | Kode produk, dipakai untuk mencocokkan dengan varian |
| `category` | Kategori produk |

## 💎 3. Ambil Daftar Varian

Endpoint:

```text
POST /api/get-variant
```

Contoh cURL:

```bash
curl -X POST "https://zannstore.com/api/get-variant" \
  -H "Accept: application/json" \
  -H "api_key: API_KEY_RESELLER"
```

Contoh response:

```json
{
  "success": true,
  "code": 200,
  "message": "Success get variant data",
  "data": [
    {
      "id": 123,
      "name": "86 Diamonds",
      "harga_public": 21000,
      "harga_silver": 20500,
      "harga_gold": 20000,
      "harga_platinum": 19500,
      "code": "MLBB"
    }
  ]
}
```

Keterangan:

| Field | Arti |
| --- | --- |
| `id` | ID varian, dipakai sebagai `variant_id` saat order |
| `name` | Nama nominal/varian |
| `harga_public` | Harga umum |
| `harga_silver` | Harga level silver |
| `harga_gold` | Harga level gold |
| `harga_platinum` | Harga level platinum |
| `code` | Kode produk |

Cara mencocokkan produk dan varian:

```text
product.code = variant.code
```

Contoh:

```text
Produk Mobile Legends code MLBB
Varian 86 Diamonds code MLBB
```

Berarti varian tersebut milik produk Mobile Legends.

## 🛒 4. Membuat Order

Endpoint:

```text
POST /api/order
```

Body:

```json
{
  "variant_id": 123,
  "target_1": "123456789",
  "target_2": "1234"
}
```

Keterangan parameter:

| Parameter | Wajib | Arti |
| --- | --- | --- |
| `variant_id` | Ya | ID varian dari endpoint `/get-variant` |
| `target_1` | Ya | Tujuan utama, misalnya User ID, Player ID, nomor HP |
| `target_2` | Tidak | Tujuan kedua, misalnya Zone ID atau Server ID |

Contoh cURL:

```bash
curl -X POST "https://zannstore.com/api/order" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "api_key: API_KEY_RESELLER" \
  -d '{
    "variant_id": 123,
    "target_1": "123456789",
    "target_2": "1234"
  }'
```

Contoh response sukses:

```json
{
  "success": true,
  "code": 200,
  "message": "Success order product",
  "data": {
    "order_id": "TRX260512100001123456",
    "product_name": "Mobile Legends",
    "variant_name": "86 Diamonds",
    "price": 20000,
    "target_1": "123456789",
    "target_2": "1234",
    "status": "Processing",
    "ket": "Pesanan akan segera di proses"
  }
}
```

Catatan penting:

- Order memakai saldo akun reseller.
- Jika saldo kurang, order akan gagal.
- Harga otomatis mengikuti level akun reseller.
- Simpan `order_id`, karena dipakai untuk cek status.
- `target_2` boleh kosong untuk produk yang hanya membutuhkan satu target.

Contoh order produk tanpa Zone ID:

```json
{
  "variant_id": 200,
  "target_1": "08123456789"
}
```

## 🔎 5. Cek Status Order

Endpoint:

```text
POST /api/check-status
```

Body:

```json
{
  "order_id": "TRX260512100001123456"
}
```

Contoh cURL:

```bash
curl -X POST "https://zannstore.com/api/check-status" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "api_key: API_KEY_RESELLER" \
  -d '{
    "order_id": "TRX260512100001123456"
  }'
```

Contoh response:

```json
{
  "success": true,
  "code": 200,
  "message": "Success get status order data",
  "data": {
    "order_id": "TRX260512100001123456",
    "product_name": "Mobile Legends",
    "variant_name": "86 Diamonds",
    "price": 20000,
    "target_1": "123456789",
    "target_2": "1234",
    "nickname_target": "",
    "status": "Success",
    "ket": "SN123456789",
    "success_at": "2026-05-12 10:20:00"
  }
}
```

Keterangan status:

| Status | Arti |
| --- | --- |
| `Processing` | Pesanan sedang diproses |
| `Success` | Pesanan berhasil |
| `Canceled` | Pesanan gagal/dibatalkan |

Keterangan field:

| Field | Arti |
| --- | --- |
| `ket` | Keterangan transaksi, bisa berisi pesan proses, alasan gagal, atau serial number |
| `success_at` | Waktu transaksi sukses |
| `nickname_target` | Nickname target jika tersedia |

## 💰 6. Membuat Deposit

Endpoint:

```text
POST /api/deposit
```

Body:

```json
{
  "payment_id": 1,
  "amount": 50000
}
```

Keterangan parameter:

| Parameter | Wajib | Arti |
| --- | --- | --- |
| `payment_id` | Ya | ID metode pembayaran deposit |
| `amount` | Ya | Nominal deposit |

Contoh cURL:

```bash
curl -X POST "https://zannstore.com/api/deposit" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "api_key: API_KEY_RESELLER" \
  -d '{
    "payment_id": 1,
    "amount": 50000
  }'
```

Contoh response:

```json
{
  "success": true,
  "code": 200,
  "message": "Request deposit berhasil. Silahkan lakukan pembayaran.",
  "data": {
    "depo_id": "DEPO26051212345",
    "total_bayar": 50888,
    "kode_unik": 888,
    "fee": 0,
    "payment_method": "QRIS",
    "target_payment": "https://domain-payment.com/qris.png",
    "qris_content": null,
    "kadaluarsa": "2026-05-12 13:00:00"
  }
}
```

Keterangan:

| Field | Arti |
| --- | --- |
| `depo_id` | ID deposit |
| `total_bayar` | Total yang harus dibayar |
| `kode_unik` | Kode unik deposit |
| `fee` | Biaya admin/payment |
| `target_payment` | Nomor VA, kode pembayaran, checkout URL, atau link QRIS |
| `qris_content` | Konten QRIS dinamis jika tersedia |
| `kadaluarsa` | Batas waktu pembayaran |

## 🧩 Contoh Implementasi PHP

Contoh sederhana membuat order dari website lain:

```php
<?php

$apiUrl = 'https://zannstore.com/api/order';
$apiKey = 'API_KEY_RESELLER';

$payload = [
    'variant_id' => 123,
    'target_1' => '123456789',
    'target_2' => '1234',
];

$ch = curl_init($apiUrl);
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_POST => true,
    CURLOPT_HTTPHEADER => [
        'Accept: application/json',
        'Content-Type: application/json',
        'api_key: ' . $apiKey,
    ],
    CURLOPT_POSTFIELDS => json_encode($payload),
]);

$response = curl_exec($ch);
curl_close($ch);

$result = json_decode($response, true);

if (($result['success'] ?? false) === true) {
    echo 'Order berhasil dibuat: ' . $result['data']['order_id'];
} else {
    echo 'Order gagal: ' . ($result['message'] ?? 'Unknown error');
}
```

## 🧪 Contoh Implementasi JavaScript

Contoh request dari backend Node.js atau environment yang aman:

```js
const response = await fetch('https://zannstore.com/api/order', {
  method: 'POST',
  headers: {
    'Accept': 'application/json',
    'Content-Type': 'application/json',
    'api_key': 'API_KEY_RESELLER',
  },
  body: JSON.stringify({
    variant_id: 123,
    target_1: '123456789',
    target_2: '1234',
  }),
});

const result = await response.json();

if (result.success) {
  console.log('Order ID:', result.data.order_id);
} else {
  console.log('Error:', result.message);
}
```

Jangan taruh API key di frontend publik. Simpan API key di backend/server.

## 🧰 Testing Mode

Beberapa endpoint mendukung parameter:

```json
{
  "testing": "true"
}
```

Contoh:

```bash
curl -X POST "https://zannstore.com/api/profile" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -H "api_key: API_KEY_RESELLER" \
  -d '{
    "testing": "true"
  }'
```

Testing mode berguna untuk mencoba bentuk response. API key tetap wajib dikirim.

## ⚠️ Error Yang Umum

### 🔑 API Key Tidak Dikirim

Response:

```json
{
  "success": false,
  "code": 401,
  "message": "API Key is required",
  "errors": {
    "api_key": "api_key is required"
  }
}
```

Solusi: kirim header `api_key`.

### 🚫 API Key Salah

Response:

```json
{
  "success": false,
  "code": 401,
  "message": "Invalid API Key",
  "errors": {
    "api_key": "Invalid API Key"
  }
}
```

Solusi:

- Pastikan API key benar.
- Pastikan akun reseller masih aktif.
- Pastikan status user adalah `On`.

### 💸 Saldo Tidak Cukup

Response:

```json
{
  "success": false,
  "code": 401,
  "message": "Insufficient balance",
  "errors": []
}
```

Solusi: deposit saldo terlebih dahulu.

### 💎 Variant Tidak Ditemukan

Response:

```json
{
  "success": false,
  "code": 401,
  "message": "No variant found",
  "errors": []
}
```

Solusi:

- Pastikan `variant_id` benar.
- Pastikan varian masih aktif.
- Ambil ulang data dari `/api/get-variant`.

### 🧾 Order ID Tidak Ditemukan

Response:

```json
{
  "success": false,
  "code": 401,
  "message": "transaction data not found",
  "errors": []
}
```

Solusi: pastikan `order_id` yang dikirim sama dengan response dari endpoint `/order`.

## ✅ Rekomendasi Integrasi

- Simpan `order_id` di database website kamu.
- Jangan menampilkan API key di browser atau aplikasi frontend publik.
- Jalankan request API dari backend.
- Lakukan cek status berkala, misalnya setiap 10 sampai 30 detik.
- Jangan spam endpoint status terlalu sering.
- Selalu handle response gagal agar customer mendapat informasi yang jelas.
- Update daftar produk dan varian secara berkala agar harga tetap terbaru.

## ⚡ Ringkasan Cepat

Header wajib:

```http
api_key: API_KEY_RESELLER
```

Endpoint penting:

```text
POST /api/profile
POST /api/get-product
POST /api/get-variant
POST /api/order
POST /api/check-status
POST /api/deposit
```

Minimal alur jualan:

```text
/get-product + /get-variant -> /order -> /check-status
```
