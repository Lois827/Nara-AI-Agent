# NARA AI v0.2

Versi ini memakai WebLLM dan model Qwen2.5-0.5B-Instruct di browser melalui WebGPU. Ini model bahasa sungguhan, bukan jawaban aturan if/else, tetapi bukan ChatGPT dan kemampuannya lebih terbatas.

## Hosting
Unggah `index.html`, `manifest.webmanifest`, dan `sw.js` ke repositori GitHub, aktifkan GitHub Pages, lalu buka URL HTTPS di Chrome Android. Tekan **Muat otak AI** dan tunggu model selesai diunduh.

## Syarat/batasan
- Browser/perangkat harus mendukung WebGPU. Kompatibilitas HP berbeda-beda.
- Unduhan model pertama cukup besar (ratusan MB hingga sekitar 1 GB tergantung artefak), perlu internet dan ruang penyimpanan.
- Model berjalan di browser; prompt tidak dikirim ke API chat eksternal. Berkas model diunduh dari CDN.
- Jika WebGPU/memori tidak cukup, model gagal dimuat.
- Model kecil dapat keliru dan tidak setara ChatGPT.
- Belum ada pencarian web, pembuatan gambar, atau kendali aplikasi HP. Itu fitur lanjutan.
- Jangan masukkan kata sandi atau data pribadi sensitif.
- Periksa lisensi WebLLM dan Qwen sebelum distribusi publik/komersial.
