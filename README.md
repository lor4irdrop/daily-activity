# daily-activity

Log harian otomatis — satu commit setiap hari lewat GitHub Actions.

Cara kerja: workflow `.github/workflows/daily.yml` jalan tiap hari pukul
00:05 UTC (07:05 WIB), menambahkan satu baris tanggal ke `ACTIVITY.md`,
lalu commit dan push memakai identitas akun pemilik repo. Karena commit
dibuat atas nama pemilik akun di branch utama repo publik, tiap commit
terhitung sebagai satu hari aktivitas di grafik kontribusi GitHub.

Jalankan manual kapan saja dari tab **Actions → Daily activity → Run workflow**.

## Isi repo

- `ACTIVITY.md` — log harian (satu baris per hari).
- `.github/workflows/daily.yml` — jadwal + langkah commit otomatis.
