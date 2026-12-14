# Changelog

Semua perubahan penting agy-hemat dicatat di sini.
Format mengikuti [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
versi mengikuti [Semantic Versioning](https://semver.org/).

## [0.2.0] - 2026-12-14

### Added
- Subcommand `versi` (juga `--version` / `-V`): menampilkan versi
  agy-hemat, plus versi `agy` kalau binary-nya ada.
- Pesan error yang jelas kalau binary `agy` tidak ditemukan, termasuk
  petunjuk memasang Antigravity CLI atau mengatur env var `AGY`.
- README: bagian Syarat/Requirements dan Masalah umum/Troubleshooting
  (login kedaluwarsa, nama model berubah, kuota habis, PATH).

### Changed
- Perintah yang membutuhkan `agy` (`tanya`, `buat`, `rencana`, `berat`,
  `cek`, `model`, `bersih`) sekarang memeriksa binary-nya dulu sebelum
  jalan, jadi kegagalan muncul sebagai pesan yang bisa ditindaklanjuti,
  bukan error mentah dari shell.

## [0.1.0] - 2026-12-14

### Added
- Rilis awal: wrapper hemat kuota untuk Antigravity CLI.
- Subcommand `tanya` (model ringan, effort low), `buat` (model sedang,
  effort medium), `rencana` (mode plan), dan `berat` (model berat,
  effort high, dengan konfirmasi; `--ya` untuk melewatinya).
- Subcommand `cek` (sisa kuota), `model` (daftar model), `bersih`
  (hapus percakapan lama, dengan konfirmasi), dan `help`.
- Konfigurasi nama model lewat `AGY_HEMAT_RINGAN`, `AGY_HEMAT_SEDANG`,
  dan `AGY_HEMAT_BERAT`; lokasi binary lewat `AGY`.
- README dwibahasa (Indonesia/Inggris) dan lisensi MIT.
