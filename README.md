# UTS Sistem Terdistribusi - Kelompok 04

## Anggota Kelompok:
1. Abdul Hayyi El Nasser (241552010010)
2. Fitri Ambar Sari (241552010023)

## 1. Diagram Arsitektur (Rencana)
*(Gambar diagram akan ditambahkan pada update berikutnya)*
- **Aplikasi**: Database PostgreSQL
- **Ingestion**: Debezium CDC (Change Data Capture)
- **Message Broker**: NATS / Kafka
- **Data Lake**: Hadoop HDFS (Bronze -> Silver -> Gold)
- **Orkestrasi**: Apache Airflow
- **Visualisasi**: Dashboard

## 2. Bagian yang Sudah Berjalan
- Environment OS Linux Debian 13 sudah siap.
- Docker dan Docker Compose sudah terinstal dan berjalan.
- Hadoop 3.3.6 sudah terinstal.
- Inisialisasi repositori Git.

## 3. Bagian yang Belum & Rencana (sampai 10 Desember 2026)
- **Belum**: Setup `docker-compose` untuk PostgreSQL, Debezium, dan NATS.
- **Belum**: Konfigurasi Data Lake (Hadoop) untuk layer Bronze, Silver, Gold.
- **Belum**: Pembuatan DAG Airflow.
- **Kendala**: Keterbatasan waktu dan kompleksitas integrasi komponen.
- **Rencana**: Menyelesaikan setup infrastruktur dasar (Docker) minggu ini, dilanjutkan integrasi pipeline secara bertahap.

## 4. Pembagian Kerja
- **Abdul Hayyi El Nasser**: Setup Infrastruktur (Docker, Database, Hadoop).
- **Fitri Ambar Sari**: Setup Ingestion (Debezium, NATS), Orkestrasi Airflow, dan Dokumentasi.
