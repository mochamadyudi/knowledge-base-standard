---
id: review-rules/swift
title: Review rules Swift
type: review-rules
status: proposed
tags: [review-rules, swift, swiftui]
related: [languages/swift]
updated: 2026-12-23
---

# Review rules Swift

Dasar: `general:languages/swift`. Matikan rule di repo dengan ID yang sama dan `severity: off`.

## SWIFT-001 try! atau as!
- severity: major
- files: **/*.swift, !**/Tests/**, !**/*Tests.swift
- pattern: ^(?!\s*(//|\*)).*\b(try|as)!
- message: Bisa crash saat runtime. Pakai `do/catch`, `try`, `as?`, atau `guard`.

## SWIFT-002 Rahasia di UserDefaults
- severity: major
- files: **/*.swift, !**/Tests/**, !**/*Tests.swift
- pattern: ^(?!\s*(//|\*)).*UserDefaults\b.*(token|password|secret|credential)
- flags: i
- message: Simpan token dan password di Keychain.

## SWIFT-003 unchecked Sendable
- severity: minor
- files: **/*.swift, !**/Tests/**, !**/*Tests.swift
- pattern: @unchecked\s+Sendable
- message: Jelaskan lock atau queue yang melindungi state, atau pakai `actor`.

## SWIFT-004 App Transport Security dimatikan
- severity: major
- files: **/*.plist
- pattern: NSAllowsArbitraryLoads\b
- message: Batasi pengecualian ke domain tertentu.

## SWIFT-101 Isolasi dan memori
- severity: major
- files: **/*.swift, !**/Tests/**, !**/*Tests.swift
State UI berada di `@MainActor`, closure yang disimpan tidak membentuk retain cycle, state actor diperiksa ulang setelah `await`, dan tidak ada force unwrap pada data dari luar.
