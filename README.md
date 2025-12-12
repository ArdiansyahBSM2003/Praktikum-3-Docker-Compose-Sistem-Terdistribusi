# Proyek Go Docker Compose

Proyek ini mendemonstrasikan aplikasi Go sederhana yang dikemas dengan Docker dan diorkestrasi dengan Docker Compose. Proyek ini mencakup k6 untuk pengujian beban (load testing).

## Struktur Proyek

- `app/`: Berisi kode sumber aplikasi Go dan Dockerfile.
- `k6/`: Berisi skrip pengujian beban k6.
- `docker-compose.yaml`: Mendefinisikan layanan (aplikasi Go dan k6).
- `docker-compose.dev.yaml`: Override untuk pengembangan (misalnya, port yang berbeda).

## Prasyarat

- Docker
- Docker Compose

## Menjalankan Aplikasi

Untuk menjalankan aplikasi dalam mode produksi:

```bash
docker-compose up -d
```

Aplikasi akan tersedia di `http://localhost:8080`.

## Pengembangan

Untuk menjalankan dalam mode pengembangan (menggunakan file override):

```bash
docker-compose -f docker-compose.yaml -f docker-compose.dev.yaml up --build
```

## Pengujian Beban dengan k6

Proyek ini mencakup k6 untuk pengujian beban. Untuk menjalankan pengujian beban:

```bash
docker-compose --profile test up k6
```

Ini akan mengeksekusi skrip yang terletak di `k6/script.js` terhadap aplikasi yang sedang berjalan.

## Kesiapan Produksi

- **Multi-stage Dockerfile**: Dockerfile menggunakan build multi-stage untuk membuat image akhir yang kecil dan aman.
- **Non-root User**: Aplikasi berjalan sebagai pengguna non-root di dalam container.
- **Graceful Shutdown**: (Akan diimplementasikan di main.go)
- **Structure**: Folder yang terorganisir untuk kode dan pengujian.
