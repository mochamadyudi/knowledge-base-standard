---
id: index
title: Indeks standar engineering
type: reference
status: proposed
tags: [index, indeks, peta, standar]
updated: 2026-12-23
---

# Indeks standar engineering

Prioritas bila bertentangan: konvensi repo > domain > `general` > panduan generik.

## Proses
| Kebutuhan | Dokumen |
|---|---|
| Work ID, lifecycle, aturan agen, Definition of Done | `general:standards/konvensi-kerja` |
| Merancang sistem dan batas modul | `general:standards/architecture` |
| Mencatat keputusan | `general:standards/adr` |
| Menulis kode | `general:standards/code-standard` |
| API, error, waktu, uang, migrasi | `general:standards/teknis` |
| Keamanan dan data pribadi | `general:standards/keamanan-privasi` |
| Menguji | `general:standards/testing` |
| Commit | `general:standards/commit` |
| Pull request | `general:standards/pull-request` |
| Review | `general:standards/code-review` |
| Branch, versi, rilis, hotfix | `general:standards/branching-release` |
| Pipeline dan deploy | `general:standards/ci-cd` |
| Istilah | `general:glosarium` |

## Bahasa
| Bahasa | Standar | Review rules |
|---|---|---|
| Go | `general:languages/go` | `general:review-rules/go` |
| TypeScript | `general:languages/typescript` | `general:review-rules/typescript` |
| Next.js | `general:languages/nextjs` | `general:review-rules/typescript` |
| Rust | `general:languages/rust` | `general:review-rules/rust` |
| Swift | `general:languages/swift` | `general:review-rules/swift` |
| Flutter dan Dart | `general:languages/flutter` | `general:review-rules/dart` |
| Kotlin dan Android | `general:languages/kotlin` | `general:review-rules/kotlin` |
| Python | `general:languages/python` | `general:review-rules/python` |

Rules lintas bahasa (`GEN-*`) ada di `~/.yuyuid/review-rules/general.md`.

## Menambah bahasa
1. Tulis `languages/<bahasa>` dengan kerangka yang sama: toolchain, struktur, penamaan, tipe, error handling, konkurensi, keamanan, testing, perintah sebelum PR, sumber resmi.
2. Tulis `review-rules/<bahasa>` dengan `type: review-rules` dan filter `files`; cek dengan `yuyuid review rules check <file>`.
3. Tambahkan barisnya di bagian Bahasa.
