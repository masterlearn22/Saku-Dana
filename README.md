# SakuDana — Aplikasi Keuangan Pribadi Mobile-First

Aplikasi web pencatatan keuangan pribadi yang ringan, responsif untuk layar ponsel (`412px`), dan berjalan sepenuhnya di browser tanpa server backend (data tersimpan di `localStorage`).

## Fitur Utama
- **Shortcut Pop-Up (`+`)**: Tombol mengambang di kanan bawah yang menggulirkan menu ke atas untuk mencatat **Pengeluaran** atau **Pemasukan**.
- **Edit Transaksi & Tanggal**: Setiap catatan dilengkapi tanggal transaksi yang bisa dipilih bebas serta tombol **Edit** (ikon pensil) untuk memperbaiki nominal, nama, tanggal, jenis uang, kategori, maupun tipe transaksi tanpa hapus ulang.
- **Segmen Hari & Tanggal + Filter Periode**: Riwayat transaksi dikelompokkan otomatis berdasarkan hari dan tanggal lengkap dengan subtotal harian, serta mendukung filter **Semua**, **1 Hari**, **1 Minggu**, dan **Rentang** tanggal kustom.
- **Format Nominal & Pintasan Riwayat**: Pemisah ribuan koma otomatis setiap 3 digit (`1,000`, `10,000`, `100,000`, `1,000,000`) dan tombol pintasan nominal yang muncul otomatis dari riwayat transaksi Anda.
- **Jenis Uang (Cash vs Saldo)**: Memisahkan saldo uang tunai (`Cash`) dan rekening/e-wallet (`Saldo`) secara otomatis.
- **Analitik Pengeluaran Detail & Ekspor CSV**: Diagram donat kategori, grafik arus kas vs target tabungan Rp 600,000, pola Cash vs Saldo, simulator "Aman Beli Gak?", serta unduh riwayat ke `.csv`.

## Cara Menjalankan
1. Ekstrak file `.zip` ini.
2. Buka `index.html` langsung di browser (Chrome, Safari, Edge) atau unggah ke GitHub Pages.
