# DIBGI Kasir — Demo dan Panduan Pengguna

Diperbarui 21 November 2026.

## Link
| Halaman | Link | Catatan |
|---|---|---|
| Aplikasi asli (publik) | https://claude.ai/artifact/46nCzcYWK2FFmXm7q7c7BY | Masih versi 1.0, belum ada tombol demo |
| Demo Toko Kelontong | https://claude.ai/artifact/1HUyeRZz3N2f9D9GgBjFFD | Privat sampai dibagikan |
| Demo Kafe | https://claude.ai/artifact/G6kQcdrw4UeB2sVsX7iGmi | Privat sampai dibagikan |

## Isi demo (data fiktif, dibuat ulang setiap kali dibuka, relatif ke hari ini)
- **Toko Kelontong Berkah Jaya**: 16 produk (sembako, mie & minuman, rumah tangga), 60 hari, ±2.100 transaksi, mayoritas tunai. Ada belanja stok otomatis saat menipis, gaji 1 penjaga, listrik, bensin ke pasar. Margin ±14%, laba bersih ±Rp1,7 juta/bulan.
- **Kafe Senja**: 13 menu (kopi, non-kopi, makanan), 60 hari, ±2.400 transaksi, mayoritas QRIS. Ada sewa ruko, gaji 2 barista, listrik, Wi-Fi. Margin ±63%.
- Untuk tiap produk sudah dicek: stok awal + isi ulang − terjual = stok akhir. Tidak ada stok minus, dan semua kembalian tunai benar.
- Perubahan di demo tidak disimpan.

## Perubahan di v1.1 (file DIBGI_Kasir_v1.1.html)
- Tombol "Demo Toko Kelontong" dan "Demo Kafe" di Beranda (saat data masih kosong) dan di Pengaturan.
- Struk: teks panjang (nama toko, pesan penutup, nama produk) sekarang turun ke baris berikutnya, tidak terpotong.
- Penyimpanan cadangan: bila akun hanya punya akses lihat ke cloud, data otomatis disimpan di perangkat. Tidak ada lagi "Gagal simpan" yang terus-menerus.
- Transaksi disimpan per hari, supaya dokumen cloud tidak melewati batas 256 KB untuk toko yang ramai.
- Riwayat di Laporan menampilkan 200 transaksi terbaru. "Salin CSV" tetap menyalin semuanya.

## Ebook
Ebook_Panduan_Pengguna_DIBGI_Kasir.pdf, 30 halaman. Isi: pendahuluan, 10 bab (layar & penyimpanan, Pengaturan, Produk & Stok, Kasir, Pengeluaran, Beranda, Laporan, rutinitas, contoh satu hari, masalah & solusi), dan 3 lampiran (lembar kerja, checklist, link demo + ringkasan fitur).
