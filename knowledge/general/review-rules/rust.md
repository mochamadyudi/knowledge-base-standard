---
id: review-rules/rust
title: Review rules Rust
type: review-rules
status: proposed
tags: [review-rules, rust, cargo]
related: [languages/rust]
updated: 2026-12-23
---

# Review rules Rust

Dasar: `general:languages/rust`. Matikan rule di repo dengan ID yang sama dan `severity: off`.

## RUST-001 unwrap di kode produksi
- severity: minor
- files: **/*.rs, !**/tests/**, !**/benches/**, !**/examples/**
- pattern: ^(?!\s*(//|\*)).*\.unwrap\(\)
- message: Tangani dengan `?`, atau `expect` yang menjelaskan invariant. Abaikan bila berada di modul `#[cfg(test)]`.

## RUST-002 Sisa todo atau dbg
- severity: major
- files: **/*.rs, !**/tests/**, !**/benches/**, !**/examples/**
- pattern: ^(?!\s*(//|\*)).*\b(todo|unimplemented|dbg)!\(
- message: Selesaikan atau hapus sebelum merge.

## RUST-003 Kode unsafe
- severity: major
- files: **/*.rs, !**/tests/**, !**/benches/**, !**/examples/**
- pattern: ^(?!\s*(//|\*)).*\bunsafe\s*(\{|fn\b|impl\b)
- message: Pastikan ada komentar `// SAFETY:` yang membuktikan invariant, dan bloknya sekecil mungkin.

## RUST-004 Verifikasi sertifikat dimatikan
- severity: major
- files: **/*.rs, !**/tests/**, !**/benches/**, !**/examples/**
- pattern: ^(?!\s*(//|\*)).*danger_accept_invalid_(certs|hostnames)\(true\)
- message: Pasang CA yang benar, jangan mematikan verifikasi TLS.

## RUST-101 Async Rust
- severity: major
- files: **/*.rs, !**/tests/**, !**/benches/**, !**/examples/**
Tidak ada kerja blocking di executor, dan tidak ada guard `std::sync::Mutex` yang dipegang melewati `.await`. Task punya pemilik.
