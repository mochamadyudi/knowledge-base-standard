---
id: review-rules/kotlin
title: Review rules Kotlin dan Android
type: review-rules
status: proposed
tags: [review-rules, kotlin, android]
related: [languages/kotlin]
updated: 2026-12-23
---

# Review rules Kotlin dan Android

Dasar: `general:languages/kotlin`. Matikan rule di repo dengan ID yang sama dan `severity: off`.

## KT-001 Operator !!
- severity: major
- files: **/*.kt, **/*.kts, !**/test/**, !**/androidTest/**
- pattern: ^(?!\s*(//|\*)).*[\w)\]]!!
- message: Bisa melempar NullPointerException. Pakai `?.`, `?:`, atau `requireNotNull` dengan pesan.

## KT-002 GlobalScope
- severity: major
- files: **/*.kt, **/*.kts, !**/test/**, !**/androidTest/**
- pattern: ^(?!\s*(//|\*)).*\bGlobalScope\b
- message: Pakai scope yang umurnya jelas, misalnya `viewModelScope`.

## KT-003 runBlocking
- severity: minor
- files: **/*.kt, **/*.kts, !**/test/**, !**/androidTest/**
- pattern: ^(?!\s*(//|\*)).*\brunBlocking\b
- message: Hanya untuk fungsi `main`. Di Android bisa menyebabkan ANR.

## KT-004 Cleartext traffic diizinkan
- severity: major
- files: AndroidManifest.xml
- pattern: usesCleartextTraffic=\"true\"
- message: Pakai HTTPS. Pengecualian dibatasi lewat network security config.

## KT-101 Coroutine dan state
- severity: major
- files: **/*.kt, **/*.kts, !**/test/**, !**/androidTest/**
`CancellationException` tidak ditelan (termasuk oleh `runCatching`), dispatcher di-inject, dan `MutableStateFlow` tidak diekspos ke luar kelas.
