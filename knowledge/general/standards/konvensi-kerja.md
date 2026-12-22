---
id: standards/konvensi-kerja
title: Konvensi kerja tim
type: standard
status: draft
tags: [konvensi, git, commit, branch, pr, workflow, dod]
updated: 2026-12-23
---

# Konvensi kerja tim

Berlaku untuk semua proyek. Konvensi repo produk (README, lint config, kode tetangga) mengalahkan dokumen ini; dokumen ini mengalahkan panduan generik.
Sumber: `simrs:` context/references/work-ids, context/workspace, AGENTS.md; lifecycle yuyuid.

## Bahasa
- Dokumen di `general` dan diskusi tim: Bahasa Indonesia.
- Identifier kode, nama tool, perintah, path, dan istilah teknis baku tetap ditulis persis (biasanya Inggris).
- Ikuti bahasa knowledge domain yang sudah ada (simrs: Indonesia, invitation: Inggris). Jangan mencampur dua bahasa dalam satu dokumen.

## Work ID
Setiap pekerjaan punya work ID yang menamai branch, worktree, dan folder artefak.

| Bentuk | Kapan | Contoh |
|---|---|---|
| `gh-<nomor>` | Ada issue GitHub | `gh-128` |
| `poc-<nnnn>-<slug>` | Tanpa issue | `poc-0004-cuti-dokter` |
| `pr-<nomor>` | Review atau perbaikan PR | `pr-57` |
| `release-<versi>` | Rilis | `release-1.4.0` |

## Branch, commit, dan pull request
Detailnya ada di dokumen masing-masing, tidak disalin ke sini:
- Branch, promosi antar-environment, versi, dan rilis: `general:standards/branching-release`.
- Pesan commit: `general:standards/commit`.
- Pull request: `general:standards/pull-request`.
- Review: `general:standards/code-review`.

Tidak pernah commit langsung ke branch default. Jangan commit file `.env`, kredensial, dump data, atau artefak build.

## Alur kerja (lifecycle)
- Pekerjaan non-trivial memakai lifecycle yuyuid: profil `full` (11 tahap) untuk fitur besar, lintas modul, atau data sensitif; profil `quick` (1,2,3,4,7,10,11) untuk perubahan kecil-menengah yang jelas.
- Perbaikan typo dan bug kecil dengan penyebab jelas tidak perlu lifecycle.
- Tidak ada eksekusi sebelum Approval Gate disetujui manusia.

## Agen AI
- Agen hanya mengedit worktree atau folder kerja yang ditentukan, tidak pernah checkout pengguna.
- Agen tidak melakukan force push, `reset --hard`, `stash`, atau menghapus artefak tanpa izin.
- Agen bertanya dulu sebelum push, membuka PR, berkomentar di GitHub, mengirim email di production, atau tindakan lain yang keluar dari mesin.
- Skrip sementara dan dump masuk folder temp, bukan repo.

## Definition of Done
1. Kriteria penerimaan terpenuhi dengan bukti.
2. Tes, typecheck, dan lint lulus.
3. Ada uji regresi untuk bug yang diperbaiki dan untuk aturan bisnis yang diubah.
4. Knowledge yang terdampak diperbarui di commit yang sama (naikkan `version`).
5. Direview (manusia atau reviewer agen untuk perubahan berisiko).

## Penulisan dokumen & knowledge
- Satu fakta di satu tempat; tautkan ke pemiliknya dengan `id`, jangan menyalin.
- Kalimat pendek dan lengkap, tanpa basa-basi.
- Kode, perintah, path, nama tool, angka ditulis persis.
- Bila tidak diketahui, tulis "belum didokumentasikan" — jangan mengarang kode error, endpoint, atau aturan.
- Status dokumen: `verified` (sesuai kode/keputusan), `proposed` (target, belum ada), `draft` (belum direview), `deprecated`, `reference` (rangkuman sumber luar, cek ulang ke sumber resmi).
