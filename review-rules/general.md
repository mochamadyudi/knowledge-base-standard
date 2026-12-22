---
type: review-rules
title: Review rules — general (lintas proyek)
---

# Review rules: general

Berlaku di semua domain. Dasar: `general:standards/keamanan-privasi`, `general:standards/teknis`, `general:standards/konvensi-kerja`.

## GEN-SEC-001 Secret tertulis di kode
- severity: blocker
- files: !**/*.test.*, !**/*.spec.*, !**/__mocks__/**, !**/*.example, !**/*.md
- pattern: (password|passwd|secret|api[_-]?key|access[_-]?token|private[_-]?key)["']?\s*[:=]\s*["'][^"'\s]{8,}["']
- flags: i
- message: Nilai rahasia tertulis langsung di kode. Pindahkan ke `.env`/secret manager dan rotasi bila sudah ter-push (general:standards/keamanan-privasi › Rahasia & kredensial).

## GEN-SEC-002 Private key atau token penyedia ter-commit
- severity: blocker
- pattern: -----BEGIN [A-Z ]*PRIVATE KEY-----|\b(ghp|gho|ghs)_[A-Za-z0-9]{30,}|\bglpat-[A-Za-z0-9_-]{20,}|\bsk-ant-[A-Za-z0-9_-]{20,}|\bAKIA[0-9A-Z]{16}\b
- message: Private key atau token GitHub/GitLab/Anthropic/AWS ter-commit. Cabut token itu sekarang juga, lalu hapus dari riwayat.

## GEN-SEC-003 File .env ikut di-commit
- severity: blocker
- files: **/.env, **/.env.*, !**/.env.example, !**/.env.sample
- pattern: ^\s*[A-Z][A-Z0-9_]*\s*=
- message: File `.env` berisi konfigurasi lokal/rahasia dan tidak boleh di-commit. Pakai `.env.example` tanpa nilai rahasia.

## GEN-SEC-004 Query SQL dirangkai dari string
- severity: major
- files: !**/*.md, !**/migrations/**
- pattern: (SELECT|INSERT|UPDATE|DELETE)\b[^;]*["'`]\s*(\+|\$\{)|fmt\.Sprintf\(\s*["'`](SELECT|INSERT|UPDATE|DELETE)
- flags: i
- message: Query dirangkai dengan string/template. Pakai query berparameter (general:standards/keamanan-privasi › Validasi input & query).

## GEN-PRIV-001 Log berisi data pribadi
- severity: major
- files: !**/*.test.*, !**/*.spec.*, !**/*.md
- pattern: (console\.(log|info|warn|error)|logger\.\w+|log\.(Print|Info|Debug|Warn|Error)\w*|slog\.\w+)\(.*\b(password|nik|no_?rm|email|phone|phone_number|no_?hp|alamat|address|token|req\.body|request\.body)\b
- flags: i
- message: Log tampaknya memuat PII/kredensial atau body request. Log hanya ID, kode error, dan request_id (general:standards/keamanan-privasi › Logging).

## GEN-QUAL-001 Sisa debug
- severity: minor
- files: !**/*.test.*, !**/*.spec.*, !**/scripts/**, !**/cli.*, !**/*.md
- pattern: ^\s*(debugger;|console\.log\(|fmt\.Println\(|print\()
- message: Sisa debug. Hapus atau ganti dengan logger terstruktur.

## GEN-QUAL-002 TODO tanpa rujukan issue
- severity: info
- pattern: \b(TODO|FIXME|XXX)\b(?!.*(#\d+|gh-\d+|[A-Z]+-\d+))
- message: TODO/FIXME tanpa nomor issue. Tambahkan rujukan (#123) agar bisa dilacak.

## GEN-TEST-001 Aturan bisnis berubah tanpa uji
- severity: major
Bila MR mengubah aturan bisnis, validasi, perhitungan, atau perbaikan bug, harus ada uji yang ikut berubah/ditambah. Bug fix wajib punya uji regresi (general:standards/teknis › Pengujian). Laporkan bila file uji tidak ikut berubah.

## GEN-DOC-001 Perilaku berubah tanpa update knowledge
- severity: minor
Bila perilaku, kontrak API, atau aturan bisnis berubah, dokumen knowledge terkait diperbarui di MR yang sama dan `version` dinaikkan (general:standards/konvensi-kerja › Definition of Done).

## GEN-API-001 Kontrak API berubah
- severity: major
Endpoint baru/berubah harus mengikuti kontrak (OpenAPI) dulu: status HTTP sesuai standar, kode error terdaftar dan tidak dinomori ulang, pagination `page/per_page`, `Idempotency-Key` untuk POST bernilai. Tandai perubahan yang breaking (general:standards/teknis).

## GEN-DATA-001 Waktu, uang, dan hapus data
- severity: major
Timestamp disimpan UTC dan dikonversi di batas; uang disimpan sebagai integer (bigint rupiah), bukan float; data penting (klinis, transaksi, audit) tidak di-hard-delete; migrasi expand–contract (general:standards/teknis).

## GEN-AUTH-001 Otorisasi dan tenant
- severity: blocker
Endpoint baru wajib cek izin di backend. Tenant/workspace diambil dari sesi, bukan dari body request; data tenant lain dijawab 404 (general:standards/keamanan-privasi › Otorisasi & multi-tenant).
