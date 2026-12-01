API Wisata Sulawesi Tengah
RESTful API dan GraphQL untuk pengelolaan data destinasi wisata di Sulawesi Tengah dengan dukungan URI versioning (/v1 dan /v2) serta header versioning (x-api-version).

Cara Menjalankan Project dari Awal
Clone repository ini lalu masuk ke folder project:
git clone https://github.com/MuhammadAndiIshak/api-wisata-sulteng.git
cd api-wisata-sulteng

Pasang dependency yang dibutuhkan (graphql):
npm install

Buat file konfigurasi dan data rahasia secara manual (tidak disertakan di repository demi keamanan):

File .env di folder utama:
TOKEN_SECRET=isi-dengan-kalimat-rahasia-panjang

File data/api-keys.json:
[
{ "client": "Aplikasi Mobile", "key": "sulteng-mobile-7f3a9c21" }
]

File data/users.json (jalankan perintah berikut di terminal):
node buat-user.js editor kaledo2026 editor
node buat-user.js admin admin123 admin

Jalankan server menggunakan Node.js v20.6+:
node --watch --env-file=.env server.js

Daftar Versi API yang Tersedia
REST API v1 (/v1/... atau header x-api-version: 1) (Deprecated)
Menggunakan format data lama dengan field region (nama daerah dalam bentuk teks). Hanya mendukung resource /destinations.

REST API v2 (/v2/... atau header x-api-version: 2) (Aktif / Direkomendasikan)
Menggunakan format data relasional dengan field regionId (angka), mendukung query filter ?regionId=, serta menyediakan endpoint /regions.

GraphQL (/graphql)
Tidak menggunakan nomor versi URL. Evolusi schema dikelola menggunakan direktif @deprecated (field windSpeed digantikan oleh windSpeedKmh pada type Weather).

Jadwal Penghentian Layanan (Sunset)
API v1 berstatus deprecated dan akan dihentikan sepenuhnya pada 30 Juni 2027 (Wed, 30 Jun 2027 00:00:00 GMT), sebagaimana diinformasikan melalui header HTTP Sunset pada setiap response /v1.