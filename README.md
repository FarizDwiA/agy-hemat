# agy-hemat — Antigravity CLI, hemat kuota

Wrapper kecil untuk CLI Antigravity (`agy`) supaya kuota tidak boros:
model disesuaikan dengan tugas, effort rendah, satu sesi sekali jalan
per tugas, dan rencana dulu sebelum eksekusi.

> A small quota-saving wrapper for Google's Antigravity CLI (`agy`):
> match the model to the task, keep reasoning effort low, run one fresh
> one-shot session per task, and plan before executing. It routes light
> questions to the lightest model, everyday coding to a medium model,
> and reserves the heavy model (with a confirmation prompt) for hard bugs.

## Syarat / Requirements

- Bash (Linux/macOS, atau WSL di Windows).
- Antigravity CLI (`agy`) sudah terpasang dan sudah login (`agy login`).
- `~/.local/bin` ada di `PATH` (atau sesuaikan lokasi symlink-nya).

## Pasang / Install

```bash
git clone https://github.com/FarizDwiA/agy-hemat.git
cd agy-hemat
chmod +x agy-hemat
ln -s "$PWD/agy-hemat" ~/.local/bin/agy-hemat   # pastikan ~/.local/bin ada di PATH
agy login                                        # login Antigravity dulu
```

Butuh `agy` yang sudah terpasang dan login. Lokasi binary `agy` bisa
diubah lewat env var `AGY` (default: `~/.local/bin/agy`).

## Pakai / Usage

```bash
agy-hemat tanya "jelasin fungsi ini"      # tanya cepat / edit kecil (model ringan, effort low)
agy-hemat buat "tambahin fitur X"         # coding biasa (model sedang, effort medium)
agy-hemat rencana "refactor auth"         # minta rencana dulu, belum eksekusi (mode plan)
agy-hemat berat "bug race condition ini"  # bug susah / arsitektur (model berat, minta konfirmasi)
agy-hemat berat --ya "tugas..."           # sama, tanpa konfirmasi
agy-hemat cek                             # lihat sisa kuota (agy usage)
agy-hemat model                           # daftar model yang tersedia (agy models)
agy-hemat bersih                          # hapus percakapan lama (agy conversations clean)
agy-hemat versi                           # versi agy-hemat
agy-hemat help                            # bantuan
```

## Kenapa hemat / Why it saves quota

- **Model sesuai tugas.** Model ringan untuk tanya/edit kecil, sedang
  untuk coding biasa, berat hanya untuk bug susah. Model berat di semua
  tugas = boros.
- **Effort rendah.** Effort tinggi membuat model berpikir panjang
  (thinking token) dan itu ikut memakan kuota.
- **Sesi baru tiap tugas.** `agy -p` sekali jalan, jadi konteks
  percakapan lama tidak ikut terkirim ulang di setiap turn.
- **Rencana dulu.** `--mode plan` sebelum eksekusi, supaya tidak
  iterasi sia-sia.
- **Tanpa custom agent untuk tugas biasa.** Custom agent bisa membakar
  kuota berkali lipat dibanding asisten biasa karena thinking token-nya
  besar. Taruh instruksi di `AGENTS.md` project saja.

Aturan praktisnya: satu tugas = satu perintah baru; jangan paste kode
panjang (suruh baca file-nya saja); kalau tugas gagal dua kali di model
ringan, baru naik ke `berat`.

## Konfigurasi / Configuration

Nama model default bisa diubah lewat environment variable:

```bash
AGY_HEMAT_RINGAN=gemini-4-hydrogen-low
AGY_HEMAT_SEDANG=gemini-4-hydrogen-medium
AGY_HEMAT_BERAT=gemini-4-hydrogen-high
```

Nama model bisa berubah sewaktu-waktu. Kalau `agy` menolak nama model,
jalankan `agy-hemat model` untuk melihat daftar yang benar, lalu sesuaikan
env var di atas.

## Masalah umum / Troubleshooting

- **`authentication required`** — sesi login `agy` kedaluwarsa. Jalankan
  `agy login` lagi. Login bisa kedaluwarsa cukup cepat, jadi login ulang
  tepat sebelum memakai wrapper ini.
- **Model ditolak / tidak dikenal** — nama model berubah. Jalankan
  `agy-hemat model`, lalu set `AGY_HEMAT_RINGAN` / `AGY_HEMAT_SEDANG` /
  `AGY_HEMAT_BERAT` ke nama yang benar.
- **Kuota habis** — cek dengan `agy-hemat cek`; kuota mingguan reset
  berkala, tunggu reset berikutnya atau turunkan pemakaian model berat.
- **`agy-hemat: command not found`** — symlink belum dibuat atau
  `~/.local/bin` belum masuk `PATH`. Ulangi langkah Pasang di atas.
- **Binary agy tidak ditemukan** — `agy` belum terpasang, atau lokasinya
  bukan `~/.local/bin/agy`. Pasang Antigravity CLI, atau set env var
  `AGY` ke lokasi binary-nya.

## Perubahan / Changelog

Lihat [CHANGELOG.md](CHANGELOG.md).

## Lisensi / License

MIT — lihat [LICENSE](LICENSE).
