# Rancangan Pemasang Unicorn26

## Tujuan

Repositori ini khusus untuk pemasang VieUnicorn 26. Paket `unicorn26` adalah paket bootstrap kecil, bukan bahasa pemrograman dan bukan compiler.

## Identitas dan perintah

- Paket Termux: `unicorn26`
- Perintah pemasang: `unicorn`
- Perintah awal: `unicorn mulai`
- Perintah pemeriksaan perangkat (rencana): `unicorn periksa`
- Perintah pembaruan (rencana): `unicorn perbarui`
- Perintah status (tersedia pada prototipe): `unicorn status`
- Perintah penghapusan (rencana): `unicorn hapus`
- Nama executable compiler yang direncanakan: `vieunicorn`; nama akhir harus diselaraskan dengan proyek compiler sebelum rilis.

## Alur pemasangan

1. Pengguna memasang paket bootstrap kecil `unicorn26`.
2. Pengguna menjalankan `unicorn mulai`.
3. Pemasang memeriksa OS, lingkungan, arsitektur, ABI, fitur CPU, RAM, ruang penyimpanan, GPU, dan antarmuka komputasi yang dapat diuji.
4. Pemasang memilih distribusi yang cocok dari katalog rilis.
5. Pemasang mengunduh hanya komponen yang diperlukan.
6. Pemasang memverifikasi integritas paket sebelum ekstraksi.
7. Pemasang memasang runtime/backend yang cocok, lalu mencatat konfigurasi dan manifest komponen.
8. Pemasang menampilkan lokasi hasil pemasangan dan perintah untuk menjalankan compiler.

## Prinsip

- Tahap pertama berfokus pada Termux Android ARM64.
- Tidak memerlukan root di Termux.
- GPU bersifat opsional; jangan menganggap semua GPU mendukung komputasi umum.
- Jika backend GPU tidak cocok, gunakan backend CPU yang tersedia.
- RAM adalah kapasitas memori, bukan backend komputasi.
- Jangan menebak fitur perangkat. Informasi yang tidak terbaca harus ditandai tidak diketahui.
- Unduhan HTTPS wajib memiliki SHA-256 yang cocok; HTTP biasa ditolak.
- Jangan menjalankan artefak sebelum verifikasi integritas dan asal.
- Unduhan gagal tidak boleh merusak instalasi yang sudah berfungsi.
- Simpan manifest versi dan daftar komponen yang dikelola pemasang.
- Pemasang tidak boleh menghapus berkas yang dikelola `pkg`/`apt`.

## Status prototipe 26.0.1

Sudah tersedia dalam arsip sumber di `pemasang/rilis/VieUnicorn26-Pemasang-26.0.1.zip`:

- Perintah `unicorn mulai`, `unicorn versi`, `unicorn status`, dan `unicorn bantuan`.
- Pilihan bahasa antarmuka Indonesia, Jawa, Sunda, Minang, Betawi, dan English.
- Deteksi OS, arsitektur, ABI Android, fitur CPU yang dikenali, inti, RAM, ruang penyimpanan, GPU jika terbaca, serta alat pemeriksa Vulkan/OpenCL/NVIDIA jika tersedia.
- Pemilihan paket lewat `tautan.conf`, unduhan HTTPS, pemeriksaan SHA-256, mode simulasi, pemeriksaan jalur arsip, ekstraksi ke direktori sementara, dan manifest komponen.
- Pengujian otomatis melalui `tools/uji-pemasang.sh`; 7 kelompok pengujian lokal lulus saat pengemasan.

Belum siap untuk rilis produksi:

- Tautan dan artefak paket nyata masih berupa placeholder.
- Katalog rilis bertanda tangan dan verifikasi tanda tangan dengan kunci publik belum dibuat. SHA-256 saja belum membuktikan asal penerbit.
- Penggantian instalasi transaksional dan pemulihan otomatis jika salah satu paket gagal masih perlu dibuat.
- Paket `.deb`, metadata dependensi, repositori APT Termux, serta perintah `pkg install unicorn26` belum diterbitkan.
- Pemeriksaan GPU saat ini hanya mengenali sumber identitas dan alat/driver yang tersedia; pemilihan backend komputasi nyata perlu diuji bersama paket runtime.
- Uji pada Termux Android ARM64 fisik masih diperlukan. Uji simulasi target Android bukan pengganti uji perangkat.
- Perintah `periksa`, `perbarui`, dan `hapus` masih bagian dari rancangan, belum tersedia.

## Pengembangan lintas platform

Setelah Termux stabil, tambahkan dukungan Linux PC, Windows, macOS, ARM 32-bit, dan x86-64 melalui pemeriksa serta paket khusus tiap platform. Jangan mengirim seluruh backend kepada semua pengguna; unduh hanya komponen yang cocok.

## Batas tanggung jawab

Repositori ini mengelola proses pemasangan dan pembaruan. Implementasi bahasa, compiler, sintaks, dan generator kode berada di repositori VieUnicorn 26 utama. Nama executable compiler dan metadata artefak harus dikonfirmasi dari rilis compiler sebelum installer mengunduhnya.
