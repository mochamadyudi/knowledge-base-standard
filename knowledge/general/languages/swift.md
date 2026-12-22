---
id: languages/swift
title: Standar Swift
type: standard
status: proposed
tags: [swift, swiftui, ios, macos, xcode, actor, concurrency, sendable, optional, error-handling]
related: [standards/code-standard, standards/testing, review-rules/swift]
updated: 2026-12-23
---

# Standar Swift

Pelengkap `general:standards/code-standard`. Prioritas: konvensi repo > domain > dokumen ini. Versi toolchain mengikuti file di repo.

## Toolchain dan format
- Swift 6 language mode untuk target baru, sehingga data race diperiksa saat compile.
- `swift format` bawaan toolchain, config `.swift-format` di repo. SwiftLint opsional.
- Swift Package Manager untuk dependensi; `Package.resolved` di-commit untuk aplikasi.

## Struktur proyek
```text
Sources/<App>Core/   # model, service, aturan bisnis; tanpa UI
Sources/<App>/       # SwiftUI: Features/<fitur>/{View,Model}
Tests/<App>CoreTests/
```
- Core tidak mengimpor SwiftUI, AppKit, atau UIKit.
- Akses `private` secara default; `public` hanya untuk API modul.

## Penamaan dan API
- Kejelasan di tempat pemakaian lebih penting daripada singkat: `remove(at: index)`.
- Fungsi dengan efek samping memakai kata kerja (`sort()`); tanpa efek memakai bentuk hasil (`sorted()`).
- Boolean dibaca sebagai pernyataan: `isEmpty`, `canPublish`.
- Protokol kemampuan berakhiran `-able`/`-ible`/`-ing`; selain itu kata benda.

## Tipe dan optional
- `struct` dan `enum` secara default. `final class` bila butuh identitas atau berbagi state.
- Enum dengan associated value untuk state layar.
- Tanpa force unwrap (`!`), `try!`, dan `as!` di kode produksi. Pakai `guard let`, `??`, atau lempar error.
- `let` secara default.

## Error handling
- `throws` dengan enum `Error` yang spesifik; pesan untuk pengguna lewat `LocalizedError` atau mapping di UI.
- `try?` hanya bila kegagalannya memang tidak penting.
- `fatalError` hanya untuk kesalahan program.

## Konkurensi
- `async/await` dan structured concurrency; `Task.detached` hanya dengan alasan.
- State UI berada di `@MainActor`; state bersama lain di dalam `actor`.
- `@unchecked Sendable` butuh komentar yang menjelaskan pelindungnya.
- Setelah `await` di dalam actor, periksa ulang state karena actor reentrant.
- Pekerjaan panjang memeriksa `Task.isCancelled`. Closure yang disimpan memakai `[weak self]` bila membentuk siklus.

## SwiftUI
- View kecil; `body` tanpa efek samping atau pekerjaan berat.
- `@Observable` untuk model, `@State private` untuk state milik view, `@Binding` untuk yang dipinjam.
- `.task` atau `.task(id:)` untuk memuat data, karena otomatis dibatalkan.
- ID di `ForEach` stabil, bukan indeks.
- Dukung Dynamic Type, VoiceOver, dan mode gelap. Teks lewat String Catalog.

## Keamanan
- Token di Keychain, bukan `UserDefaults`.
- App Transport Security tetap aktif.
- `Logger` dengan `privacy: .private` untuk data pengguna.

## Testing
- Swift Testing (`@Test`, `#expect`) untuk uji baru; XCTest untuk UI test.
- Dependensi di-inject lewat initializer.

## Sebelum PR
```bash
swift format lint --strict --recursive Sources Tests
swift build
swift test
```
Proyek Xcode memakai `xcodebuild test -scheme <scheme> -destination <tujuan>`.

## Sumber
- https://www.swift.org/documentation/api-design-guidelines/
- https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/
- https://developer.apple.com/documentation/testing
- https://github.com/swiftlang/swift-format
