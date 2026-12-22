---
id: standards/commit
title: Standar commit message
type: standard
status: proposed
tags: [commit, commit-message, conventional-commits, git, commitlint, breaking-change, co-authored-by]
related: [standards/branching-release, standards/pull-request, standards/konvensi-kerja]
updated: 2026-12-23
---

# Standar commit message

Mengikuti Conventional Commits 1.0.0.

## Format
```text
<type>(<scope>)!: <ringkasan>

<body: mengapa, dan dampaknya>

<footer: Refs #123, BREAKING CHANGE: ...>
```

- `type` wajib; `scope` dianjurkan, berupa modul atau area (`billing`, `checkin`).
- Ringkasan: kalimat perintah bahasa Inggris, huruf kecil, tanpa titik, header maksimal 72 karakter.
- Body dipisah satu baris kosong dan menjelaskan alasan yang tidak terlihat dari diff.
- `!` atau footer `BREAKING CHANGE:` untuk perubahan yang merusak kompatibilitas; jelaskan cara migrasinya.

## Type
| Type | Dipakai untuk | SemVer |
|---|---|---|
| `feat` | Fitur baru | MINOR |
| `fix` | Perbaikan bug | PATCH |
| `perf` | Performa tanpa perubahan perilaku | PATCH |
| `refactor` | Struktur kode, perilaku tetap | - |
| `test` | Uji saja | - |
| `docs` | Dokumentasi saja | - |
| `style` | Format saja | - |
| `build` | Build dan dependensi | - |
| `ci` | Pipeline CI | - |
| `chore` | Lain-lain tanpa dampak kode produk | - |
| `revert` | Membatalkan commit; sebut hash-nya | sesuai isi |

Breaking change pada type apa pun menaikkan MAJOR.

## Contoh
```text
feat(checkin): queue check-ins while offline

Ushers lose signal at the venue entrance. Queue writes locally and
replay them with the same idempotency key.

Refs #128
```

| Hindari | Ganti |
|---|---|
| `update code` | `fix(auth): reject expired refresh token` |
| `chore(changes): changes ai` | `docs(knowledge): add rust standard` |
| `feat: add export and fix login` | Dua commit terpisah |

## Aturan
- Satu commit = satu perubahan logis yang bisa di-build dan di-revert sendiri.
- Tidak ada commit `wip` di PR yang siap direview.
- Periksa `git diff --staged` sebelum commit; pastikan tanpa secret, data pribadi, atau file build.
- Hook tidak dilewati dengan `--no-verify`. Perbaiki penyebabnya.
- Commit yang sudah di-push ke branch bersama tidak ditulis ulang.
- Trailer `Co-Authored-By` dari agen AI dipertahankan.

## Penegakan
- Repo JS/TS: `commitlint` dengan `@commitlint/config-conventional` lewat Husky.
- Repo lain: Lefthook `commit-msg`, atau pemeriksaan judul PR di CI bila memakai squash merge.

## Sumber
- https://www.conventionalcommits.org/en/v1.0.0/
