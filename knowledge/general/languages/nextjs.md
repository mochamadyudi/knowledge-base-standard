---
id: languages/nextjs
title: Standar Next.js
type: standard
status: proposed
tags: [nextjs, next, react, app-router, server-component, server-action, cache, frontend, error-handling]
related: [standards/code-standard, standards/testing, languages/typescript, review-rules/typescript]
updated: 2026-12-23
---

# Standar Next.js

Pelengkap `general:standards/code-standard`. Prioritas: konvensi repo > domain > dokumen ini. Versi toolchain mengikuti file di repo.

Berlaku untuk App Router, Next.js 16. Aturan TypeScript umum ada di `general:languages/typescript`. Untuk versi lain, baca dokumentasi versi yang terpasang sebelum memakai API-nya.

## Khusus Next.js 16
- `middleware.ts` menjadi `proxy.ts` dengan fungsi `proxy`; runtime-nya Node.js.
- `params`, `searchParams`, `cookies()`, `headers()`, dan `draftMode()` asinkron: wajib di-`await`.
- `next lint` dihapus; jalankan ESLint langsung.
- Caching eksplisit lewat `cacheComponents` dan `"use cache"`.
- Setelah mutasi: `updateTag` di Server Action bila pengguna harus langsung melihat hasilnya; `revalidateTag(tag, "max")` bila boleh menyusul.
- Setiap slot parallel route punya `default.js`.

## Struktur
```text
app/                 # routing, layout, loading, error; tipis
src/components/      # UI bersama
src/features/<fitur> # komponen, hook, rules per fitur
src/server/          # data access layer, server-only
```
Repo yang sudah punya struktur sendiri mengikuti strukturnya.

## Server dan Client Component
- Default Server Component. `"use client"` diletakkan sedalam mungkin, hanya untuk state, event, atau API browser.
- Modul berisi secret atau akses database mengimpor `server-only`.
- Props ke Client Component terkirim ke browser: kirim DTO seperlunya, bukan record utuh.
- `useEffect` bukan untuk mengambil data awal atau menghitung state turunan.

## Data dan mutasi
- Akses data lewat data access layer yang memeriksa izin dan mengembalikan DTO.
- Hindari waterfall: request independen berjalan paralel; bagian lambat dibungkus `<Suspense>`.
- Server Action adalah endpoint publik: autentikasi, otorisasi, dan validasi input di dalam setiap action.
- Data per pengguna tidak masuk cache bersama.

```ts
"use server";

export async function renameEvent(input: unknown) {
  const user = await requireUser();
  const { id, name } = renameSchema.parse(input);
  await events.rename({ id, name, ownerId: user.id });
  updateTag(`event:${id}`);
}
```

## Error handling
- `error.tsx` per segmen penting, `not-found.tsx` dengan `notFound()`.
- Kegagalan yang diharapkan pada form dikembalikan sebagai state, bukan dilempar.
- `redirect()` dan `notFound()` bekerja dengan melempar; jangan ditelan `try/catch`.

## Keamanan
- `NEXT_PUBLIC_*` terlihat oleh semua orang; tidak pernah berisi secret.
- Pemeriksaan di `proxy.ts` hanya lapis awal; otorisasi tetap di akses data.
- Token sesi di cookie `httpOnly`, `secure`, `sameSite`.
- Pasang Content Security Policy.

## Performa dan aksesibilitas
- `next/image` dengan dimensi dan `sizes`, `next/font` untuk font.
- Komponen berat yang jarang dipakai dimuat dengan `next/dynamic`.
- Target Core Web Vitals: LCP ≤ 2,5 dtk, INP ≤ 200 ms, CLS ≤ 0,1.
- Elemen semantik, bisa dipakai dengan keyboard, input berlabel; target WCAG 2.2 AA.

## Sebelum PR
Perintah TypeScript, didahului `pnpm exec next typegen`, lalu:
```bash
pnpm exec next build
```

## Sumber
- https://nextjs.org/docs/app
- https://nextjs.org/docs/app/guides/upgrading/version-16
- https://nextjs.org/docs/app/guides/data-security
- https://nextjs.org/docs/app/guides/production-checklist
- https://react.dev/reference/rules
