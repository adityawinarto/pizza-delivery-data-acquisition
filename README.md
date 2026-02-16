## 📊 Dataset

**Sumber:** Enhanced Pizza Sales Data (2024–2025)

Dataset ini merupakan dataset sekunder terstruktur yang terdiri atas lebih dari 1000 entri transaksi penjualan pizza. Data mencakup berbagai variabel numerik dan kategorikal yang dapat digunakan untuk menganalisis pola pemesanan, efisiensi pengiriman, dan preferensi konsumen.

## 🔍 Variabel Utama

Dataset mencakup variabel-variabel berikut:

| Nama Kolom | Tipe Data | Deskripsi |
|------------|-----------|-----------|
| Pizza type | Categorical | Jenis pizza (Vegetable/Non vegetable) |
| Pizza size | Categorical | Ukuran pizza (Small/Medium/Large/XL) |
| Order time | DateTime | Tanggal dan waktu pemesanan |
| Order ID | String | ID unik pesanan |
| Delivery time | Integer | Waktu pengiriman (menit) |
| Delivery distance | Float | Jarak pengiriman (Km) |
| Payment method | Categorical | Metode pembayaran (Cash/Card) |
| Estimated Duration | Float | Estimasi waktu persiapan (menit) |
| Pizza complexity | Integer | Ukuran dan jumlah topping |
| Payment Category | String | Kategori pembayaran (Online/Offline) |

## 🎯 Potensi Analisis

Dataset ini dapat digunakan untuk berbagai analisis, antara lain:

- **Preferensi Konsumen**: Mengidentifikasi tipe dan ukuran pizza paling diminati
- **Efisiensi Pengiriman**: Menilai pengaruh jarak terhadap waktu pengiriman
- **Pola Pemesanan**: Menganalisis tren waktu pemesanan (harian/musiman)
- **Manajemen Inventaris**: Optimalisasi stok berdasarkan pola pembelian
- **Strategi Pembayaran**: Memahami preferensi metode pembayaran untuk promosi
- **Kompleksitas Produksi**: Menilai pengaruh tingkat kerumitan menu terhadap waktu produksi

## ❓ Pertanyaan Penelitian

### Replikasi Pertanyaan (10 pertanyaan)
1. Tipe pizza apa yang paling banyak diminati oleh customer?
2. Ukuran pizza apa yang paling banyak terjual ke customer?
3. Kapan restaurant menerima banyak pesanan dari customer?
4. Bagaimana restaurant mengetahui urutan pemesanan yang dilakukan customer?
5. Berapa lama waktu pengiriman yang dibutuhkan saat delivery?
6. Berapa kilometer jarak pengiriman yang akan ditempuh oleh deliver?
7. Apa saja metode pembayaran yang akan digunakan customer?
8. Berapa lama estimasi waktu yang dibutuhkan dalam menyiapkan pesanan?
9. Seberapa besar pengaruh kompleksitas pizza terhadap estimasi waktu pembuatan?
10. Apa saja tipe pembayaran dilakukan oleh customer?

### Pertanyaan Baru (3 pertanyaan)
1. **Berapa harga pizza yang dipesan oleh customer?**
   - Untuk memahami distribusi harga dan strategi penetapan harga
   - Hipotesis: Harga bervariasi berdasarkan Pizza Type dan Toppings Count

2. **Berapa jumlah pizza yang dipesan oleh customer?**
   - Untuk memahami perilaku pembelian dan ukuran pesanan tipikal
   - Hipotesis: Jumlah pizza lebih tinggi pada akhir pekan

3. **Berapa harga total pesanan pizza yang dipesan oleh customer?**
   - Untuk mengukur nilai transaksi dan analisis revenue
   - Hipotesis: Harga total lebih tinggi saat jam sibuk atau dengan pembayaran Credit Card
