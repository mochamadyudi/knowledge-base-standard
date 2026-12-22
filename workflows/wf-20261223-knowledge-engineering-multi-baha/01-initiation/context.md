# Konteks: knowledge base engineering multi-bahasa

## Tujuan
Menyediakan standar engineering lintas proyek (arsitektur, code standard, review, commit, PR, dan pendukungnya) serta standar per bahasa, yang otomatis ditemukan agen lewat knowledge yuyuid. Berhasil bila dari repo mana pun pencarian topik/bahasa menampilkan dokumen yang tepat dan `yuyuid review` memakai rule bahasa yang sesuai.

## Pemangku Kepentingan
- Pemilik project: pemberi persetujuan di Approval Gate.
- Developer dan agen AI yang memakai yuyuid MCP/CLI.

## Konteks & Sumber
- `~/Mcp/yuyuid-mcp`: engine knowledge (`src/knowledge/kb.ts`), rules (`src/review/rules.ts`), lifecycle (`src/workflow/stages.ts`).
- `~/.yuyuid/knowledge`: KB aktif. `general` berisi 0 dokumen; domain lain `invitations` (60) dan `simrs` (21).
- `~/knowledge/yuyuid-knowledge/knowledge/general`: versi lama (draft, 2026-12-03) `standards/{konvensi-kerja,teknis,keamanan-privasi}`, `glosarium`, `infrastruktur`. Starter review rules merujuk ketiga standar itu, jadi rujukannya sekarang putus.
- `~/knowledge/invitation-knowledge/standards/{pull-request,code-review,release-versioning,frontend-conventions}.md`.
- `~/knowledge/yuyuid-srv-knowledge/standards/go-service-rules.md` (YGO-01..10).
- `~/Mcp/simrs-mcp/knowledge/techstack/{backend-go,mobile-flutter}.md`.
- Riwayat git invitation-service, invitation-web, satusehat-gateway: Conventional Commits, base branch `development`.
- Bahasa yang ditemukan di repo lokal: Go, TypeScript/Next.js, Swift. Rust dan Flutter belum punya repo lokal.

## Batasan
- `general` tidak bisa ditautkan ke folder lain (`linkDomain` menolaknya); dokumennya harus berada di `~/.yuyuid/knowledge/general`.
- Deteksi hanya memilih satu domain + `general`.
- Standar lama dan domain tidak boleh dilanggar: domain boleh lebih ketat, konvensi repo menang.
- Toolchain Go, Rust, Flutter tidak ada di PATH shell ini, jadi contoh kode bahasa itu tidak bisa dikompilasi di sini.

## Asumsi
- Dokumen berbahasa Indonesia, istilah teknis tetap Inggris (mengikuti konvensi-kerja lama).
- "etc" pada bahasa = TypeScript, Kotlin, dan Python.
- "etc" pada topik = branching & rilis, testing, ADR, CI/CD.

## Pertanyaan Terbuka
Tidak memblokir penyusunan; diputuskan di Approval Gate:
1. Lokasi: KB aktif `~/.yuyuid/knowledge/general` (usulan), atau folder kosong `~/Mcp/knowledge-base`?
2. Apakah Kotlin dan Python perlu ikut?
