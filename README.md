# FINORA Core v1.0

PWA pengelolaan keuangan pribadi berbasis HTML, CSS, JavaScript, dan IndexedDB.

## Fitur
- Dashboard saldo gabungan, pemasukan/pengeluaran bulan berjalan, dompet, grafik 6 bulan, transaksi terbaru.
- Multi-dompet manual: tunai, rekening bank, e-wallet, tabungan, lainnya.
- Transaksi pemasukan, pengeluaran, transfer, edit, hapus, pencarian, filter tanggal dan jenis.
- Target tabungan dan progres sederhana.
- Statistik periode bulan/tahun, kategori pengeluaran, ekspor CSV.
- Backup dan restore JSON.
- PWA offline shell.

## Menjalankan
Jalankan melalui localhost atau hosting HTTPS (misalnya GitHub Pages). Jangan membuka file index.html langsung untuk menguji Service Worker.

## Catatan
- Data disimpan lokal di IndexedDB browser perangkat.
- Belum ada sinkronisasi cloud atau koneksi langsung ke bank/e-wallet.
- Setoran target tabungan pada versi ini hanya mengubah progres target; belum mengubah saldo dompet.
- Push notification, anggaran lanjutan, jadwal/tagihan, dan laporan PDF belum termasuk Core v1.0.
- Ekspor backup secara berkala. Menghapus data browser dapat menghapus data lokal.
