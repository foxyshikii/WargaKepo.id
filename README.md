# WargaKepo - Riwayat Teman Mabar

Userscript untuk [wargakepo.id](https://wargakepo.id) yang mencatat teman mabar secara otomatis dan membantu mengisi form hasil match dari screenshot. Versi 6.3.

## Fitur

- Mencatat teman mabar dari API WargaKepo. Squad bisa diatur (bawaan: `Absolute`; kosong = semua squad, hanya match baru).
- Label "Sudah Nx / Belum" di halaman sesi dan profil.
- Panel riwayat: cari, urutkan, dan lihat waktu terakhir main.
- Reset otomatis per season (aktif 2 minggu, istirahat 1 minggu).
- Isi otomatis form match dengan OCR.space: hasil (VICTORY/DEFEAT), sisi squad, rating, dan MVP.
- Baca ulang otomatis kalau rating atau hasil gagal terbaca (misalnya judul tertutup popup).

## Pemasangan

1. Pasang Tampermonkey (atau ekstensi userscript lain) di browser.
2. Buat script baru, tempel seluruh isi file script, lalu simpan.
3. Buka atau muat ulang wargakepo.id.

## API key OCR

Fitur isi otomatis butuh API key OCR.space. Daftar gratis di https://ocr.space/ocrapi/freekey.

Masukkan lewat menu **Set API key OCR**, atau saat script memintanya pertama kali. Jangan commit API key ke repo.

## Menu userscript

| Menu | Fungsi |
|---|---|
| Set username saya | Mengatur username kamu |
| Set squad | Mengatur nama squad |
| Set akhir season | Mengatur waktu akhir season secara manual |
| Info season | Menampilkan status season |
| Set API key OCR | Mengisi atau mengganti API key |

## Cara isi otomatis

Pilih screenshot hasil match dan screenshot History Match di form. Gunakan screenshot utuh (tidak dipotong). Periksa kembali semua isian sebelum dikirim, terutama yang ditandai kuning atau merah.
