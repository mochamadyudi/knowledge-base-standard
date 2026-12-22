---
id: languages/kotlin
title: Standar Kotlin dan Android
type: standard
status: proposed
tags: [kotlin, android, jetpack-compose, coroutine, flow, gradle, ktlint, detekt, error-handling]
related: [standards/code-standard, standards/testing, review-rules/kotlin]
updated: 2026-12-23
---

# Standar Kotlin dan Android

Pelengkap `general:standards/code-standard`. Prioritas: konvensi repo > domain > dokumen ini. Versi toolchain mengikuti file di repo.

## Toolchain dan format
- Gradle Kotlin DSL, version catalog `gradle/libs.versions.toml`, dan Gradle Wrapper di-commit.
- Gaya resmi: `kotlin.code.style=official`. ktlint untuk format, detekt untuk analisis statis, Android Lint untuk aplikasi Android.

## Struktur
- Package per fitur. Aplikasi besar dipecah menjadi modul Gradle `:core:*` dan `:feature:*`; antar-feature tidak saling bergantung.
- Lapisan Android: UI → domain (opsional) → data. Repository adalah sumber kebenaran.
- `internal` untuk detail modul.

## Penamaan dan tipe
- `UpperCamelCase` tipe, `lowerCamelCase` fungsi dan properti, `UPPER_SNAKE_CASE` untuk `const val`.
- Fungsi composable yang menghasilkan UI memakai `UpperCamelCase`.
- `val` dan koleksi read-only secara default; `data class` untuk data, `sealed interface` untuk state, `value class` untuk ID.
- Tanpa `!!`; pakai `?.`, `?:`, atau `requireNotNull` dengan pesan. Nilai dari Java diberi tipe nullability eksplisit.

## Error handling
- `require` untuk argumen, `check` untuk state.
- Kegagalan yang diharapkan berupa sealed result; exception untuk hal yang tidak terduga.
- `CancellationException` tidak boleh ditelan. Hati-hati `runCatching` di fungsi `suspend`, karena ikut menangkapnya.

## Coroutine dan Flow
- Tanpa `GlobalScope`; pakai scope berumur jelas seperti `viewModelScope`.
- Dispatcher di-inject. Fungsi `suspend` aman dipanggil dari main thread.
- `runBlocking` hanya di `main` dan uji lama; uji baru memakai `runTest`.
- Ekspos `StateFlow` read-only, simpan `MutableStateFlow` privat.
- UI mengumpulkan state dengan `collectAsStateWithLifecycle`.

## Jetpack Compose
- State hoisting: composable menerima state dan mengirim event.
- Composable tanpa efek samping; efek masuk `LaunchedEffect` atau `DisposableEffect`.
- `Modifier` sebagai parameter opsional pertama. `key` stabil di lazy list.
- Teks dari string resource; sediakan content description.

## Keamanan
- Secret tidak di `BuildConfig` atau resource. Kunci kriptografi di Android Keystore.
- Komponen `exported` hanya bila perlu, dengan validasi intent. Cleartext traffic dimatikan.

## Testing
- `kotlinx-coroutines-test` untuk coroutine, Turbine untuk Flow, Compose UI Test untuk layar. Fake lebih disukai daripada mock.

## Sebelum PR
Nama task mengikuti plugin di repo; umumnya:
```bash
./gradlew ktlintCheck detekt
./gradlew test
./gradlew lint assembleDebug   # Android
```

## Sumber
- https://kotlinlang.org/docs/coding-conventions.html
- https://developer.android.com/topic/architecture
- https://developer.android.com/kotlin/coroutines/coroutines-best-practices
