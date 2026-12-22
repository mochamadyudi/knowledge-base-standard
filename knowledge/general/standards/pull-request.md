---
id: standards/pull-request
title: Standar pull request / merge request
type: standard
status: proposed
tags: [pull-request, merge-request, pr, mr, template, squash, stacked-pr, draft, merge]
related: [standards/commit, standards/code-review, standards/branching-release]
updated: 2026-12-23
---

# Standar pull request / merge request

Prioritas: konvensi repo > domain > dokumen ini. Contoh domain: `invitations:standard.pull-request`.

## Ukuran
- Satu PR = satu tujuan. Target di bawah 400 baris berubah, tidak termasuk lockfile dan file generated.
- Refactor dipisah dari perubahan perilaku.
- Fitur besar dipecah menjadi slice vertikal atau stacked PR. Merge dari yang paling bawah, lalu retarget PR berikutnya.

## Judul
Sama dengan format commit (`general:standards/commit`), karena menjadi pesan commit saat squash:
`feat(checkin): queue check-ins while offline`.

## Template deskripsi
Simpan sebagai `.github/pull_request_template.md` atau `.gitlab/merge_request_templates/default.md`.

```md
## Ringkasan
<!-- Apa yang berubah bagi pengguna atau sistem -->

## Alasan
<!-- Issue, spec, ADR, atau penyebab bug -->
Closes #

## Perubahan utama
<!-- Area, endpoint, kode error, migrasi, env var baru -->

## Risiko dan rollback
<!-- Data, auth, uang, kompatibilitas; cara membatalkan -->

## Bukti uji
<!-- Perintah dan hasilnya; screenshot untuk perubahan UI -->

## Knowledge
<!-- Dokumen yang diperbarui, atau alasan tidak perlu -->

## Checklist
- [ ] Self-review selesai
- [ ] Format, lint, typecheck, dan uji lulus pada commit ini
- [ ] Uji ditambah untuk perilaku baru atau bug
- [ ] Tidak ada secret atau data pribadi
- [ ] Migrasi kompatibel dengan versi yang sedang berjalan
```

## Alur
1. Rebase ke base branch (umumnya `development`), lalu jalankan pemeriksaan lokal.
2. Buka sebagai **draft** selama masih dikerjakan.
3. Tandai siap review setelah deskripsi lengkap dan CI hijau.
4. Jawab semua komentar. Selama review, tambah commit baru, jangan force push, supaya reviewer melihat selisihnya.
5. Merge bila syarat terpenuhi, lalu hapus branch.

## Syarat merge
- CI hijau pada commit terakhir dan tidak ada `blocker` terbuka.
- Minimal satu approval manusia yang bukan pembuat PR.
- Perubahan auth, uang, data sensitif, atau migrasi direview pemilik area tersebut.

## Metode merge
| PR | Metode |
|---|---|
| Fitur/fix ke `development` | Squash merge |
| Promosi `development` → `staging` → `production` | Merge commit, supaya riwayat antar-branch tetap sama |

## PR dari agen AI
- Agen push dan membuka PR hanya setelah pengguna meminta atau menyetujui.
- Deskripsi menyebut bahwa PR dibuat agen. Hasil uji ditulis apa adanya, termasuk yang gagal atau dilewati.
- Agen tidak pernah me-merge.

## Sumber
- Small CLs: https://google.github.io/eng-practices/review/developer/small-cls.html
