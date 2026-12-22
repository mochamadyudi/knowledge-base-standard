# Kebutuhan

## Kebutuhan Fungsional
- FR-1 (Must): dokumen proses lintas bahasa: arsitektur, code standard, code review, commit, pull request, branching & rilis, testing, ADR, CI/CD.
- FR-2 (Must): dokumen standar per bahasa: Go, TypeScript, Next.js, Rust, Swift, Flutter/Dart. (Should): Kotlin, Python.
- FR-3 (Must): standar general lama dipulihkan dan diselaraskan, sehingga rujukan rules tidak putus.
- FR-4 (Should): review rules per bahasa yang dimuat otomatis oleh `yuyuid review`.
- FR-5 (Should): indeks yang memetakan topik ke dokumen.

## Kebutuhan Non-Fungsional
- NFR-1: satu fakta di satu tempat; dokumen lain menautkan dengan ref.
- NFR-2: mengacu sumber resmi/diakui (Conventional Commits, SemVer, Effective Go, Rust API Guidelines, Swift API Design Guidelines, Effective Dart, dll.) dengan URL yang sudah dicek.
- NFR-3: tidak mengubah kode yuyuid-mcp atau dokumen domain lain.
- NFR-4: tanpa secret atau data pribadi.

## Acceptance Criteria
- AC-1 (FR-1): Given KB aktif, When `yuyuid kb search <topik> -d general` untuk tiap topik, Then dokumen topik itu masuk 3 hasil teratas.
- AC-2 (FR-2): Given tiap bahasa, When mencari "<bahasa> error handling", Then dokumen bahasa itu masuk 3 hasil teratas.
- AC-3 (FR-3): Given semua ref `domain:id` di dokumen general dan rules, When diperiksa dengan skrip, Then tidak ada ref putus.
- AC-4 (FR-4): Given contoh pelanggaran dan contoh benar per rule ber-pattern, When dijalankan pada parser/pattern, Then pelanggaran tertangkap dan contoh benar lolos.
- AC-5 (FR-5): Given dokumen `index`, When dibaca, Then semua dokumen general tercantum.
- AC-6 (NFR-2): Given semua URL sumber, When dicek, Then dapat dibuka atau ditandai belum terverifikasi.
- AC-7 (NFR-3): Given prompt contoh simrs dan invitations, When `kb detect` sebelum dan sesudah, Then domain yang terdeteksi sama; `git status` yuyuid-mcp tidak bertambah.

## Ruang Lingkup
In: dokumen dan rules di domain `general`.
Out: perubahan kode yuyuid-mcp; konfigurasi lint/CI di repo produk; perubahan domain simrs/invitations; pemasangan hook; commit dan push; dokumen `infrastruktur` lama (path-nya sudah usang).

## Risiko
- Dokumen general terlalu banyak membuat hasil pencarian domain bising.
- Rule regex menghasilkan false positive.
- Standar baru bertabrakan dengan konvensi repo yang sudah jalan.
