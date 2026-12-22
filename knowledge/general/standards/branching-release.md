---
id: standards/branching-release
title: "Standar branching, versi, dan rilis"
type: standard
status: proposed
tags: [branch, branching, git-flow, release, rilis, semver, versi, tag, changelog, hotfix, rollback]
related: [standards/commit, standards/pull-request, standards/ci-cd]
updated: 2026-12-23
---

# Standar branching, versi, dan rilis

Prioritas: konvensi repo > domain > dokumen ini. Contoh domain: `invitations:standard.release-versioning`.

## Branch
| Branch | Fungsi |
|---|---|
| `development` | Default; tujuan PR fitur dan fix |
| `staging` | Kandidat rilis yang diuji |
| `production` | Kode yang berjalan di production |

Tidak semua repo punya ketiganya; periksa branch yang ada sebelum membuat PR. Branch permanen dilindungi: tanpa push langsung dan tanpa force push.

## Branch kerja
- Pola: `<type>/<work-id>-<slug>`, misalnya `feat/gh-128-offline-checkin`. Tanpa work ID: `feat/offline-checkin`.
- Type: `feat`, `fix`, `refactor`, `docs`, `test`, `ci`, `chore`, `hotfix`, `release`. Work ID: `general:standards/konvensi-kerja`.
- Slug kebab-case, 2-4 kata.
- Umur branch pendek, idealnya di bawah 3 hari. Fitur panjang di-merge bertahap di balik feature flag.
- Sinkronkan dengan rebase selama branch hanya dipakai sendiri; push ulang memakai `--force-with-lease`.

## Versi
SemVer `MAJOR.MINOR.PATCH`:
- MAJOR: kontrak publik berubah tidak kompatibel.
- MINOR: fitur baru yang kompatibel.
- PATCH: perbaikan yang kompatibel.
- Pra-rilis: `v1.4.0-rc.1`.

Tag memakai awalan `v`, dibuat dari commit yang dirilis, dan tidak pernah dipindah. Kesalahan diperbaiki dengan versi baru.

## Alur rilis
1. Promosikan `development` ke `staging`, uji di sana.
2. Perbarui `CHANGELOG.md` (Added, Changed, Deprecated, Removed, Fixed, Security).
3. Promosikan ke `production`, lalu buat tag dan release note.
4. Pantau error dan metrik setelah deploy.

Artefak yang diuji di staging adalah artefak yang dirilis; jangan build ulang untuk production.

## Hotfix
1. Buat `hotfix/<slug>` dari `production`.
2. Perbaikan minimal ditambah uji regresi, lalu review yang dipercepat, bukan dilewati.
3. Merge ke `production`, naikkan PATCH, tag.
4. Merge balik ke `staging` dan `development` pada hari yang sama.

## Rollback
- Setiap rilis punya cara rollback yang ditulis sebelum deploy.
- Migrasi memakai expand-contract supaya versi aplikasi sebelumnya tetap berjalan.
- Fitur berisiko dirilis di balik flag. Flag punya pemilik dan tanggal penghapusan.

## Sumber
- https://semver.org/
- https://keepachangelog.com/en/1.1.0/
- https://trunkbaseddevelopment.com/
