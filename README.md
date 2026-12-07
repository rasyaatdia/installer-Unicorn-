# Pemasang Unicorn 26

Repositori ini khusus untuk pemasang dan bootstrap VieUnicorn 26. Implementasi bahasa dan compiler berada di repositori VieUnicorn utama.

## Prototipe 26.0.1

Paket sumber lengkap tersedia di [pemasang/rilis/VieUnicorn26-Pemasang-26.0.1.zip](pemasang/rilis/VieUnicorn26-Pemasang-26.0.1.zip). Ekstrak arsip tersebut untuk memperoleh skrip pemasang, enam paket bahasa antarmuka, konfigurasi tautan, dokumentasi, dan pengujian.

Uji setelah ekstraksi:

```sh
bash unicorn mulai --simulasi --simpan
bash tools/uji-pemasang.sh
```

Perintah awal tetap `unicorn mulai`.

## Status

Ini prototipe sumber, belum paket produksi. Tautan paket di `tautan.conf` masih placeholder. Paket `.deb`, repositori APT Termux, katalog rilis bertanda tangan, dan uji perangkat Android fisik belum tersedia. Karena itu, `pkg install unicorn26` belum dapat digunakan dari repositori ini.

Lihat [rancangan arsitektur pemasang](pemasang/ARSITEKTUR.md) dan petunjuk lengkap di dalam ZIP.
