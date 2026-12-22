---
id: languages/python
title: Standar Python
type: standard
status: proposed
tags: [python, pep8, ruff, uv, mypy, pytest, pydantic, asyncio, fastapi, error-handling]
related: [standards/code-standard, standards/testing, review-rules/python]
updated: 2026-12-23
---

# Standar Python

Pelengkap `general:standards/code-standard`. Prioritas: konvensi repo > domain > dokumen ini. Versi toolchain mengikuti file di repo.

## Toolchain dan format
- `uv` untuk environment dan dependensi, dengan `pyproject.toml` dan `uv.lock`; versi Python di `.python-version`.
- Ruff untuk format dan lint. Type checker mode strict: mypy atau pyright, satu saja per repo.

```toml
[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "S", "ASYNC", "RUF"]

[tool.ruff.lint.per-file-ignores]
"tests/**" = ["S101"]
```

## Struktur proyek
```text
src/<package>/
  <fitur>/       # router, service, repository, model
  config.py
tests/
pyproject.toml
```
- Layout `src/`. Mengimpor modul tidak menjalankan I/O; entry point di `if __name__ == "__main__":` atau script entry.

## Penamaan
- `snake_case` fungsi dan variabel, `PascalCase` kelas, `UPPER_SNAKE_CASE` konstanta, awalan `_` untuk privat.

## Tipe dan data
- Semua fungsi publik punya type hint. Pakai `list[str]`, `X | None`.
- Hindari `Any`; `Protocol` untuk dependensi yang bisa diganti.
- Pydantic di batas sistem, `dataclass(frozen=True, slots=True)` untuk nilai internal.
- Tanpa argumen default yang mutable (`def f(x=[])`).
- `datetime` selalu punya zona waktu: `datetime.now(UTC)`. Uang memakai `int` atau `Decimal`.

## Error handling
- Tangkap exception spesifik; tanpa `except:` polos. `except Exception` hanya di batas teratas dan dicatat.
- Bungkus dengan `raise DomainError(...) from err`.
- Resource memakai `with`.
- `assert` bukan validasi input, karena hilang dengan opsi `-O`.

## Async
- Jangan memanggil I/O blocking di `async def`; pakai library async atau `asyncio.to_thread`.
- `asyncio.TaskGroup` untuk sekumpulan task; `asyncio.timeout` untuk batas waktu.
- `CancelledError` diteruskan setelah cleanup.

## Keamanan
- `subprocess` dengan daftar argumen, tanpa `shell=True`.
- Tanpa `eval`/`exec`, dan tanpa `pickle` untuk data tak dipercaya; YAML dengan `safe_load`.
- Request HTTP keluar selalu diberi `timeout`. Token dibuat dengan `secrets`, bukan `random`.

## Logging
- Modul `logging` atau structlog; `print` hanya untuk keluaran CLI. `logger.exception` di dalam `except`.

## Testing
- pytest dengan fixture dan `parametrize`; `tmp_path` untuk file.

## Sebelum PR
```bash
uv sync --locked
uv run ruff format --check .
uv run ruff check .
uv run mypy .
uv run pytest
```

## Sumber
- https://peps.python.org/pep-0008/
- https://typing.python.org/en/latest/
- https://docs.astral.sh/ruff/
- https://docs.astral.sh/uv/
- https://docs.pytest.org/
- https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/
