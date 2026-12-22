---
id: review-rules/python
title: Review rules Python
type: review-rules
status: proposed
tags: [review-rules, python]
related: [languages/python]
updated: 2026-12-23
---

# Review rules Python

Dasar: `general:languages/python`. Matikan rule di repo dengan ID yang sama dan `severity: off`.

## PY-001 except polos
- severity: major
- files: **/*.py, !**/tests/**, !**/test_*.py
- pattern: ^\s*except\s*:
- message: Tangkap exception yang spesifik.

## PY-002 subprocess dengan shell
- severity: major
- files: **/*.py, !**/tests/**, !**/test_*.py
- pattern: ^(?!\s*#).*\bshell\s*=\s*True
- message: Rawan command injection. Kirim argumen sebagai list.

## PY-003 Verifikasi TLS dimatikan
- severity: major
- files: **/*.py, !**/tests/**, !**/test_*.py
- pattern: ^(?!\s*#).*\bverify\s*=\s*False
- message: Pasang CA yang benar, jangan mematikan verifikasi TLS.

## PY-004 Deserialisasi tidak aman
- severity: major
- files: **/*.py, !**/tests/**, !**/test_*.py
- pattern: ^(?!\s*#).*(\bpickle\.loads?\(|\byaml\.load\((?!.*SafeLoader))
- message: Pakai JSON atau `yaml.safe_load` untuk data yang tidak dipercaya.

## PY-005 Argumen default mutable
- severity: major
- files: **/*.py, !**/tests/**, !**/test_*.py
- pattern: ^\s*(async\s+)?def\s.*=\s*(\[\]|\{\}|set\(\))\s*[,)]
- message: Pakai `None`, lalu buat objeknya di dalam fungsi.

## PY-006 Datetime tanpa zona waktu
- severity: minor
- files: **/*.py, !**/tests/**, !**/test_*.py
- pattern: ^(?!\s*#).*(\.utcnow\(\)|\bdatetime\.now\(\))
- message: Pakai `datetime.now(UTC)`.

## PY-101 Async Python
- severity: major
- files: **/*.py, !**/tests/**, !**/test_*.py
Tidak ada I/O blocking di `async def`, `CancelledError` diteruskan, dan request keluar punya timeout.
