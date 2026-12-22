---
id: languages/typescript
title: Standar TypeScript
type: standard
status: proposed
tags: [typescript, javascript, ts, nodejs, eslint, prettier, zod, tsconfig, vitest, error-handling]
related: [standards/code-standard, standards/testing, languages/nextjs, review-rules/typescript]
updated: 2026-12-23
---

# Standar TypeScript

Pelengkap `general:standards/code-standard`. Prioritas: konvensi repo > domain > dokumen ini. Versi toolchain mengikuti file di repo.

## Toolchain dan format
- Satu package manager per repo, default pnpm dengan lockfile; versi Node di `.nvmrc` atau `engines`.
- Prettier untuk format, ESLint flat config dengan `typescript-eslint` untuk lint.
- `tsconfig`: `strict: true`. Tambahkan `noUncheckedIndexedAccess` di proyek baru.

## Tipe
- Tanpa `any`. Data tidak dikenal bertipe `unknown`, lalu dipersempit.
- Data dari luar (API, env, form, storage) divalidasi dengan schema (zod), dan tipenya diturunkan dengan `z.infer`.
- Hindari `as` dan `!`. Bila terpaksa, tulis alasannya.
- Pakai discriminated union untuk state, bukan kumpulan field opsional.
- Union literal atau objek `as const` lebih disukai daripada `enum`.
- `import type` untuk impor yang hanya tipe. Return type ditulis eksplisit pada fungsi yang diekspor.

```ts
type LoadState<T> =
  | { status: "loading" }
  | { status: "error"; error: ApiError }
  | { status: "ready"; data: T };
```

## Penamaan dan modul
- `camelCase` nilai dan fungsi, `PascalCase` tipe dan komponen, `UPPER_SNAKE_CASE` konstanta modul.
- Nama file mengikuti repo; proyek baru memakai kebab-case.
- Named export, kecuali framework mewajibkan default export.
- Hindari barrel besar dan impor melingkar.

## Error handling
- Lempar turunan `Error`, bukan string; sertakan `cause` saat membungkus.
- `catch (e)` bertipe `unknown`; persempit dulu.
- Kegagalan yang diharapkan boleh berupa result union supaya pemanggil wajib menanganinya.

## Async
- Setiap promise di-`await`, dikembalikan, atau ditangani; aktifkan `no-floating-promises`.
- Pekerjaan independen memakai `Promise.all`; batasi konkurensi untuk daftar besar.
- Request keluar punya timeout: `AbortSignal.timeout(ms)`.

## Keamanan
- Tanpa `eval` dan tanpa HTML mentah dari pengguna.
- Env dibaca lewat satu modul berschema yang gagal saat start.

## Testing
- Vitest untuk unit, MSW untuk batas HTTP, Testing Library untuk komponen, Playwright untuk E2E.
- Query elemen berdasarkan role atau label, bukan class CSS.

## Sebelum PR
```bash
pnpm install --frozen-lockfile
pnpm exec prettier --check .
pnpm exec eslint .
pnpm exec tsc --noEmit
pnpm test
```

## Sumber
- https://www.typescriptlang.org/tsconfig/
- https://typescript-eslint.io/
- https://google.github.io/styleguide/tsguide.html
