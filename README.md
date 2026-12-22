# Tuntas Motor — Template Booking Servis Motor

Template halaman booking satu berkas untuk bengkel motor di Indonesia. Pengunjung memilih hari, jam masuk pit, layanan utama, dan tambahan, lalu melihat estimasi selesai dan estimasi total yang berubah langsung mengikuti pilihan.

Demo: https://yanuarmdhn.github.io/tuntas-motor-booking-template/

![Tampilan desktop](screenshots/preview-desktop.png)

![Tampilan ponsel](screenshots/preview-mobile.png)

## Fitur

- Papan jadwal bergaya papan keberangkatan: putih, hitam, dan merah sinyal. Baris hari di papan bisa diklik untuk langsung memilih hari itu.
- Pilihan hari Senin sampai Sabtu, 4–9 Januari 2027, lengkap dengan jumlah slot yang masih kosong.
- Jam masuk pit 08.00–18.00. Jam yang sudah penuh tampil bertuliskan “penuh” dan tidak bisa dipilih. Isi jam penuh berbeda untuk tiap hari.
- Enam layanan utama: servis berkala, ganti oli mesin, servis CVT matic, rem dan ban, kelistrikan dan aki, dan servis injeksi. Harga Rp 75.000 sampai Rp 135.000, masing-masing dengan lama pengerjaan.
- Tambahan yang bisa dicentang: cuci motor, oli gardan, dan jemput motor.
- Estimasi selesai dan estimasi total dihitung langsung. Servis CVT matic 45 menit ditambah oli gardan 15 menit menjadi 60 menit, dan totalnya ikut berubah.
- Peringatan otomatis kalau estimasi selesai melewati jam tutup 19.00.
- Tombol salin ringkasan untuk WhatsApp, lengkap dengan pratinjau teksnya dan pemberitahuan setelah tersalin. Tombol ini hanya menyalin teks, tidak mengirim apa pun dan tidak berpura-pura booking sudah terkirim.
- Info bengkel: buka sampai 19.00, garansi 14 hari atau 500 km, dan penjelasan pit 1 sampai pit 3.
- Tanya jawab soal jenis motor yang diterima, datang tanpa booking, harga, jemput motor, dan garansi.
- Nyaman di ponsel: papan jadwal berubah menjadi tumpukan baris, tombol dan slot jam minimal 44 piksel, teks isi minimal 15 piksel, dan tidak ada gulir menyamping di lebar 390 piksel.

## Cara menyesuaikan

Semua ada di `index.html`. CSS dan JavaScript ditulis di dalam berkas yang sama, jadi tidak ada proses bangun dan tidak ada pustaka luar.

- **Nama dan tulisan bengkel** — ubah teks “Tuntas Motor”, jam buka, dan isi tanya jawab langsung di bagian HTML.
- **Hari dan tanggal** — ubah daftar `HARI` di bagian JavaScript.
- **Jam penuh** — ubah `JAM_PENUH`. Tulis jam yang sudah diambil untuk tiap hari, misalnya `"Sabtu": ["08.00", "09.00"]`. Jumlah slot kosong di papan ikut terhitung sendiri.
- **Layanan dan harga** — ubah daftar `LAYANAN`. Setiap layanan punya `nama`, `harga`, `menit`, dan `ket`.
- **Tambahan** — ubah daftar `TAMBAHAN` dengan pola yang sama. Isi `menit: 0` untuk tambahan yang tidak menambah waktu di pit, seperti jemput motor.
- **Warna** — ubah variabel `--merah`, `--hitam`, dan `--putih` di awal bagian CSS.
- **Pilihan awal** — ubah objek `pilihan` kalau ingin hari, jam, atau layanan awal yang berbeda.

## Catatan

Ini halaman statis. Tidak ada server, basis data, atau pengiriman formulir di belakangnya. Booking dianggap masuk setelah pengunjung menempel ringkasan ke WhatsApp bengkel dan bengkel membalas bahwa slotnya masih kosong. Jam penuh di halaman ini juga tidak berubah sendiri, jadi perbarui `JAM_PENUH` mengikuti jadwal bengkel, atau sambungkan ke sistem booking sendiri kalau nanti dibutuhkan.

Buka `index.html` langsung di browser untuk mencobanya, atau unggah berkasnya ke layanan halaman statis mana pun.
