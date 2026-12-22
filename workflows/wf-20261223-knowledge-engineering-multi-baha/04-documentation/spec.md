# Spesifikasi knowledge engineering multi-bahasa

## Ringkasan
Menambah 29 dokumen ke domain `general`: 4 standar lama yang dipulihkan, 9 dokumen proses, 8 standar bahasa, 7 berkas review rules, dan 1 indeks.

## Kebutuhan
FR-1..FR-5, NFR-1..NFR-4, dan AC-1..AC-7 di `requirements/requirements.md`.

## Rencana
Task T1..T6 di `planning/plan.md`.

## Desain Ringkas
Struktur di `~/.yuyuid/knowledge/general/`:

| Folder | Dokumen |
|---|---|
| `/` | `index`, `glosarium` |
| `standards/` | `konvensi-kerja`, `teknis`, `keamanan-privasi`, `architecture`, `code-standard`, `code-review`, `commit`, `pull-request`, `branching-release`, `testing`, `adr`, `ci-cd` |
| `languages/` | `go`, `typescript`, `nextjs`, `rust`, `swift`, `flutter`, `kotlin`, `python` |
| `review-rules/` | `go`, `typescript`, `rust`, `swift`, `dart`, `kotlin`, `python` |

Kerangka seragam dokumen bahasa: toolchain & format, struktur proyek, penamaan, error handling, konkurensi, testing, keamanan, perintah sebelum PR, sumber resmi.

Keputusan:
1. Bahasa ditaruh di `general`, bukan domain per bahasa. Deteksi hanya memilih satu domain + general; bila Go menjadi domain sendiri, dokumennya tidak ikut tercari dari repo invitations/simrs. Domain per bahasa ditolak karena itu.
2. Rules memakai `type: review-rules` dengan filter `files:`, sehingga dimuat otomatis tanpa perubahan kode dan hanya mengenai bahasa terkait.
3. Urutan prioritas: konvensi repo > domain > general > panduan generik.
4. Base branch `development`; commit Conventional Commits; PR fitur/fix di-squash, promosi antar-environment memakai merge commit. Ini mengikuti panduan PR dan riwayat repo yang ada.
5. Dokumen baru berstatus `proposed`; menjadi `verified` setelah pemilik memeriksa isinya.
6. Uang: general memakai integer rupiah, sedangkan service berbasis yuyuid-core memakai `typ.Money`. Keduanya dicatat; aturan domain yang menang.

Cara uji: skrip pemeriksa ref dan URL, pencarian lewat CLI, contoh positif/negatif tiap pattern, serta `kb detect` sebelum dan sesudah.

## Risiko & Mitigasi
| Risiko | Mitigasi |
|---|---|
| Hasil pencarian domain menjadi bising | Judul dan tag spesifik; bandingkan hasil pencarian domain sebelum/sesudah |
| False positive rules | Pattern sedikit dan presisi, sisanya checklist; severity regex maksimal major kecuali kebocoran secret |
| Bentrok dengan konvensi repo | Prioritas repo > domain > general ditulis di setiap dokumen bahasa |
| Contoh kode tidak bisa dikompilasi (toolchain Go/Rust/Flutter tidak ada) | Contoh pendek; dicatat sebagai belum dikompilasi |

## Glosarium
- general: domain yang selalu ikut dicari.
- review rules: aturan markdown yang dibaca `yuyuid review`.
- ref: rujukan `domain:id`.

## Referensi
- `~/Mcp/yuyuid-mcp/README.md`, `src/knowledge/kb.ts`, `src/review/rules.ts`
- `~/knowledge/yuyuid-knowledge/knowledge/general/`
- `~/knowledge/invitation-knowledge/standards/`
- `~/knowledge/yuyuid-srv-knowledge/standards/go-service-rules.md`
