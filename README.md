# Kasir Sahabat Jaya Motor

Aplikasi kasir (POS) dan backoffice untuk toko sparepart sepeda motor **Sahabat Jaya Motor**.
Seluruh aplikasi ada di satu file: `kasir-sparepart.html`. Tidak perlu instalasi.

**Buka aplikasi:** https://sahabatjayamotor.github.io/kasir-sahabat-jaya-motor/

## Fitur

- **Kasir**: cari produk atau scan barcode, keranjang, diskon (Rp atau %), PPN, harga eceran/grosir, tahan dan lanjutkan transaksi.
- **Pembayaran**: tunai, transfer, QRIS, tempo (piutang), dan **campuran** (misalnya tunai + transfer).
- **Retur sebagian**: kembalikan sebagian barang dari sebuah nota. Stok bertambah, omzet berkurang.
- **Produk**: SKU otomatis, barcode, kategori, merek, kecocokan motor, rak, harga beli, harga eceran dan grosir, stok minimum, impor/ekspor CSV.
- **Stok**: barang masuk dari pemasok (lunas/utang), stok opname, kartu stok per produk, data pemasok.
- **Riwayat**: daftar nota, pelunasan tempo, pembatalan nota (butuh otorisasi), retur.
- **Laporan**: omzet, laba kotor, produk terlaris, metode pembayaran, piutang, nilai persediaan, daftar barang perlu dibeli, ekspor CSV.
- **Peran dan PIN**: Pemilik, Manajer, Kasir. Kunci layar otomatis. Pembatalan nota dan retur butuh PIN manajer atau pemilik.
- **Cetak struk**: kertas thermal 58 mm atau 80 mm lewat file cetak (HTML) atau PDF.
- **Cadangan**: ekspor dan pulihkan data (JSON) dari menu Pengaturan.

## Cara memakai

1. Buka link aplikasi di atas (Chrome disarankan), lalu **Daftar** dengan email atau **Masuk**.
2. Buka **Pengaturan**: isi nama toko, alamat, nomor telepon, dan ukuran kertas struk.
3. Buka **Pengaturan > Staf & PIN** untuk membuat akun pemilik dan kasir.
4. Tambahkan produk di menu **Produk** (atau impor CSV), lalu catat stok awal atau barang masuk di menu **Stok**.
5. Mulai berjualan di menu **Kasir**.

## Tentang penyimpanan data

- Data toko tersimpan di **cloud (Supabase)** dan bisa dibuka dari HP atau komputer mana pun dengan akun email yang sama.
- Data tiap akun **terpisah**. Akun lain tidak bisa melihat data toko Anda.
- Saat sinyal putus, transaksi tetap bisa dicatat. Perubahan masuk antrean dan terkirim otomatis begitu internet kembali (status di pojok kanan atas: "Offline · N menunggu dikirim").
- Tombol **Pakai mode lokal** di layar masuk menyimpan data hanya di browser perangkat itu. Untuk mode ini, rutin unduh **cadangan JSON** dari menu Pengaturan.
- Bila server tidak bisa dijangkau (pesan "Tidak bisa terhubung ke internet"), cek koneksi atau DNS jaringan, dan pastikan project Supabase tidak dijeda (project gratis dijeda bila lama tidak dipakai).

## Mencetak struk thermal

Dari jendela struk, tekan **Cetak** untuk mengunduh file struk. Buka file itu, lalu jendela cetak muncul otomatis. Pilih printer thermal dan ukuran kertas yang sesuai. Alternatifnya, unduh **PDF** dan cetak dari aplikasi printer.
