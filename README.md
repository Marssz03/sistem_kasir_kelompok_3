# sistem_kasir_kelompok_3

Aplikasi kasir berbasis Command Line Interface (CLI) yang dibangun menggunakan bahasa C dengan struktur kode modular. Aplikasi ini mencakup sistem autentikasi kasir, manajemen inventori (restock & tanggal kedaluwarsa), transaksi penjualan dengan keranjang belanja, serta dukungan tiga metode pembayaran (QRIS, Transfer Bank Virtual Account, dan Cash).

---

## Fitur Utama

* **Autentikasi & Sesi Kasir:** Login dengan validasi username dan password, dilengkapi pencatatan waktu login otomatis maupun manual[cite: 35].
* **Pencarian Barang Fleksibel:** Pemilihan barang pada menu transaksi maupun restock dapat dilakukan menggunakan **nomor urut (`1`–`8`)** atau **kode barcode (`100001`–`100008`)**[cite: 25, 36, 38].
* **Transaksi Kasir & Keranjang Belanja:**
  * Menampilkan katalog produk lengkap (nomor urut, barcode, nama, harga, stok, tanggal masuk, dan tanggal kedaluwarsa)[cite: 36].
  * Validasi ketersediaan stok secara real-time dan kalkulasi otomatis total belanja sementara[cite: 38].
  * Pencetakan struk belanja rincian item[cite: 38].
* **3 Metode Pembayaran:**
  * **QRIS:** Menampilkan kode QR dari file eksternal `qris_qr.txt` beserta nominal tagihan.
  * **Transfer Bank (Virtual Account):** Mendukung pilihan bank (BCA, Mandiri, BRI, BNI) dengan pembuatan nomor Virtual Account otomatis[cite: 37, 38].
  * **Cash:** Menghitung uang kembalian secara otomatis dan memvalidasi jika uang tunai kurang[cite: 38].
* **Manajemen Inventori (Restock):** Menambah jumlah stok barang serta memperbarui tanggal masuk dan tanggal kedaluwarsa (`DD-MM-YYYY`)[cite: 36].

---

## Struktur Folder

```text
Sistem_Kasir_Modular/
├── include/                # File header (.h) untuk deklarasi struct dan prototipe fungsi
│   ├── auth.h              # Deklarasi fungsi login[cite: 30]
│   ├── inventori.h         # Deklarasi katalog, pencarian barang, dan restock[cite: 31]
│   ├── models.h            # Definisi struct (User, SesiKasir, Barang, ItemKeranjang) & konstanta[cite: 28]
│   ├── pembayaran.h        # Deklarasi fungsi pembayaran QRIS & Virtual Account[cite: 32]
│   ├── transaksi.h         # Deklarasi halaman transaksi kasir[cite: 33]
│   └── utils.h             # Deklarasi fungsi utilitas (clear screen, buffer, tanggal)[cite: 29]
├── src/                    # File implementasi modul (.c)[cite: 27]
│   ├── auth.c[cite: 27]
│   ├── inventori.c[cite: 27]
│   ├── pembayaran.c[cite: 27]
│   ├── transaksi.c[cite: 27]
│   └── utils.c[cite: 27]
├── main.c                  # Entry point program, inisialisasi data awal, dan menu utama[cite: 25, 27]
├── qris_qr.txt             # Template ASCII QR Code untuk pembayaran QRIS[cite: 26, 27]
├── Makefile                # Konfigurasi build otomatis menggunakan make[cite: 19]
└── README.md               # Dokumentasi proyek[cite: 27]
