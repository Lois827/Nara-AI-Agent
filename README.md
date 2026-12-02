# NARA — Personal AI Agent (versi 0.1)

## Isi
- `index.html`: aplikasi utama responsif untuk HP dan desktop.
- `manifest.webmanifest`: metadata PWA agar bisa dipasang dari browser.
- `sw.js`: cache dasar agar aplikasi bisa dibuka offline setelah kunjungan pertama.

## Cara mencoba
1. Ekstrak ZIP.
2. Buka `index.html` di browser untuk uji coba dasar.
3. Untuk memasang sebagai PWA dan dukungan offline, unggah ketiga file ke hosting HTTPS, misalnya GitHub Pages.
4. Buka alamat HTTPS tersebut melalui Chrome Android, lalu pilih menu browser → Tambahkan ke layar utama / Install app.

## Fitur versi 0.1
- Antarmuka percakapan lokal.
- Perencana sederhana berbasis aturan.
- Daftar tugas.
- Memori/catatan lokal.
- Pengaturan nama dan gaya komunikasi.
- Ekspor cadangan JSON.
- Input suara jika browser mendukung Speech Recognition.

## Batasan yang harus diketahui
Versi ini BELUM setara ChatGPT dan BELUM menggunakan model bahasa besar. Ia tidak melakukan pencarian web, membuat gambar, atau mengoperasikan aplikasi lain. Untuk kemampuan tersebut perlu integrasi model AI/API atau model lokal yang kompatibel; layanan API dapat memiliki biaya dan memerlukan koneksi internet. Jangan memasukkan rahasia atau data sensitif.
