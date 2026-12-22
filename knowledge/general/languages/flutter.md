---
id: languages/flutter
title: Standar Flutter dan Dart
type: standard
status: proposed
tags: [flutter, dart, widget, riverpod, mobile, android, ios, go_router, error-handling]
related: [standards/code-standard, standards/testing, review-rules/dart]
updated: 2026-12-23
---

# Standar Flutter dan Dart

Pelengkap `general:standards/code-standard`. Prioritas: konvensi repo > domain > dokumen ini. Versi toolchain mengikuti file di repo.

Contoh domain: `simrs:techstack-mobile-flutter`.

## Toolchain dan format
- Versi Flutter dikunci per repo, misalnya dengan FVM. `pubspec.lock` di-commit untuk aplikasi.
- `dart format` dan `flutter analyze` tanpa temuan. Dasar lint `flutter_lints`, dengan `strict-casts`, `strict-inference`, dan `strict-raw-types`.
- File hasil code generation tidak diedit manual.

## Arsitektur
```text
lib/
  core/                # config, network, theme, router
  features/<fitur>/
    data/              # service API, repository, DTO
    domain/            # model dan aturan bisnis
    presentation/      # widget dan view model/notifier
```
- UI membaca state dari view model; view model memanggil repository; repository satu-satunya sumber data.
- State mengalir ke bawah, event ke atas.
- Satu solusi state management per aplikasi; default Riverpod.
- Routing `go_router`, termasuk deep link.

## Penamaan
- File dan folder `snake_case`, tipe `UpperCamelCase`, anggota dan konstanta `lowerCamelCase`.
- Privat dengan awalan `_`. Impor antar-package memakai `package:`.

## Tipe dan null safety
- Hindari `!` dan `dynamic`. Data JSON diubah ke model bertipe di lapisan data.
- `final` secara default; model immutable (`freezed` atau `sealed class`).
- `sealed class` dengan `switch` lengkap untuk state layar.

## Widget
- `const` bila bisa. Pecah menjadi kelas widget, bukan method yang mengembalikan widget.
- `build` tanpa I/O dan tanpa efek samping.
- Controller, subscription, dan focus node ditutup di `dispose`.
- Setelah `await`, periksa `context.mounted` sebelum memakai `BuildContext`.
- Daftar panjang memakai `ListView.builder`; `Key` stabil untuk item yang berpindah.
- Warna dan ukuran dari `ThemeData`; teks dari l10n.

## Error handling dan async
- Repository mengubah exception jaringan menjadi kegagalan bertipe; UI menampilkan loading, kosong, error, dan data.
- Tangkap tipe spesifik (`on DioException catch (e)`), bukan `catch` kosong.
- Future yang sengaja tidak ditunggu ditandai `unawaited(...)`.
- Error global dilaporkan lewat `FlutterError.onError` dan `PlatformDispatcher.instance.onError`.

## Keamanan
- Token di `flutter_secure_storage`, bukan `SharedPreferences`.
- Nilai di `--dart-define` dan aset bisa diekstrak dari aplikasi; jangan berisi secret.
- Push notification tidak memuat data pribadi.

## Testing
- Unit untuk domain dan view model, widget test untuk layar, `integration_test` untuk alur kritis, golden test untuk komponen design system.

## Sebelum PR
```bash
flutter pub get --enforce-lockfile
dart format --output=none --set-exit-if-changed .
flutter analyze
flutter test
```

## Sumber
- https://dart.dev/effective-dart
- https://docs.flutter.dev/app-architecture
- https://docs.flutter.dev/testing/overview
- https://docs.flutter.dev/perf/best-practices
- https://pub.dev/packages/flutter_lints
