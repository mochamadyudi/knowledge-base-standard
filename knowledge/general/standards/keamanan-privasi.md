---
id: standards/keamanan-privasi
title: "Keamanan & privasi data"
type: standard
status: draft
tags: [security, privacy, pii, phi, secret, log, auth, audit]
updated: 2026-12-23
---

# Keamanan & privasi data

Aturan minimum untuk semua proyek. Domain boleh lebih ketat (mis. `simrs:standard-security-privacy` untuk data pasien), tidak boleh lebih longgar.
Sumber: `simrs:standard-security-privacy`, `invitations:standard.frontend-conventions`, `invitations:feature.workspaces-teams`, konfigurasi yuyuid.

## Rahasia & kredensial
- Kredensial (password, token, API key, termasuk password SMTP dan database) hanya di `~/.<proyek>/.env` (izin 600, mis. `~/.yuyuid/.env`, `~/.simrs/.env`) atau secret manager.
- Tidak pernah di repo, artefak, knowledge, issue, PR, log, atau output agen.
- Secret server tidak pernah dikirim ke frontend/mobile. Di Next.js: tidak pernah memakai prefix `NEXT_PUBLIC_` untuk secret.
- Rotasi bila pernah bocor atau tercetak; anggap secret yang tercetak sudah bocor.

## Data pribadi (PII)
- PII: nama + data lain yang mengidentifikasi, NIK, nomor HP, email, alamat, tanggal lahir, foto, nomor kartu asuransi/BPJS, data tamu undangan.
- Data kesehatan (PHI) adalah PII kategori spesifik: perlakuan paling ketat.
- Kumpulkan hanya yang perlu; simpan selama perlu (UU PDP No. 27/2022).

## Logging
- Jangan log body request/response yang berisi PII, PHI, atau kredensial. Log ID, kode error, dan `request_id`.
- Mask identitas bila terpaksa tampil: `3201********0001`.
- Pesan error ke pengguna tidak membocorkan detail internal (stack trace, query, path server).

## Data di development & testing
- Development, staging, tes, artefak, dan contoh di dokumen memakai data sintetis atau hasil anonimisasi, bukan salinan produksi.
- Email di development dikirim ke Mailpit, bukan ke alamat nyata.

## Autentikasi & sesi
- Password di-hash dengan Argon2id atau bcrypt; ada kebijakan kunci akun.
- Token akses berumur pendek (≤ 15 menit) + refresh token dengan rotasi dan deteksi reuse.
- Sesi web: cookie `httpOnly` + `Secure`; proteksi CSRF untuk route yang mengubah data.
- 2FA untuk admin dan akses jarak jauh.

## Otorisasi & multi-tenant
- Izin dicek di backend per endpoint; UI hanya menyembunyikan, tidak mengamankan.
- Tenant/workspace diambil dari sesi atau header terverifikasi, tidak pernah dari body request.
- Resource milik tenant lain dijawab 404, bukan 403, agar ID tenant lain tidak bisa ditebak.
- Least privilege: role admin sistem tidak otomatis bisa membaca data sensitif pengguna.

## Audit
- Aksi sensitif (baca/ubah data sensitif, export, perubahan hak akses, transaksi uang) dicatat: siapa, kapan, dari mana, aksi, resource.
- Log audit insert-only; aplikasi tidak bisa mengubah atau menghapusnya.

## Validasi input & query
- Validasi semua input di batas sistem (schema: zod/validator) — panjang, format, rentang.
- Query database selalu berparameter; tidak ada penggabungan string SQL.
- URL dari pengguna lewat allowlist schema (skema `https`, domain diizinkan).

## Integrasi eksternal
- Webhook/endpoint integrasi diverifikasi (signature, mTLS, atau allowlist IP).
- Panggilan keluar punya timeout dan retry dengan backoff; kegagalan pihak ketiga tidak membocorkan secret dalam error.

## Email & notifikasi
- Push notification, isi antrean/display publik, dan payload job tidak berisi PII/PHI.
- SMTP production wajib membatasi domain penerima (`SMTP_ALLOWED_DOMAINS`) dan memakai App Password, bukan password akun.

## Checklist review keamanan
1. Endpoint baru punya cek izin dan scope tenant/pemilik data?
2. Ada PII, PHI, atau secret yang bocor ke log, error, cache, atau response?
3. Aksi sensitif tercatat di audit?
4. Input divalidasi dan query berparameter?
5. Data penting tidak di-hard-delete?
6. Secret tidak ter-commit dan tidak terkirim ke client?
