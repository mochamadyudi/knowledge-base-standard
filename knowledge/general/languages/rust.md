---
id: languages/rust
title: Standar Rust
type: standard
status: proposed
tags: [rust, cargo, clippy, rustfmt, tokio, unsafe, ownership, error-handling, thiserror, anyhow]
related: [standards/code-standard, standards/testing, review-rules/rust]
updated: 2026-12-23
---

# Standar Rust

Pelengkap `general:standards/code-standard`. Prioritas: konvensi repo > domain > dokumen ini. Versi toolchain mengikuti file di repo.

## Toolchain dan format
- `rust-toolchain.toml` mengunci toolchain; edition terbaru yang stabil untuk crate baru, dan `rust-version` diisi.
- `rustfmt` dengan pengaturan default. Clippy tanpa warning di CI.
- Lint dipusatkan di `Cargo.toml`:

```toml
[lints.rust]
unsafe_code = "forbid"

[lints.clippy]
all = { level = "warn", priority = -1 }
unwrap_used = "warn"
```

Crate yang butuh FFI menurunkan `forbid` menjadi `deny` dan mengizinkannya per modul.

## Struktur proyek
- Aplikasi: `src/main.rs` tipis, logika di `src/lib.rs` supaya bisa diuji.
- Workspace bila ada beberapa crate; versi dependensi di `[workspace.dependencies]`.
- Item privat secara default, lalu `pub(crate)`, baru `pub`.
- `Cargo.lock` di-commit.

## Penamaan dan API
- `snake_case` fungsi dan modul, `UpperCamelCase` tipe, `SCREAMING_SNAKE_CASE` konstanta.
- Konversi: `as_` murah dan meminjam, `to_` mahal, `into_` mengambil kepemilikan.
- Parameter menerima bentuk pinjaman: `&str`, `&[T]`, `&Path`.
- Newtype untuk ID dan satuan. Tipe publik menurunkan `Debug`.
- `#[must_use]` untuk nilai yang tidak boleh diabaikan.

## Error handling
- `Result` dengan `?`. Library memakai enum error (`thiserror`); aplikasi boleh memakai `anyhow` dengan `.context(...)`.
- Tanpa `unwrap()` di kode produksi. `expect("...")` hanya untuk invariant, dengan alasan mengapa pasti berhasil.
- `panic!` menandakan bug, bukan input salah.

```rust
#[derive(Debug, thiserror::Error)]
pub enum LoadError {
    #[error("invitation {0} not found")]
    NotFound(InvitationId),
    #[error("database query failed")]
    Database(#[from] sqlx::Error),
}
```

## Ownership dan performa
- `clone()` harus disengaja; jangan dipakai hanya untuk menenangkan borrow checker.
- Iterator lebih disukai daripada indeks manual.
- Optimasi setelah profiling, pada build `--release`.

## Async dan konkurensi
- Satu runtime per aplikasi, default Tokio.
- Jangan memblokir executor; pakai `spawn_blocking` untuk pekerjaan berat.
- Jangan memegang guard `std::sync::Mutex` melewati `.await`.
- Task punya pemilik (`JoinSet`), dan pembatalan aman di setiap `.await`.

## Unsafe
- Dihindari. Bila perlu: blok sekecil mungkin, dibungkus API aman, komentar `// SAFETY:` yang menjelaskan invariant, dan diuji dengan Miri.

## Testing
- Unit test di `#[cfg(test)] mod tests`, integrasi di `tests/`, contoh di doc test.
- `proptest` untuk parser dan invariant.

## Sebelum PR
```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo test --workspace --all-features --locked
cargo audit
```

## Sumber
- https://rust-lang.github.io/api-guidelines/
- https://doc.rust-lang.org/style-guide/
- https://doc.rust-lang.org/clippy/
- https://doc.rust-lang.org/nomicon/
- https://rustsec.org/
