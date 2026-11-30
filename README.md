# SakuDana — Aplikasi Keuangan Pribadi Mobile-First

Aplikasi web pencatatan keuangan pribadi yang ringan, responsif untuk layar ponsel (`412px`), dan berjalan sepenuhnya di browser tanpa memerlukan server backend (data tersimpan di `localStorage`).

## Fitur Utama
- **Shortcut Pop-Up (`+`)**: Tombol mengambang di kanan bawah yang menggulirkan menu ke atas untuk memilih pencatatan **Pengeluaran** atau **Pemasukan**.
- **Format Nominal Otomatis**: Pemisah ribuan koma otomatis setiap 3 digit saat mengetik (`1,000`, `10,000`, `100,000`, `1,000,000`).
- **Pintasan Nominal dari Riwayat**: Tombol pintasan di bawah kolom nominal terisi otomatis dari riwayat transaksi yang pernah Anda catat (misalnya `2k`, `20k`, `25k`, `60k`).
- **Jenis Uang (Cash vs Saldo)**: Memisahkan pelacakan uang tunai (`Cash`) dan rekening/e-wallet (`Saldo`) secara otomatis.
- **Analitik Pengeluaran Detail**: Dilengkapi diagram donat porsi kategori, grafik arus kas vs target tabungan Rp 600,000, pola pemakaian Cash vs Saldo, serta simulator "Aman Beli Gak?".
- **Ekspor CSV**: Unduh seluruh riwayat transaksi ke format `.csv` dari tab **Patokan**.

## Cara Menjalankan
1. Ekstrak file `.zip` ini.
2. Buka `index.html` langsung di browser (Chrome, Safari, Edge) atau deploy ke GitHub Pages.
