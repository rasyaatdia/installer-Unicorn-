# Rancangan Pemasang Unicorn26

## Tujuan

Repositori ini khusus untuk pemasang VieUnicorn 26. Paket `unicorn26` adalah paket bootstrap kecil, bukan bahasa pemrograman dan bukan compiler.

## Identitas dan perintah

- Paket Termux: `unicorn26`
- Perintah pemasang: `unicorn`
- Perintah awal: `unicorn mulai`
- Perintah pemeriksaan: `unicorn periksa`
- Perintah pembaruan: `unicorn perbarui`
- Perintah status: `unicorn status`
- Perintah penghapusan: `unicorn hapus`
- Compiler VieUnicorn 26 yang dipasang: `vieunicorn` (nama executable final harus diselaraskan dengan proyek compiler sebelum rilis).

## Alur pemasangan

1. Pengguna memasang paket kecil `unicorn26`.
2. Pengguna menjalankan `unicorn mulai`.
3. Pemasang memeriksa OS, lingkungan, arsitektur, ABI, fitur CPU, RAM, ruang penyimpanan, GPU, dan antarmuka komputasi yang tersedia.
4. Pemasang memilih distribusi yang cocok dari katalog rilis bertanda tangan.
5. Pemasang mengunduh hanya komponen yang diperlukan.
6. Pemasang memverifikasi tanda tangan dan checksum sebelum memasang.
7. Pemasang memasang runtime/backend yang cocok, lalu memeriksa hasil pemasangan.
8. Pemasang menampilkan perintah untuk menjalankan compiler.

## Prinsip

- Tahap pertama berfokus pada Termux Android ARM64.
- Tidak memerlukan root di Termux.
- GPU bersifat opsional; jangan menganggap semua GPU mendukung komputasi umum.
- Jika backend GPU tidak cocok, gunakan backend CPU yang tersedia.
- Jangan menebak fitur perangkat. Informasi yang tidak terbaca harus ditandai tidak diketahui.
- Jangan menjalankan artefak sebelum verifikasi integritas dan asal.
- Unduhan gagal tidak boleh merusak instalasi yang sudah berfungsi.
- Simpan manifest versi dan daftar komponen yang dikelola pemasang.

## Pengembangan lintas platform

Setelah Termux stabil, tambahkan dukungan Linux PC, Windows, macOS, ARM 32-bit, dan x86-64 melalui pemeriksa serta paket khusus tiap platform. Jangan mengirim seluruh backend kepada semua pengguna; unduh hanya komponen yang cocok.

## Batas tanggung jawab

Repositori ini mengelola proses pemasangan dan pembaruan. Implementasi bahasa, compiler, sintaks, dan generator kode berada di repositori VieUnicorn 26 utama. Nama executable compiler dan metadata artefak harus dikonfirmasi dari rilis compiler sebelum installer mengunduhnya.
