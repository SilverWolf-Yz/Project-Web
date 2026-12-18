# Pesona Wonogiri

Halaman panduan wisata dan kuliner Kabupaten Wonogiri.

## Menjalankan situs

1. Buka `index.html` langsung di browser.
2. Untuk pengembangan dengan server lokal, jalankan dari folder proyek:
   ```powershell
   python -m http.server 8000
   ```
3. Buka `http://localhost:8000`.

## Navigasi hamburger

- Menu desktop tetap tampil dalam satu baris.
- Pada layar dengan lebar maksimal 768px, navigasi berubah menjadi tombol hamburger.
- Tombol dapat dibuka, ditutup, atau ditutup dengan tombol `Escape`.
- Memilih tautan menu menutup menu otomatis.
- Elemen menu mendukung atribut ARIA `aria-expanded`, `aria-controls`, dan `aria-label`.

## Scroll kartu

- Pada semua ukuran layar, kartu ditampilkan sebagai deretan horizontal yang bisa digeser ke kiri atau kanan.
- Lebar kartu dibatasi hingga 320px dan menyusut pada layar sempit.
- Scroll snap membantu kartu berhenti dengan rapi saat digeser.
