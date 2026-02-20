# 📊 FMCG Sales Data Analysis 2025

Selamat datang di repository proyek analisis data FMCG (Fast-Moving Consumer Goods). Proyek ini bertujuan untuk mengevaluasi performa penjualan, efektivitas promosi, dan perilaku konsumen guna memberikan rekomendasi strategis bagi bisnis.

---

## 📌 Deskripsi Proyek

Analisis ini menggunakan dataset penjualan retail yang mencakup informasi produk, kategori, harga, status transaksi, hingga lokasi pelanggan. Fokus utama adalah mengidentifikasi produk penyumbang revenue terbesar, tren bulanan, serta menganalisis efisiensi operasional berdasarkan status transaksi.

## 🚀 Temuan Utama (Key Insights)

Berdasarkan analisis data, berikut adalah poin-poin penting yang ditemukan:

1. **Volume vs Value:**
   - **Minyak Goreng** adalah produk paling laris secara kuantitas (1.056 unit).
   - **Kopi** adalah penyumbang pendapatan terbesar (Rp 33.696.250) karena nilai transaksinya yang lebih tinggi.
2. **Efisiensi Operasional:**
   - **Success Rate hanya 25.21%**. Mayoritas pesanan berstatus _Failed_, _Pending_, atau _Returned_. Ini mengindikasikan perlunya audit pada sistem pembayaran atau logistik.
3. **Anomali Geografis:**
   - **Samarinda** memiliki total order (minat pasar) tertinggi, namun **Medan** memberikan pendapatan riil (_Success_) terbesar. Hal ini menunjukkan tingkat kegagalan transaksi yang tinggi di wilayah Samarinda.
4. **Dampak Promosi:**
   - Pemberian diskon tidak meningkatkan volume pembelian secara signifikan. Perlu evaluasi strategi promo agar tidak memotong margin keuntungan secara sia-sia.

## 🛠️ Tech Stack & Tools

- **Language:** Python 3.x
- **Environment:** Jupyter Notebook / VS Code
- **Libraries:**
  - `Pandas`: Manipulasi dan pembersihan data.
  - `Matplotlib` & `Seaborn`: Visualisasi data interaktif dan statis.
  - `OS`: Manajemen file sistem.

## 📂 Struktur File

- `Data_FMCG_BT.csv`: Dataset utama penjualan.
- `Analisis_FMCG.ipynb`: Notebook kodingan lengkap dari preprocessing hingga visualisasi.
- `README.md`: Dokumentasi proyek.

## 📊 Cara Menggunakan

1. Clone repository ini.
2. Pastikan library `pandas`, `seaborn`, dan `matplotlib` sudah terinstal (`pip install pandas seaborn matplotlib`).
3. Buka file `.ipynb` di VS Code atau Jupyter Notebook.
4. Pastikan file dataset berada di folder yang sama dengan file notebook.
5. Jalankan semua cell untuk melihat hasil analisis.
