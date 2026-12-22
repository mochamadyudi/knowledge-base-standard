---
id: languages/go
title: Standar Go
type: standard
status: proposed
tags: [go, golang, goroutine, context, error-handling, golangci-lint, gofmt, slog]
related: [standards/code-standard, standards/testing, review-rules/go]
updated: 2026-12-23
---

# Standar Go

Pelengkap `general:standards/code-standard`. Prioritas: konvensi repo > domain > dokumen ini. Versi toolchain mengikuti file di repo.

Untuk service berbasis `yuyuid-core`, aturan YGO-01..YGO-10 di repo `yuyuid-srv-knowledge` (`standards/go-service-rules.md`) menang.

## Toolchain dan format
- `gofmt` dan `goimports` wajib; `golangci-lint` v2 dengan config di repo. Minimal: `errcheck`, `govet`, `ineffassign`, `staticcheck`, `unused`.
- `go.mod` menetapkan versi Go. Tidak ada `replace` ke path lokal di branch bersama.

## Struktur proyek
```text
cmd/<app>/main.go        # wiring dan lifecycle saja
internal/modules/<fitur> # handler, service, repository, model
internal/platform/       # config, database, logger
migrations/
```
- Pakai `internal/` untuk kode yang bukan API publik. Folder `pkg/` tidak diperlukan.
- Hindari package `utils`, `common`, `helpers`; namai menurut isinya.

## Penamaan dan API
- Package: satu kata, huruf kecil. Hindari pengulangan: `billing.Service`, bukan `billing.BillingService`.
- Akronim seragam: `userID`, `HTTPClient`. Getter tanpa awalan `Get`.
- Terima interface kecil, kembalikan tipe konkret. Interface didefinisikan di package pemakai.
- `ctx context.Context` selalu parameter pertama dan tidak disimpan di struct.

## Error handling
- Periksa setiap error. Bungkus dengan konteks: `fmt.Errorf("load invitation %s: %w", id, err)`.
- Teks error huruf kecil tanpa titik, kecuali repo mengirimnya langsung ke client.
- Bandingkan dengan `errors.Is`/`errors.As`, bukan teks atau `==`.
- `panic` hanya untuk kesalahan program saat start; tidak pernah di jalur request.

```go
var ErrNotFound = errors.New("invitation not found")

func (s *Service) Publish(ctx context.Context, id string) error {
	inv, err := s.repo.Find(ctx, id)
	if err != nil {
		return fmt.Errorf("find invitation %s: %w", id, err)
	}
	return s.repo.MarkPublished(ctx, inv.ID)
}
```

## Konkurensi
- Setiap goroutine punya pemilik, cara berhenti, dan jalur error. Pakai `errgroup` untuk sekumpulan pekerjaan.
- Batasi jumlah goroutine dari input pengguna.
- Pengirim yang menutup channel. State bersama dilindungi mutex yang diletakkan di sebelah datanya.
- `http.Client` dan `http.Server` selalu punya timeout; jangan memakai `http.DefaultClient` untuk layanan eksternal.

## Database dan logging
- Transaksi dimulai di service; repository menerima `tx`. Query berparameter.
- `defer rows.Close()` dan periksa `rows.Err()`.
- `log/slog` terstruktur dengan `request_id`; tanpa PII.

## Testing
- Table-driven test dengan `t.Run`; helper memanggil `t.Helper()`.
- `go test -race`. Integrasi memakai testcontainers atau service container.

## Sebelum PR
```bash
test -z "$(gofmt -l .)"
go vet ./...
golangci-lint run
go test -race ./...
go mod tidy -diff
govulncheck ./...
```

## Sumber
- https://go.dev/doc/effective_go
- https://go.dev/wiki/CodeReviewComments
- https://google.github.io/styleguide/go/
- https://github.com/uber-go/guide/blob/master/style.md
- https://go.dev/doc/modules/layout
