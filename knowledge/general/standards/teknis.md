---
id: standards/teknis
title: Standar teknis
type: standard
status: draft
tags: [api, error, pagination, idempotency, waktu, uang, migrasi, testing, stack]
updated: 2026-12-23
---

# Standar teknis

Standar lintas proyek. Detail per stack ada di domain (mis. `simrs:techstack-*`, `invitations:standard.frontend-conventions`).
Sumber: `simrs:standard-api`, `simrs:techstack-overview`, `invitations:standard.error-codes`, `invitations:contract.api`.

## Kontrak dulu
- API baru atau yang berubah ditulis kontraknya dulu (OpenAPI 3.1), baru implementasi.
- Client TypeScript/Dart di-generate dari kontrak bila memungkinkan.
- Perubahan kontrak diklasifikasikan: kompatibel (tambah field/endpoint) atau breaking (butuh versi baru `/api/v2` atau migrasi client).

## Desain API REST
- Base path `/api/v1`, JSON, resource jamak (`/patients`, `/invitations/{id}/guests`).
- Aksi transisi status: sub-resource atau `POST /resource/{id}:aksi`.
- Status HTTP: 400 validasi format · 401 belum login · 403 tidak berwenang · 404 tidak ada (juga milik tenant lain) · 409 konflik state · 422 aturan bisnis ditolak · 502/504 layanan eksternal gagal/timeout.

## Envelope response
Saat ini ada dua bentuk dan keduanya sah di domainnya masing-masing:
- simrs: `{ "data": …, "meta": { "request_id" } }` / `{ "error": { "code", "message", "details" }, "meta" }`.
- invitation: `{ "success", "data", "code", "message" }`.
Satu produk memakai satu bentuk saja. Proyek baru memilih salah satu dan mencatatnya di knowledge domain-nya.

## Kode error
- Format `<PREFIX>-<MODUL/DOMAIN>-<NNN>` (mis. `SIMRS-LAB-004`, `INV-15-001`).
- Didaftarkan di satu tempat (registry/schema), tidak pernah dinomori ulang; kode lama yang tidak dipakai dibiarkan (reserved).
- Pesan untuk pengguna dipetakan dari kode di UI, bukan dari teks backend.

## Pagination, filter, sort
- `?page=1&per_page=20` (maks 100), `?sort=-created_at`, filter eksplisit per field.
- Response list menyertakan total (di `meta` atau setara).

## Idempotency
- POST yang membuat sesuatu bernilai (pendaftaran, pembayaran, order, kirim pesan) menerima `Idempotency-Key`; request ulang dengan key sama → response sama tanpa efek ganda.
- Antrean offline di client memakai idempotency key yang dibuat client.

## Waktu & tanggal
- Simpan timestamp sebagai UTC (`timestamptz`); konversi ke `Asia/Jakarta` di batas (DTO/UI).
- Tanggal bisnis tanpa jam (tanggal layanan, tanggal acara) disimpan sebagai `date` lokal.
- Format pertukaran: ISO-8601.

## Uang
- Simpan sebagai integer satuan terkecil (rupiah → `bigint`), bukan float.
- Service berbasis `yuyuid-core` memakai `typ.Money` (`numeric(18,2)`, decimal); ikuti itu di repo tersebut. Yang dilarang di semua proyek: `float` untuk uang.
- Format tampilan `Rp 12.500` di UI saja.

## Data & migrasi
- Data penting (klinis, transaksi, audit) tidak di-hard-delete: soft delete atau amandemen yang mencatat nilai lama.
- Migrasi skema bersifat expand–contract; tidak ada migrasi yang merusak data saat deploy berjalan.
- Penomoran berurutan (nomor transaksi, antrean) dibuat aman terhadap konkurensi.

## Konfigurasi
- Semua env var divalidasi oleh schema saat start (mis. zod `getEnv`); aplikasi gagal cepat bila config salah.
- Nilai default aman untuk development (mis. SMTP → Mailpit), production wajib eksplisit.

## Versi & dependensi
- Pakai rilis stabil yang masih didukung saat proyek dimulai, lalu kunci: lockfile, `go.mod` (`go` + `toolchain`), `.nvmrc`.
- Image Docker untuk aplikasi dan database memakai tag eksplisit, bukan `latest`.
- Satu package manager per repo (JS: pnpm).

## Pengujian
Strategi lengkap: `general:standards/testing`.
- Aturan bisnis murni ditulis sebagai fungsi tanpa I/O (mis. `<domain>.rules.ts`) dan diuji unit; dipakai bersama oleh UI, backend, dan mock.
- Bug diperbaiki dengan uji regresi yang gagal dulu.
- Uji integrasi memakai container nyata (testcontainers/Docker) atau mock yang mengikuti kontrak; tidak memakai data asli.
- Tes yang butuh layanan eksternal di-skip dengan pesan jelas bila layanan tidak tersedia.

## Logging & observabilitas
- Log terstruktur (JSON) dengan `request_id`; level `error` hanya untuk yang butuh tindakan.
- Metrik dan log terpusat (target: Prometheus + Grafana, Loki).

## Stack baseline
| Lapisan | Pilihan |
|---|---|
| Backend | Go (simrs) |
| Web | Next.js App Router + TypeScript |
| Mobile | Flutter |
| Database | PostgreSQL |
| Cache / queue / realtime | Redis |
| Tooling & MCP | Node.js ≥ 24 (TypeScript dijalankan langsung), `@modelcontextprotocol/sdk` |
Stack per produk ada di knowledge domain-nya; stack yang belum diputuskan ditulis "belum diputuskan".
