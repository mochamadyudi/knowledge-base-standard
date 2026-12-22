---
id: review-rules/typescript
title: Review rules TypeScript dan Next.js
type: review-rules
status: proposed
tags: [review-rules, typescript, nextjs, react]
related: [languages/typescript, languages/nextjs]
updated: 2026-12-23
---

# Review rules TypeScript dan Next.js

Dasar: `general:languages/typescript`, `general:languages/nextjs`. Matikan rule di repo dengan ID yang sama dan `severity: off`.

## TS-001 Pemakaian any
- severity: minor
- files: **/*.ts, **/*.tsx, !**/*.d.ts, !**/*.test.*, !**/*.spec.*
- pattern: ^(?!\s*(//|\*)).*(:\s*any\b|\bas\s+any\b|<any>|\bany\[\])
- message: Pakai tipe spesifik, atau `unknown` lalu persempit.

## TS-002 Pemeriksaan tipe dimatikan
- severity: major
- files: **/*.ts, **/*.tsx, !**/*.d.ts, !**/*.test.*, !**/*.spec.*
- pattern: @ts-(ignore|nocheck)\b
- message: Perbaiki tipenya. Bila terpaksa, pakai `@ts-expect-error` dengan alasan.

## TS-003 eslint-disable tanpa alasan
- severity: minor
- files: **/*.ts, **/*.tsx, !**/*.d.ts, !**/*.test.*, !**/*.spec.*
- pattern: eslint-disable(?!.*\s--\s)
- message: Tulis alasannya: `eslint-disable-next-line <rule> -- <alasan>`.

## TS-004 HTML mentah
- severity: major
- files: **/*.ts, **/*.tsx, !**/*.d.ts, !**/*.test.*, !**/*.spec.*
- pattern: ^(?!\s*(//|\*)).*dangerouslySetInnerHTML
- message: Pastikan isinya bukan input pengguna, atau sudah disanitasi.

## TS-005 eval atau new Function
- severity: major
- files: **/*.ts, **/*.tsx, !**/*.d.ts, !**/*.test.*, !**/*.spec.*
- pattern: ^(?!\s*(//|\*)).*(\beval\(|new Function\()
- message: Jangan mengeksekusi string sebagai kode.

## NEXT-001 Secret dengan prefix NEXT_PUBLIC_
- severity: blocker
- files: 
- pattern: NEXT_PUBLIC_[A-Z0-9_]*(SECRET|PRIVATE|PASSWORD|ACCESS_TOKEN)
- message: Nilai `NEXT_PUBLIC_*` terkirim ke browser. Pindahkan ke env server dan rotasi bila pernah dirilis.

## NEXT-002 revalidateTag satu argumen
- severity: minor
- files: **/*.ts, **/*.tsx, !**/*.d.ts, !**/*.test.*, !**/*.spec.*
- pattern: ^(?!\s*(//|\*)).*\brevalidateTag\(\s*(\"[^\"]*\"|'[^']*'|`[^`]*`|\w+)\s*\)
- message: Di Next.js 16 pakai `revalidateTag(tag, "max")`, atau `updateTag` di Server Action.

## NEXT-003 next/router di App Router
- severity: major
- files: **/app/**/*.ts, **/app/**/*.tsx
- pattern: from\s+[\"']next/router[\"']
- message: Pakai `next/navigation` di App Router.

## NEXT-101 Keamanan Server Action
- severity: blocker
- files: **/*.ts, **/*.tsx, !**/*.d.ts, !**/*.test.*, !**/*.spec.*
Setiap Server Action dan Route Handler yang mengubah data melakukan autentikasi, otorisasi, dan validasi input di dalamnya.

## NEXT-102 Batas server dan client
- severity: major
- files: **/*.ts, **/*.tsx, !**/*.d.ts, !**/*.test.*, !**/*.spec.*
Props ke Client Component hanya berisi data yang boleh dilihat pengguna. Modul berisi secret mengimpor `server-only`. Data per pengguna tidak masuk cache bersama.
