# Hasdev Game Hub

Empat game browser dari Haslab-dev, satu repo. Semua jalan langsung di
browser, tanpa install — tiap game adalah satu file HTML mandiri
(Three.js dan asetnya sudah inline di dalam file).

| Game | Genre | Catatan jujur |
| --- | --- | --- |
| KOTA BLOK | Open world (Three.js) | Misi antar paket + polisi; belum dimainkan end-to-end sampai capture/misi selesai |
| Harvest Moon: Kembali ke Mineral Town | Farming RPG (Three.js) | Belum ada save persisten — reload mulai Spring Day 1 |
| Kota Drive 3D | Driving (Three.js) | Lunasi utang bapak Rp37.500.000 |
| Warga 62 Simulator | Life sim 3D web | Progres per sesi |

## Struktur repo

```
hasdev-game-hub/
  index.html            # halaman hub (katalog)
  games/
    kota-blok/index.html
    harvest-moon/index.html
    kota-drive-3d/index.html
    warga-62/index.html
  README.md
```

## Main lokal

Clone repo ini, lalu sajikan foldernya dengan static server apa pun:

```bash
python3 -m http.server 8000
# buka http://localhost:8000
```

Atau buka langsung `games/<nama>/index.html` di browser.

## Catatan snapshot

Tiap game adalah snapshot export saat ini. Kalau versi aslinya diupdate,
game di repo perlu di-export ulang supaya ikut — tidak otomatis sinkron.
