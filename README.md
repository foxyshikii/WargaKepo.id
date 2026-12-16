# WargaKepo - Riwayat Teman Mabar

Userscript yang mencatat **siapa saja yang pernah satu tim denganmu** di match squad-mu, lalu menandai **Sudah / Belum** di halaman sesi dan profil. Squad mengikuti akunmu secara otomatis.

> Skrip tidak resmi, tidak berafiliasi dengan WargaKepo.

---

## Fitur

- **Pencatatan otomatis** lewat API situs.
- **Squad otomatis.** Mengikuti squad aktif akunmu, bisa juga diatur manual.
- **Label di halaman sesi** (`/slots/<id>`): 🟢 **Sudah 3x** atau 🟠 **Belum**.
- **Label di profil orang lain** (`/u/<nama>`): 🟢 **Sudah 3x · kemarin** atau 🟠 **Belum**.
- **Panel riwayat** lewat tombol logo WK:
  - Tab **Sudah**: cari, urutkan Terbaru / Terbanyak / A-Z.
  - Tab **Belum**: anggota squad yang belum pernah mabar denganmu.
  - Nama bisa di-tap untuk membuka profil.
- **Reset otomatis per season** dan saat ganti squad.
- **Tombol bisa digeser**, posisinya diingat. Garis ungu berjalan berarti sedang memindai.

---

## Pemasangan

1. Pasang Tampermonkey atau Violentmonkey (di Android pakai browser yang mendukung ekstensi).
2. Buat script baru, tempel seluruh isi `wk-riwayat.user.js`, lalu simpan.
3. Buka **wargakepo.id** dalam keadaan login, tunggu beberapa detik.

---

## Cara pakai

| Elemen | Fungsi |
| --- | --- |
| Tombol logo WK | Buka/tutup panel. Geser untuk memindahkan. |
| ⟳ | Cek squad, pindai riwayat, dan ambil daftar anggota sekarang. |
| Sudah / Belum | Pindah tab. |
| Kolom cari | Saring berdasarkan nama. |
| Pengaturan | Ubah username, ubah squad, hapus riwayat. |

---

## Squad

Bawaannya **otomatis**. Pindah squad di situs, skrip mendeteksinya sekitar tiap 10 menit (atau langsung lewat ⟳).

Untuk mengatur sendiri, pakai **Ubah squad** di panel atau menu **Set squad**:

| Isian | Hasil |
| --- | --- |
| `auto` | Ikut squad aktif akun. |
| Nama squad | Hanya match squad itu yang dicatat. |
| Dikosongkan | Semua squad, hanya match yang dimulai setelahnya. |

**Ganti squad mereset riwayat.** Kalau kembali ke squad lama di season yang sama, match season itu dibaca lagi dari riwayat situs.

Dalam mode manual, daftar **Belum** terisi setelah kamu membuka halaman squad tersebut sekali.

---

## Season

- Siklusnya **2 minggu aktif, 1 minggu istirahat**.
- Saat istirahat, riwayat dihapus dan label tidak tampil.
- Season baru mulai dari kosong.
- Waktu akhir season dibaca dari halaman **Misi**. Bisa juga diisi lewat menu **Set akhir season**, dan dicek lewat **Info season**.

---

## Cara kerja

Skrip memakai API situs dengan sesi login-mu:

| Alamat | Dipakai untuk |
| --- | --- |
| `/api/me/state?boot=1` | ID squad aktif |
| `/api/teams/<id>` | Nama squad dan daftar anggota |
| `/api/u/<username>/mabar-history` | Daftar match |
| `/api/mabar-submissions/<id>` | Roster tiap match |

- Hanya teman satu tim yang dihitung, bukan lawan.
- Satu pertandingan dihitung sekali walau diunggah lebih dari sekali.
- Pemain tanpa username di roster tidak terhitung.

---

## Data dan privasi

- Data disimpan **lokal** di pengelola userscript (`GM_setValue`).
- Permintaan data hanya ke `wargakepo.id`. Tidak ada data yang dikirim ke server lain.
- Balasan `/api/me/state` memuat data akun. Skrip hanya memakai ID squad dan tidak menyimpan sisanya.

---

## Pemecahan masalah

| Gejala | Yang dilakukan |
| --- | --- |
| `Username belum terdeteksi` | Pengaturan → **Ubah username** (tanpa `@`). |
| `Error: HTTP 401` / `403` | Login ulang. |
| `Error: HTTP 404` | Cek username. Kalau benar, API situs mungkin berubah. |
| `gagal (roster kosong ...)` | Dicoba ulang otomatis, atau tap ⟳. |
| Tab **Belum** kosong | Tap ⟳. Mode manual: buka halaman squad sekali. |
| Label tidak muncul | Tunggu sebentar atau muat ulang. Label juga tidak tampil saat istirahat. |

---

## Keterbatasan

- API situs tidak terdokumentasi dan bisa berubah.
- Label dicari lewat teks di layar, jadi perubahan tampilan situs bisa memengaruhinya.
- Satu squad per waktu.

---

## Riwayat versi

- **5.4**: Squad otomatis mengikuti akun, riwayat direset saat ganti squad.
- **5.3**: Daftar anggota diambil lewat API, tanpa scroll.
- **5.1**: Tab **Belum** dan perbaikan bug (hapus riwayat, ganti username, huruf besar/kecil).
- **5.0**: Label di halaman profil.
- **4.7 - 4.9**: Reset otomatis per season.
- **4.6**: Squad bisa diatur manual, tombol diperkecil, indikator memindai baru.
- **4.2**: Tombol memakai logo WK.
- **4.1**: Panel bottom sheet, urutan, badge, tombol bisa digeser.
- **4.0**: Beralih penuh ke API.
- **2.0**: Versi awal.
- 
