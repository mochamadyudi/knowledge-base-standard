---
id: review-rules/go
title: Review rules Go
type: review-rules
status: proposed
tags: [review-rules, go, golang]
related: [languages/go]
updated: 2026-12-23
---

# Review rules Go

Dasar: `general:languages/go`. Matikan rule di repo dengan ID yang sama dan `severity: off`.

## GO-001 Error dibandingkan lewat teks
- severity: major
- files: **/*.go, !**/*_test.go
- pattern: ^(?!\s*(//|\*)).*(\.Error\(\)\s*[!=]=|strings\.(Contains|HasPrefix|HasSuffix)\(\s*\w*[eE]rr\w*\.Error\(\))
- message: Pakai `errors.Is` atau `errors.As`, bukan isi teks error.

## GO-002 Error dibungkus tanpa %w
- severity: minor
- files: **/*.go, !**/*_test.go
- pattern: ^(?!\s*(//|\*)).*fmt\.Errorf\(\"[^\"]*%[vs]\"\s*,\s*err\)
- message: Pakai `%w` agar penyebab bisa diperiksa dengan `errors.Is`/`errors.As`, kecuali sengaja disembunyikan.

## GO-003 HTTP client tanpa timeout
- severity: major
- files: **/*.go, !**/*_test.go
- pattern: ^(?!\s*(//|\*)).*\bhttp\.(Get|Post|PostForm|Head)\(|^(?!\s*(//|\*)).*\bhttp\.DefaultClient\b
- message: Pakai `http.Client` dengan `Timeout` dan request ber-context.

## GO-004 panic di kode internal
- severity: major
- files: **/internal/**/*.go, !**/*_test.go
- pattern: ^\s*panic\(
- message: Kembalikan error. `panic` hanya untuk kesalahan program saat start.

## GO-005 Verifikasi TLS dimatikan
- severity: major
- files: **/*.go, !**/*_test.go
- pattern: ^(?!\s*(//|\*)).*InsecureSkipVerify:\s*true
- message: Pasang CA yang benar, jangan mematikan verifikasi TLS.

## GO-006 replace ke path lokal
- severity: major
- files: go.mod
- pattern: =>\s*(\.{1,2}/|/)
- message: `replace` ke folder lokal merusak build di CI dan mesin lain.

## GO-101 Umur goroutine
- severity: major
- files: **/*.go, !**/*_test.go
Setiap goroutine baru punya cara berhenti (context), jalur error, dan batas jumlah. Periksa kebocoran saat request dibatalkan.

## GO-102 Context dan transaksi
- severity: major
- files: **/*.go, !**/*_test.go
`ctx` diteruskan ke semua I/O, transaksi dimulai di service, dan tidak ada panggilan jaringan di dalam transaksi database.
