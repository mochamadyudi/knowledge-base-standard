---
id: standards/architecture
title: Standar arsitektur software
type: standard
status: proposed
tags: [architecture, arsitektur, modular-monolith, layer, clean-architecture, dependency, boundary, c4, resilience]
related: [standards/adr, standards/teknis, standards/keamanan-privasi]
updated: 2026-12-23
---

# Standar arsitektur software

Berlaku lintas bahasa. Prioritas: konvensi repo > domain > dokumen ini. Struktur folder per bahasa ada di `general:languages/<bahasa>`.

## Prinsip
1. **Mulai dari modular monolith.** Pecah menjadi service hanya bila ada alasan terukur: skala berbeda, siklus rilis berbeda, atau isolasi keamanan. Catat keputusannya sebagai ADR (`general:standards/adr`).
2. **Pisahkan per fitur/domain dulu**, baru per lapisan di dalamnya.
3. **Dependensi mengarah ke dalam**: transport dan database bergantung pada aturan bisnis, bukan sebaliknya.
4. **Satu data punya satu pemilik.** Modul lain membaca lewat interface atau event, tidak dengan query langsung ke data modul lain.
5. **Pilih yang sederhana.** Abstraksi dibuat saat ada kebutuhan kedua yang nyata, bukan untuk jaga-jaga.

## Lapisan
| Lapisan | Tanggung jawab | Tidak boleh |
|---|---|---|
| Transport (handler, controller, UI) | Parse, validasi bentuk, auth, mapping response | Aturan bisnis, query |
| Application/service | Use case, transaksi, orkestrasi | Tahu detail HTTP atau widget |
| Domain | Entitas dan aturan bisnis murni | I/O, framework |
| Infrastructure/repository | Database, cache, API eksternal | Memutuskan aturan bisnis |

Modul kecil boleh menggabungkan application dan domain. Jangan membuat lapisan yang hanya meneruskan panggilan.

## Batas modul
- Modul mengekspos API publik kecil; sisanya privat (`internal/`, `pub(crate)`, `internal`, barrel terbatas).
- Tidak ada dependensi melingkar.
- Interface didefinisikan di sisi pemakai, sekecil yang dipakai.
- Tipe database dan DTO API tidak dipakai sebagai model domain bila bentuknya mulai berbeda.

## Komunikasi
- Sinkron bila pemanggil butuh hasilnya sekarang; asinkron (event/queue) bila tidak.
- Event yang harus konsisten dengan database ditulis lewat **transactional outbox**.
- Consumer idempotent, karena pengiriman bisa lebih dari sekali.
- Tidak ada panggilan jaringan di dalam transaksi database.

## Ketahanan
- Semua panggilan keluar punya timeout.
- Retry hanya untuk operasi idempotent, dengan exponential backoff, jitter, dan batas percobaan.
- Tentukan perilaku saat dependensi mati: fail-closed untuk auth dan rate limit keamanan, degradasi untuk fitur pelengkap.
- Proses berhenti dengan graceful shutdown; sediakan health (liveness) dan ready (readiness) terpisah.

## Frontend dan mobile
- Pisahkan state server (cache data API), state UI, dan state form.
- Aturan bisnis berada di modul murni, bukan di komponen/widget/view.
- Client tidak dipercaya: izin dan kuota ditegakkan di backend.

## Dokumentasi arsitektur
- Minimal diagram C4 level Context dan Container, sebagai Mermaid di repo.
- Setiap keputusan yang mahal dibalik punya ADR.

## Checklist review arsitektur
1. Siapa pemilik data ini, dan adakah modul lain yang menulisnya?
2. Apakah arah dependensi benar dan tanpa siklus?
3. Apa yang terjadi saat dependensi lambat, mati, atau mengirim data ganda?
4. Bisakah perubahan ini di-rollback?
5. Apakah kompleksitas tambahan punya alasan yang ada sekarang?

## Sumber
- C4 model: https://c4model.com/
- Twelve-Factor App: https://12factor.net/
- Monolith First: https://martinfowler.com/bliki/MonolithFirst.html
