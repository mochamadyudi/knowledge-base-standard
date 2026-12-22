---
id: standards/adr
title: "Standar ADR (Architecture Decision Record)"
type: standard
status: proposed
tags: [adr, decision, keputusan, arsitektur, template, dokumentasi]
related: [standards/architecture]
updated: 2026-12-23
---

# Standar ADR (Architecture Decision Record)

ADR mencatat satu keputusan penting, alasannya, dan konsekuensinya.

## Kapan ditulis
- Keputusan mahal dibalik: database, framework, pemisahan service, model auth, format kontrak.
- Menyimpang dari standar general atau domain.
- Perdebatan yang sama muncul lagi di review.

Tidak perlu ADR untuk pilihan lokal yang mudah diganti.

## Aturan
- Lokasi: `adrs/NNNN-<slug>.md` di knowledge domain terkait, bernomor urut dan tidak dipakai ulang.
- Satu ADR satu keputusan, idealnya satu halaman.
- ADR yang diterima tidak diubah isinya. Keputusan baru membuat ADR baru dan menandai yang lama `Superseded by ADR-NNNN`.
- Minimal dua alternatif, dengan alasan penolakan yang jujur.
- Direview lewat PR seperti kode.

Status keputusan: `Proposed`, `Accepted`, `Rejected`, `Superseded`.

## Template
```md
# ADR-NNNN <Keputusan dalam satu kalimat>

- Status: Proposed
- Tanggal: YYYY-MM-DD
- Pengambil keputusan: <peran/nama>

## Konteks
Masalah, batasan, dan data yang memaksa keputusan ini.

## Keputusan
Kami memakai ... karena ...

## Alternatif
| Opsi | Kelebihan | Kekurangan | Alasan ditolak |
|---|---|---|---|

## Konsekuensi
Yang membaik, yang memburuk, dan pekerjaan lanjutan.

## Kapan ditinjau ulang
Kondisi terukur yang membuat keputusan ini tidak berlaku lagi.
```

## Sumber
- https://adr.github.io/
