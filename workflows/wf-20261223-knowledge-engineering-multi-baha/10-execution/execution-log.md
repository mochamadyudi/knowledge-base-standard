# Log eksekusi

## Ringkasan
29 dokumen tersimpan di `~/.yuyuid/knowledge/general` (25 proposed, 4 draft hasil pemulihan) dan rules general terpasang di `~/.yuyuid/review-rules/general.md`.

## Log per Task
- T1: konvensi-kerja, teknis, keamanan-privasi, glosarium dipulihkan; ref `invitation:` menjadi `invitations:`; detail branch/commit/PR dipindah ke dokumennya sendiri.
- T2: 9 dokumen proses.
- T3: 8 dokumen bahasa. Fakta Next.js 16 dicek ke dokumentasi resmi.
- T4: 45 rule bahasa, 36 di antaranya ber-pattern.
- T5: indeks.
- T6: verifikasi.

## Penyimpangan
- Kata di indeks dan architecture diubah setelah indeks muncul sebagai hasil tidak relevan untuk "tabel kolom".
- Tidak ada perubahan ruang lingkup.

## Hasil Uji
- Pencarian: 17/17 kueri menempatkan dokumen yang benar di peringkat 1.
- Ref: 141 dicek, 0 putus. URL: 49/49 merespons 200.
- Rules: 42 pasang contoh benar/salah lewat engine asli, 0 gagal; semua rule ber-pattern tercakup.
- Repo asli: invitation-service 6 temuan, invitation-web 36, satusehat-gateway 1, yuyuid-mcp-desktop 0 (seluruh isi file, bukan diff).
- Deteksi domain: 6/6 prompt sama dengan sebelumnya. `git status` yuyuid-mcp tidak berubah.
- Contoh kode dan perintah Go, Rust, Swift, Flutter, Kotlin, Python tidak dijalankan.
