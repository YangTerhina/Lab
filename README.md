# WEALTH LAB — v0.1.0 (Foundation / MVP)

Aplikasi web lokal-first untuk pembelajaran, simulasi virtual dan pengelolaan keuangan nyata. Tidak membutuhkan API key, build tool, rekening bank, atau langganan tambahan. Seluruh kode dapat dihosting secara statis melalui GitHub Pages.

## Cara memasang melalui GitHub Pages
1. Ekstrak ZIP ini. Pastikan `index.html`, `style.css`, `app.js`, `engine.js`, `curriculum.js`, `manifest.webmanifest`, `sw.js` dan kedua ikon PNG berada di folder yang sama.
2. Buat repository GitHub baru, misalnya `wealth-lab`. Untuk GitHub Pages gratis gunakan repository public. Jangan unggah data keuangan atau backup ke repository.
3. Di repository, pilih Add file → Upload files. Unggah isi folder (bukan ZIP atau folder pembungkus), lalu Commit changes.
4. Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save. Jika nama branch berbeda, pilih branch yang berisi file.
5. Setelah GitHub selesai membangun Pages, buka alamat yang ditampilkan pada Settings → Pages. Biasanya `https://USERNAME.github.io/wealth-lab/`.
6. Pada iPhone, buka alamat itu di Safari, pilih Bagikan → Tambahkan ke Layar Utama. Aktifkan opsi Buka sebagai App Web apabila ditampilkan. Buka dari ikon layar utama.
7. Uji dengan data fiktif: tambah akun, catat transaksi, tutup dan buka kembali, pastikan saldo sama. Buat backup, uji restore, dan uji offline sebelum mengandalkan aplikasi untuk data nyata.

Alternatif desktop untuk pengembangan lokal (jika Python tersedia): dari folder aplikasi jalankan `python -m http.server 8000` lalu buka `http://localhost:8000/`. Membuka index.html langsung tidak dijamin mendukung IndexedDB, enkripsi, atau service worker.

## Mulai belajar
- Academy → Level 1 → Modul 1.1. Baca, lakukan praktik di Labs, isi evaluasi dan refleksi. Minimal 80/100 dan jawaban hitungan benar untuk membuka modul berikutnya. Evaluasi otomatis tidak mengukur kualitas alasan; gunakan mentor untuk review.
- Life Simulator → Realistic. Tiap aksi menghabiskan satu bulan virtual, alasan wajib dicatat, kejadian dapat terjadi dan saldo diteruskan. Hardcore terbuka setelah lima modul awal lulus. Arsip perjalanan tidak dapat dilanjutkan pada versi ini.
- Real Life → Accounts → isi akun dan saldo awal aktual. Transactions → catat pemasukan, pengeluaran atau transfer. Budget → rencana. What-If → uji kondisi baik/normal/buruk tanpa membuat transaksi. Aset nonkas dan utang menggunakan nilai snapshot manual.
- Data & Settings → ekspor backup. Jika pindah perangkat, gunakan restore. Simpan backup di lokasi aman, bukan repository. Data satu browser tidak otomatis tersedia pada perangkat atau browser lain. Hindari membuka banyak tab sekaligus.

## Lingkup versi ini
Tersedia: 40 modul sebagai peta kurikulum (5 modul awal berisi teori, kasus, kuis dan refleksi); 7 kalkulator eksperimen; simulasi 1 keputusan/bulan dengan saldo, gaji, biaya hidup, utang, investasi, resesi, PHK, bonus, biaya mendadak, konsekuensi skill tertunda; transaksi dan transfer nyata; anggaran per bulan; nilai aset/utang; target; proyeksi; playbook; catatan; ekspor CSV transaksi; backup JSON dengan pilihan enkripsi AES-GCM/PBKDF2; IndexedDB (object store terpisah); service worker untuk cache offline.

Belum tersedia: isi penuh 35 modul lanjutan, penilaian mentor otomatis, sandbox dan replay historis, portofolio multi-aset, backtest data historis, keputusan gabungan yang bebas, model waktu/kesehatan dan bisnis virtual yang lengkap, mekanisme pajak, akuntansi lanjutan, feed data live, sinkronisasi cloud. Semua persentase kejadian dan return virtual merupakan asumsi model edukasi, tidak dikalibrasi ke probabilitas nyata.

## Keamanan, pembaruan, dan pengujian
- Tidak ada pengiriman data finansial oleh kode aplikasi. Data lokal belum dienkripsi oleh aplikasi; lindungi perangkat dan browser. Backup tanpa kata sandi juga tidak terenkripsi. Jangan masukkan PIN, OTP, password bank, atau data login.
- Browser bisa menghapus data. Restore mengganti ruang data yang dipilih, bukan menggabungkan. Simpan backup sebelum update, pertahankan URL/origin GitHub Pages yang sama. Untuk versi mendatang, bump cache version di `sw.js`, dan migrasikan data jika schema IndexedDB berubah.
- Pengujian Node: `node test-engine.js`. 6.000 langkah simulasi diperiksa keseimbangan ledger, cash/stock/debt tidak negatif, transfer tidak dihitung pendapatan/pengeluaran, dan kalkulator dasar. Pengujian browser dengan HTML inline mencakup alur kuis, simulasi, transaksi, transfer, anggaran, forecast, 7 Labs, validasi skema backup dan lebar layar 390 px. Navigasi HTTP lokal dan file lokal diblokir lingkungan pengujian, sehingga IndexedDB lintas sesi, round-trip file backup terenkripsi, service worker/offline dan Safari/iPhone belum diuji secara end-to-end.
- Versi awal ini bukan pengganti penasihat keuangan, akuntan, atau perencana pajak. Validasi hasil sebelum keputusan finansial nyata.
