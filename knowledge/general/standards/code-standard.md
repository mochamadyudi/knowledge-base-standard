---
id: standards/code-standard
title: Code standard lintas bahasa
type: standard
status: proposed
tags: [code-standard, clean-code, naming, penamaan, formatter, linter, error-handling, komentar, dependency]
related: [standards/architecture, standards/testing, standards/keamanan-privasi]
updated: 2026-12-23
---

# Code standard lintas bahasa

Aturan umum. Detail bahasa ada di `general:languages/<bahasa>`. Prioritas: konvensi repo > domain > dokumen ini.

## Format dan lint
- Formatter resmi bahasa dipakai tanpa debat gaya; CI menolak kode yang belum diformat.
- Linter berjalan di CI. Pengecualian ditulis di baris terkait, menyebut nama rule dan alasannya.
- Reformat massal dipisah dari perubahan perilaku.

## Penamaan
- Nama menjelaskan maksud, bukan tipe: `activeGuests`, bukan `guestArray`.
- Boolean dibaca sebagai pernyataan: `isPaid`, `hasAccess`, `canPublish`.
- Fungsi memakai kata kerja. Satuan masuk nama bila tipenya tidak menjelaskan: `timeoutMs`.
- Satu konsep memakai satu istilah di seluruh kode; ikuti glosarium domain.
- Identifier berbahasa Inggris, kecuali istilah domain baku.

## Fungsi dan modul
- Satu fungsi mengerjakan satu hal pada satu tingkat abstraksi.
- Tangani kasus gagal lebih dulu (early return), hindari nesting dalam.
- Hindari parameter boolean yang mengubah perilaku; pakai dua fungsi atau opsi bernama.
- Efek samping terlihat dari nama atau tipe. Hindari state global yang bisa berubah.
- Duplikasi kecil lebih baik daripada abstraksi yang salah.

## Tipe dan data
- Buat keadaan tidak sah tidak bisa direpresentasikan: enum, union, atau newtype, bukan kombinasi flag dan string.
- Validasi di batas sistem, lalu pakai tipe yang sudah tervalidasi di dalam.
- Data tidak berubah secara default.
- Angka dan string bermakna menjadi konstanta bernama.

## Error handling
- Error tidak ditelan. Tangani, tambahkan konteks lalu teruskan, atau catat sekali di batas teratas.
- Jangan mencatat dan meneruskan error yang sama; hasilnya log ganda.
- Bedakan error yang diharapkan (validasi, tidak ditemukan, konflik) dari bug.
- Crash (`panic`, `unwrap`, `!`) hanya untuk pelanggaran invariant, bukan input pengguna.
- Kode error dan status HTTP: `general:standards/teknis`.

## Komentar dan dokumentasi
- Komentar menjelaskan **mengapa**, bukan mengulang kode.
- API publik library punya doc comment: perilaku, error, dan contoh.
- `TODO` menyertakan nomor issue: `TODO(#123): ...`.
- Kode mati dihapus, bukan dikomentari.

## Dependensi
- Tambah dependensi bila biayanya lebih kecil daripada menulis dan merawat sendiri. Periksa pemeliharaan, lisensi, ukuran, dan kerentanan.
- Lockfile di-commit untuk aplikasi. Update dependensi berjalan di PR sendiri.

## Kode dari agen AI
- Standarnya sama dengan kode manusia; pembuat PR bertanggung jawab atas isinya.
- Verifikasi API dan versi library ke dokumentasi atau source yang terpasang, bukan dari ingatan.
- Perubahan sebatas permintaan; temuan lain dilaporkan terpisah.
