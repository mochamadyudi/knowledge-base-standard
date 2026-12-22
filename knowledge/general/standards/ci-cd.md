---
id: standards/ci-cd
title: Standar CI/CD
type: standard
status: proposed
tags: [ci, cd, pipeline, github-actions, gitlab-ci, deploy, quality-gate, supply-chain, docker]
related: [standards/testing, standards/branching-release, standards/keamanan-privasi]
updated: 2026-12-23
---

# Standar CI/CD

Prioritas: konvensi repo > domain > dokumen ini. Perintah per bahasa ada di `general:languages/<bahasa>`.

## Gate pada setiap PR
1. Install dari lockfile tanpa mengubahnya.
2. Cek format.
3. Lint dan typecheck/analisis statis.
4. Uji unit dan integrasi.
5. Build.
6. Scan dependensi dan secret.

Semua gate wajib hijau sebelum merge. Target total di bawah 10 menit; jalankan paralel dan pakai cache.

## Aturan pipeline
- Perintah CI sama dengan perintah lokal (`make`, `pnpm`, `cargo`), jadi kegagalan bisa direproduksi.
- Versi toolchain dibaca dari repo (`go.mod`, `.nvmrc`, `rust-toolchain.toml`), bukan ditulis ulang di workflow.
- Setiap job punya timeout. Run lama pada PR yang sama dibatalkan (`concurrency`).
- Cek yang gagal tidak dinonaktifkan untuk meloloskan merge.

## Keamanan
- `permissions` minimum, default `contents: read`.
- Action pihak ketiga dipin ke commit SHA penuh, dengan komentar versinya.
- Kredensial cloud memakai OIDC berumur pendek bila tersedia.
- Secret hanya dari secret store, tidak dicetak, dan tidak diberikan ke PR dari fork.
- Jangan menjalankan kode PR di `pull_request_target`.
- Input dari PR (judul, nama branch) dimasukkan lewat env var, tidak langsung ke skrip shell.

## Contoh kerangka GitHub Actions
```yaml
on:
  pull_request:
  push:
    branches: [development, staging, production]

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  check:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@<commit-sha> # <versi>
        with:
          persist-credentials: false
```

## Image container
- Multi-stage build, base image dengan tag eksplisit, proses berjalan sebagai non-root.
- Tag image memuat commit SHA; tanpa `latest` di deployment.
- Secret tidak masuk layer atau build arg.

## Deployment
- Image yang sama dipromosikan antar-environment; yang berbeda hanya konfigurasi.
- Migrasi database adalah langkah terpisah sebelum aplikasi baru menerima trafik.
- Deploy production butuh persetujuan manusia.
- Rollout memakai readiness check, dan cara rollback sudah dicoba.

## Sumber
- https://docs.github.com/en/actions/reference/security/secure-use
- https://12factor.net/
