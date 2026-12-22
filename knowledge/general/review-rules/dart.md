---
id: review-rules/dart
title: Review rules Flutter dan Dart
type: review-rules
status: proposed
tags: [review-rules, dart, flutter]
related: [languages/flutter]
updated: 2026-12-23
---

# Review rules Flutter dan Dart

Dasar: `general:languages/flutter`. Matikan rule di repo dengan ID yang sama dan `severity: off`.

## DART-001 Rahasia di SharedPreferences
- severity: major
- files: **/*.dart, !**/*.g.dart, !**/*.freezed.dart, !**/test/**, !**/integration_test/**
- pattern: ^(?!\s*(//|\*)).*\.setString\(\s*['\"][^'\"]*(token|password|secret)
- flags: i
- message: Simpan token dan password di `flutter_secure_storage`.

## DART-002 catch kosong
- severity: major
- files: **/*.dart, !**/*.g.dart, !**/*.freezed.dart, !**/test/**, !**/integration_test/**
- pattern: ^(?!\s*(//|\*)).*\bcatch\s*\(\w+(,\s*\w+)?\)\s*\{\s*\}
- message: Error tertelan. Tangani atau laporkan.

## DART-003 Sertifikat tidak sah diterima
- severity: major
- files: **/*.dart, !**/*.g.dart, !**/*.freezed.dart, !**/test/**, !**/integration_test/**
- pattern: ^(?!\s*(//|\*)).*badCertificateCallback\s*=.*=>\s*true
- message: Jangan mematikan verifikasi TLS di kode aplikasi.

## DART-004 Lint dimatikan
- severity: minor
- files: **/*.dart, !**/*.g.dart, !**/*.freezed.dart, !**/test/**, !**/integration_test/**
- pattern: //\s*ignore(_for_file)?:
- message: Pastikan alasannya ditulis di komentar.

## DART-101 Siklus hidup widget
- severity: major
- files: **/*.dart, !**/*.g.dart, !**/*.freezed.dart, !**/test/**, !**/integration_test/**
Controller dan subscription ditutup di `dispose`, `context.mounted` diperiksa setelah `await`, dan `build` tidak melakukan I/O.
