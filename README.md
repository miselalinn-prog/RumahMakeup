# RumahMakeupID

Aplikasi web Rumah MakeUp (by Bennymart) — Minor Project SIS BINUS, Kelompok 2.
Tampilan mengikuti **Figma Page 1** (layar Customer, Mira AI, Beauty Class, Admin & Gudang, termasuk revisi dosen 6 Des). Foto produk, poster kelas, dan foto review before–after diambil langsung dari file Figma. Semua tombol berfungsi; data disimpan di **localStorage** browser, dan Mira AI berjalan sebagai **simulasi** (rule-based, tanpa server).

## Akun demo
| Peran | Email | Password |
|---|---|---|
| Customer | stella@email.com | demo123 |
| Admin | admin@rumahmakeup.id | demo123 |
| Gudang | gudang@rumahmakeup.id | demo123 |

Di halaman login ada tombol "masuk cepat" untuk ketiga akun. Data bisa dikembalikan ke awal lewat **Akun → Reset data demo** (atau menu di sidebar Admin/Gudang).

## Fitur per use case
**Customer**
- Registrasi, login, personalisasi 4 langkah → **Lihat Hasil → Hasil Analisis AI (S.5-5)** → Home; scan wajah dari langkah 2 juga membuka Hasil Analisis
- Beranda (banner, kategori, Beauty Rush, rekomendasi, kelas terdekat), Shop (cari, filter, urutkan)
- Detail produk (shade + stok, Cara Pakai, Ingredients, kecocokan, review), wishlist
- Keranjang (pilih, qty, ganti shade, voucher `PERTAMA25` / `GLOW10`, progres gratis ongkir)
- Checkout (Delivery/Pick Up, Reguler/Same Day, VA/QRIS) → pembayaran dengan hitung mundur → sukses → lacak pesanan → "Pesanan diterima"
- Lihat review (filter acara/undertone, foto before–after) & tulis review (Produk → Filter → Foto → Catatan → Rating)
- Mira AI: pertanyaan acara selalu di awal → pakai scan terakhir / scan ulang (kamera asli bila diizinkan) → hasil → 10 rekomendasi dengan checklist + filter lanjutan + chat di halaman rekomendasi → keranjang; chat langsung; riwayat chat (drawer)
- Beauty Class: jenis kelas, kalender, lokasi, detail, daftar, bayar, e-tiket QR, tambah ke kalender (.ics), Kelas Saya
- Akun: info, edit profil, alamat, riwayat pesanan, logout

**Admin**: Dashboard, Laporan Penjualan & Laporan Tren AI (7 hari / 30 hari / 12 bulan, ekspor PDF), Jadwal Beauty Class (buat jadwal + cek bentrok), Kelola Schedule Class (kalender bulan/minggu/daftar, detail & pendaftar, ubah/batalkan).

**Gudang**: Stok Produk (KPI, registrasi cepat, pesanan siap dikirim), Registrasi Produk (varian, harga & stok, unggah gambar), Update Stok (tambah/kurangi/set ulang + riwayat), Pengiriman Pesanan (kemas → kurir & resi → kirim, cetak label).

## Menjalankan di komputer
Tidak perlu build. Cukup sajikan folder ini sebagai file statis:
```bash
python3 -m http.server 8000   # lalu buka http://localhost:8000
```
(Kamera untuk scan wajah hanya aktif di `localhost` atau HTTPS.)

## Deploy ke Vercel
1. Buat repo baru di GitHub, lalu push folder ini:
   ```bash
   git remote add origin https://github.com/<username>/rumahmakeupid.git
   git branch -M main
   git push -u origin main
   ```
2. Buka vercel.com → **Add New… → Project** → pilih repo tersebut.
3. Framework Preset: **Other**. Build Command & Output Directory dikosongkan. Klik **Deploy**.

## Struktur
```
index.html          titik masuk
vercel.json         konfigurasi Vercel (izin kamera)
assets/             logo, ilustrasi Mira, foto review
src/data.js         data awal (produk, kelas, pesanan contoh, akun demo)
src/ui.js           penyimpanan localStorage, format, ikon, packshot produk
src/core.js         router hash, aksi tombol, komponen bersama
src/customer.js     onboarding, login, personalisasi, beranda, shop, produk, review
src/customer2.js    keranjang, checkout, pembayaran, pesanan, Beauty Class, akun
src/mira.js         Mira AI (simulasi): acara, scan, hasil, rekomendasi, chat
src/admin.js        panel Admin & Gudang
src/styles.css      dasar design system
src/fig.css         komponen sesuai Figma Page 1 (mobile + desktop admin)
```
