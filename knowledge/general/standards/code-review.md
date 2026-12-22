---
id: standards/code-review
title: Standar code review
type: standard
status: proposed
tags: [code-review, review, reviewer, severity, blocker, checklist, feedback, nit, approval]
related: [standards/pull-request, standards/code-standard, standards/keamanan-privasi]
updated: 2026-12-23
---

# Standar code review

Review memastikan kesehatan kode membaik, bukan mengejar kode sempurna. Prioritas: konvensi repo > domain > dokumen ini. Contoh domain yang lebih ketat: `invitations:standard.code-review`.

## Urutan memeriksa
1. **Tujuan**: apakah perubahan ini perlu, dan menyelesaikan masalah yang disebut?
2. **Desain**: tempatnya benar, batas modul terjaga (`general:standards/architecture`)?
3. **Kebenaran**: kasus tepi, konkurensi, kegagalan parsial, data kosong, zona waktu.
4. **Keamanan dan privasi**: checklist di `general:standards/keamanan-privasi`.
5. **Kontrak dan data**: kompatibilitas API, migrasi expand-contract, rollback.
6. **Uji**: apakah gagal bila kodenya salah?
7. **Keterbacaan**: nama, kompleksitas, komentar.
8. **Dokumentasi**: knowledge dan changelog ikut berubah.

Gaya yang sudah diurus formatter/linter tidak dikomentari.

## Severity
Sama dengan `yuyuid review`:

| Severity | Arti | Merge |
|---|---|---|
| `blocker` | Celah keamanan, kebocoran data, data hilang/rusak, crash, kontrak rusak | Tidak boleh sebelum diperbaiki atau di-override manusia dengan alasan tertulis |
| `major` | Bug nyata, konvensi penting dilanggar, uji aturan bisnis tidak ada | Diperbaiki atau diputuskan manusia |
| `minor` | Penyimpangan lokal tanpa dampak pengguna | Tidak memblokir |
| `info` | Catatan atau preferensi (`nit:`) | Tidak memblokir |

## Menulis komentar
Format: `<severity>: <masalah>. <dampak>. <saran>`.

```text
blocker: Query ini tidak memfilter workspace_id. Pengguna bisa membaca tamu workspace lain.
Tambahkan filter dari sesi dan jawab 404.
```

- Komentari kode, bukan orangnya.
- Beri skenario konkret: input atau keadaan apa yang menghasilkan apa.
- Bila tidak yakin, ajukan sebagai pertanyaan.
- Rujuk ID rule atau dokumen bila ada.
- Sebut juga hal yang baik bila patut dicontoh.

## Tanggung jawab
| Reviewer | Pembuat PR |
|---|---|
| Respons pertama maksimal 1 hari kerja | Menjaga PR kecil dan deskripsinya lengkap |
| Membaca semua baris yang ditugaskan | Self-review sebelum meminta review |
| Approve bila kode membaik dan tidak ada blocker | Menjawab setiap komentar dengan perbaikan atau alasan |
| Menyatakan bagian yang tidak diperiksa | Tidak menyetujui PR sendiri |

Beda pendapat diselesaikan berurutan: fakta dan data, dokumen standar, konsistensi dengan kode sekitar, lalu keputusan maintainer. Bila berulang, tulis ADR.

## Review otomatis dan agen
- Jalankan `yuyuid review --local --base development` sebelum membuka PR.
- Agen melaporkan temuan yang sudah diverifikasi ke kode dan menyebut `file:line`.
- Agen tidak meng-approve atau merge; komentar ke PR diposting setelah pengguna setuju.
- Masalah lama di luar diff dicatat terpisah, bukan memblokir PR.

## Sumber
- Google Engineering Practices: https://google.github.io/eng-practices/review/
- Conventional Comments: https://conventionalcomments.org/
