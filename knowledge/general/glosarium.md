---
id: glosarium
title: Glosarium lintas proyek
type: glossary
status: draft
tags: [glosarium, istilah]
updated: 2026-12-23
---

# Glosarium lintas proyek

Istilah yang dipakai di semua proyek, dengan arti ini saja. Istilah khusus domain ada di domain masing-masing (mis. `simrs:domain-glossary` untuk istilah rumah sakit & JKN).

## Pekerjaan
| Istilah | Arti |
|---|---|
| work item | Pekerjaan apa pun yang punya work ID: issue, kerja ad-hoc, review PR, rilis |
| work ID | Nama unik work item: `gh-<n>`, `poc-<nnnn>-<slug>`, `pr-<n>`, `release-<versi>` |
| issue | Issue GitHub bernomor. Hasil review disebut "temuan", bukan issue |
| spec | Dokumen apa & mengapa, berisi kriteria penerimaan |
| plan | Pemecahan spec menjadi slice/task |
| slice | Satu hasil vertikal yang bisa diuji sendiri |
| task | Satu langkah kerja dalam plan/slice |
| kriteria penerimaan | Pernyataan Given/When/Then yang bisa diuji |
| Definition of Done | Syarat minimum sebuah pekerjaan dianggap selesai (lihat `general:standards/konvensi-kerja`) |

## Lifecycle yuyuid
| Istilah | Arti |
|---|---|
| workflow | Satu pekerjaan yang dijalankan melalui tahap-tahap lifecycle |
| tahap | Satu langkah lifecycle (1 Initiation … 11 Evaluation) |
| profil | Subset tahap: `full` (11 tahap) atau `quick` (1,2,3,4,7,10,11) |
| artefak | Dokumen wajib keluaran tahap (`context.md`, `requirements.md`, …) |
| gerbang (gate) | Tahap yang butuh keputusan: Review, Approval, Prompt Validation, Evaluation |
| verdict | Keputusan di gerbang: `pass`, `changes_requested`, `fail`, `done`, `iterate` |
| Approval Gate | Tahap 7; hanya dilewati dengan keputusan manusia |
| iterasi | Putaran lifecycle; naik saat Evaluation memutuskan `iterate` |

## Knowledge
| Istilah | Arti |
|---|---|
| knowledge base | Kumpulan dokumen markdown yang menjadi sumber kebenaran untuk agen dan tim |
| domain | Koleksi knowledge satu bidang/produk (mis. `simrs`, `invitations`) |
| general | Domain lintas proyek; selalu ikut dicari |
| domain tertaut | Domain yang menunjuk folder knowledge repo lain; read-only |
| status dokumen | `verified`, `proposed`, `draft`, `deprecated`, `reference` (lihat `general:standards/konvensi-kerja`) |
| ref | Rujukan dokumen `domain:id`, mis. `simrs:module-laboratorium` |

## Produk & data
| Istilah | Arti |
|---|---|
| prototipe | Implementasi untuk menguji perilaku (mis. MCP server simrs dengan SQLite); bukan produk |
| produk | Sistem yang dipakai pengguna akhir |
| user | Orang yang bekerja bersama agen di sesi itu |
| developer | Anggota tim lain |
| pengguna akhir | Orang yang memakai produk (staf RS, pasien, host/tamu undangan) |
| tenant / workspace | Batas kepemilikan data antar pelanggan/organisasi |
| entitlement | Hak fitur/kuota dari paket langganan; dicek dengan key, bukan nama paket |
| PII | Data pribadi yang mengidentifikasi orang |
| PHI | Data kesehatan yang mengidentifikasi pasien; PII paling sensitif |
| data sintetis | Data buatan yang mirip asli, untuk dev dan tes |

## Teknis
| Istilah | Arti |
|---|---|
| kontrak API | Spesifikasi OpenAPI yang mengikat backend dan client |
| envelope | Bentuk pembungkus response API (lihat `general:standards/teknis`) |
| kode error | Kode `<PREFIX>-<MODUL>-<NNN>` yang dipetakan ke pesan di UI |
| idempotency key | Kunci yang membuat request ulang tidak menimbulkan efek ganda |
| MCP | Model Context Protocol: standar menghubungkan agen AI ke tool dan data |
| MCP server | Program yang menyediakan tool/resource/prompt untuk agen (mis. `yuyuid`, `simrs-mcp`) |
| hook | Perintah yang dijalankan Claude Code otomatis pada suatu event (mis. `UserPromptSubmit`) |
| Mailpit | Server SMTP palsu untuk development; menangkap email tanpa mengirimnya |
| worktree | Checkout git terpisah untuk satu work item, tempat agen bekerja |
