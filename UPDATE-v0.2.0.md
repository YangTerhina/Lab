# WEALTH LAB v0.2.0 — Real-Life Forecast

## Pembaruan (jangan buat repository baru)
1. Buka WEALTH LAB versi lama → Data & Settings → ekspor backup semua ruang data (simpan secara pribadi, jangan unggah ke GitHub).
2. Ekstrak ZIP ini. Upload seluruh file di dalamnya ke root repository GitHub Pages yang sudah digunakan; ganti file lama dengan nama yang sama. Commit ke branch yang digunakan oleh Pages.
3. Setelah deployment selesai, buka URL lama di Safari, reload, tutup dan buka kembali PWA jika masih versi lama. Pastikan footer desktop menunjukkan v0.2.0. Jika masih lama, ulangi reload setelah beberapa saat. Jangan hapus data situs sebagai langkah pertama.
4. Database IndexedDB menggunakan nama dan versi yang sama, dengan migrasi tambahan jadwal; data sebelumnya diharapkan tetap tersedia pada origin/perangkat yang sama. Bila tidak, restore backup v0.1 melalui Data & Settings. Uji dengan data kecil dahulu.
5. Jangan unggah file backup keuangan ke repository publik. Backup format v1 tetap dapat dibaca oleh versi baru; backup berisi fitur baru tidak ditujukan untuk downgrade ke v0.1.

## Cara memakai proyeksi
- Real Life → Akun: catat saldo kas/rekening awal (jangan masukkan aset nonkas sebagai saldo akun).
- Real Life → Aset & utang: masukkan nilai aset nonkas dan pokok utang tersisa, berikut jatuh tempo sesuai perjanjian.
- Real Life → Jadwal rutin: masukkan pemasukan harian/mingguan/bulanan (tanggal pertama sebagai patokan), pengeluaran rutin, biaya sekali, dan cicilan. Jadwal pembayaran utang berisi pokok dan bunga/biaya terpisah. Tentukan tanggal akhir bila tidak berlangsung terus.
- Real Life → Proyeksi & pelunasan: pilih jumlah hari, target pelunasan lebih awal, cadangan minimum, antisipasi kebutuhan dalam beberapa hari ke depan, dan apakah seluruh sisa utang wajib dibayar pada jatuh tempo. Bandingkan jadwal dengan pelunasan ekstra. Lihat tabel tanggal, saldo, sisa pokok, dan kekurangan dana.
- Bila pemasukan/cicilan terjadwal benar-benar terjadi, gunakan Jadwal rutin → Catat aktual; ini mencegah jadwal yang sama dihitung dua kali. Jangan catat ulang transaksi tersebut secara manual. Pilih tanggal jadwal dan tanggal aktual. Transaksi aktual tidak boleh bertanggal masa depan.
- Pembayaran utang yang tidak berasal dari jadwal: Transaksi → Pembayaran utang atau Aset & utang → Bayar. Saldo kas turun sebesar pokok + biaya, pokok utang turun sebesar pokok. Penghapusan transaksi mengembalikan pokok. Utang dengan riwayat transaksi tidak dapat dihapus untuk menjaga integritas data.
- Tema terang/gelap: Data & Settings → Tampilan.

## Asumsi dan batasan
Proyeksi mulai hari ini dari saldo aktual, hanya jadwal yang belum dikonfirmasi dari hari ini ke depan. Jadwal lama tidak otomatis menjadi transaksi. Akun digabung dalam proyeksi, bukan proyeksi saldo tiap rekening. Pemasukan diasumsikan masuk sebelum pembayaran pada hari sama. Aset nonkas tetap pada nilai saat ini dan tidak dijual otomatis. Pelunasan ekstra mengikuti urutan jatuh tempo dan menghormati cadangan serta kebutuhan dalam jendela antisipasi. Pembayaran wajib dapat mengurangi cadangan dan ditandai bila kurang dana. Skenario tidak memindahkan uang atau melakukan pembayaran nyata. Biaya pelunasan dini, bunga berjalan, dan persyaratan kreditur tidak diketahui; masukkan biaya tetap yang diketahui dan konfirmasi syarat pelunasan sebelum bertindak. Proyeksi bukan jaminan atau optimasi global; jadwal di luar jendela antisipasi dapat menimbulkan defisit. What-If lama tetap tersedia secara terpisah.

## Pengujian
Node: test-engine.js dan test-projection.js. UI diuji melalui Chromium dengan HTML/CSS/script disisipkan dan penyimpanan dimock karena navigasi lokal/HTTPS diblokir oleh lingkungan. Pemasukan rutin, proyeksi, dan pembayaran aktual diuji; IndexedDB, service worker, instalasi dan reload di Safari iPhone perlu diuji pada deployment nyata. Semua fitur lama tetap ada; tidak ada data pribadi nyata dalam ZIP.
