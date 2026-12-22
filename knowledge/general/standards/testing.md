---
id: standards/testing
title: Standar testing
type: standard
status: proposed
tags: [testing, test, unit-test, integration-test, e2e, coverage, mock, flaky, regression, uji]
related: [standards/code-standard, standards/ci-cd]
updated: 2026-12-23
---

# Standar testing

Alat per bahasa ada di `general:languages/<bahasa>`. Prioritas: konvensi repo > domain > dokumen ini.

## Tingkatan
| Jenis | Menguji | Porsi |
|---|---|---|
| Unit | Aturan bisnis murni | Terbanyak, selesai dalam hitungan milidetik |
| Integrasi | Query, migrasi, cache, handler dengan dependensi nyata | Semua jalur data penting |
| Kontrak | Kesesuaian client-server dengan OpenAPI | Setiap endpoint yang dipakai client |
| E2E | Alur utama pengguna | Sedikit, hanya alur kritis |

## Yang wajib diuji
- Aturan bisnis, perhitungan uang, kuota, dan transisi status.
- Otorisasi: pengguna tanpa izin dan tenant lain ditolak.
- Jalur gagal: input tidak sah, timeout, duplikasi, konflik.
- Setiap bug fix: uji regresi yang gagal sebelum perbaikan.

## Menulis uji
- Nama menyebut kondisi dan hasil: `rejects_expired_token`.
- Susunan arrange, act, assert; satu perilaku per uji.
- Uji perilaku publik, bukan detail internal.
- Kasus serupa memakai table-driven/parameterized test.
- Uji berdiri sendiri: tanpa urutan, tanpa state bersama.
- Waktu, acak, dan ID di-inject. Jangan memakai `sleep`; tunggu kondisinya.

## Mock dan data
- Mock hanya di batas sistem (API eksternal, email, pembayaran). Database memakai instance nyata.
- Fake sederhana lebih baik daripada mock yang memeriksa urutan panggilan.
- Data selalu sintetis, dibuat dengan builder/factory.

## Coverage
- Coverage menunjukkan bagian yang belum diuji, bukan bukti kualitas.
- Target awal 80% untuk aturan bisnis. Tidak ada target global yang memaksa uji tanpa makna.
- Coverage pada kode yang berubah tidak turun tanpa alasan.

## Flaky test
- Uji flaky adalah bug: buat issue, karantina bila mengganggu, dan perbaiki paling lambat satu sprint.
- Jangan menambah retry untuk menutupi race condition.

## Sumber
- https://martinfowler.com/articles/practical-test-pyramid.html
