# Pemasang Unicorn 26

Repositori ini khusus untuk pemasang dan bootstrap VieUnicorn 26. Implementasi bahasa dan compiler berada di repositori VieUnicorn utama.

## Prototipe 26.0.1

Prototipe pemasang telah dibuat dan diuji secara lokal. Paket ZIP hasil modifikasi tersedia sebagai lampiran terpisah dalam percakapan ini; arsip tersebut belum berhasil diterbitkan di GitHub, sehingga jangan mengunduh arsip dari folder rilis repositori.

Cakupan prototipe: perintah awal `unicorn mulai`, enam bahasa antarmuka, deteksi perangkat, pemilihan paket, unduhan HTTPS dengan pemeriksaan SHA-256, mode simulasi, pemeriksaan jalur arsip, dan manifest.

## Status rilis

Ini belum paket produksi. Tautan paket di `tautan.conf` masih placeholder. Katalog rilis bertanda tangan, pemulihan instalasi transaksional, paket `.deb`, repositori APT Termux, dan pengujian pada perangkat Android fisik belum tersedia. Karena itu, `pkg install unicorn26` belum dapat digunakan dari repositori ini.

Lihat [rancangan arsitektur pemasang](pemasang/ARSITEKTUR.md).
