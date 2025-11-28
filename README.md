# 📊 Identifikasi Jam Sibuk dan Menu Populer untuk Mengurangi Waktu Tunggu Restoran

## 📝 Table of Contents
1. [Deskripsi Proyek](#deskripsi-proyek)
2. [Struktur Repository](#struktur-repository)
3. [Problem Statement](#problem-statement)
4. [Latar Belakang](#latar-belakang)
5. [Dataset](#dataset)
6. [Analisis & Insight](#analisis--insight)
    - [Jam Sibuk](#1-jam-sibuk)
    - [Menu Paling Sering Dipesan](#2-menu-paling-sering-dipesan)
    - [Kategori Menu](#3-kategori-menu)
    - [Metode Pembayaran](#4-metode-pembayaran)
    - [Estimasi Waktu Tunggu](#5-estimasi-waktu-tunggu)
    - [Statistik Inferensial](#6-statistik-inferensial)
7. [Rekomendasi Bisnis](#rekomendasi-bisnis)
8. [Kesimpulan Ringkas](#kesimpulan-ringkas)
9. [Metode & Tools](#metode--tools)
10. [Dashboard Tableau](#dashboard-tableau)
11. [Referensi Tambahan](#referensi-tambahan)

---

## 📝 Deskripsi Proyek
Repositori ini menyajikan proyek analisis data untuk membantu restoran memahami kapan waktu tersibuk dan menu apa saja yang berpotensi menyebabkan antrean panjang. Dengan menganalisis data transaksi, proyek ini memberikan insight operasional terkait perilaku pelanggan, jam sibuk, menu populer, kategori makanan, metode pembayaran, dan estimasi waktu tunggu.

---

## 📁 Struktur Repository
- `README.md` — Dokumentasi proyek  
- `notebook.ipynb` — Notebook analisis data lengkap  
- `restaurant_orders.csv` — Dataset asli  
- `clean_data.csv` — Dataset hasil cleaning

---

## 🎯 Problem Statement
Manajemen ingin mengetahui:  
- Jam-jam sibuk restoran  
- Menu yang sering menyebabkan keterlambatan  
- Hubungan antara jumlah pesanan dan estimasi waktu tunggu  

**Target:** Mengurangi waktu tunggu rata-rata sebesar **15%** dalam 1 bulan.

---

## 🏢 Latar Belakang
Waktu tunggu menjadi faktor penting dalam kepuasan pelanggan; semakin lama waktu tunggu, semakin besar risiko pelanggan pindah ke kompetitor. Dengan analisis data transaksi, restoran dapat:  
- Menentukan jam operasional paling sibuk  
- Mengetahui menu yang berpotensi menimbulkan keterlambatan  
- Mengoptimalkan staf dan persiapan bahan

---

## 📚 Dataset
**Sumber:** Kaggle – *restaurant_orders.csv*  
**Jumlah Data:** 500 baris × 10 kolom, tanpa missing value  

### 📄 Deskripsi Kolom
- `Order_ID`, `Customer Name`, `Food_Item`, `Category`, `Quantity`, `Price`, `Payment_Method`, `Order_Time`, `Hour`, `Unit_Price`

---

## 🔍 Analisis & Insight

### 1. Jam Sibuk
- Top 3 jam sibuk: **12, 14, 8**  
- **Insight:** Tambah staf dan persiapkan bahan/menu populer agar waktu tunggu minimal.

### 2. Menu Paling Sering Dipesan
- Top 3 menu: **Pizza, Brownie, Fries**  
- **Insight:** Menu populer berpotensi menjadi bottleneck → pertimbangkan pre-cooking.

### 3. Kategori Menu
- Kategori paling dominan: **Main**  
- **Insight:** Fokus efisiensi dapur pada kategori ini karena volume tinggi.

### 4. Metode Pembayaran
- Distribusi: Cash (26.4%), Credit Card (25.6%), Online Payment (24.2%), Debit (23.8%)  
- **Insight:** Pastikan sistem pembayaran cepat dan efisien untuk semua metode.

### 5. Estimasi Waktu Tunggu
- Rata-rata transaksi: 3 item  
- Estimated Wait Time rata-rata: ~20 menit (min: 3.12, max: 37.49 menit)  
- Korelasi Quantity vs Estimated Wait Time: 0.01 → **tidak signifikan**  
- **Insight:** Waktu tunggu dipengaruhi faktor lain selain jumlah item (menu populer, jam sibuk).

### 6. Statistik Inferensial
- T-Test Price Jam Sibuk vs Normal: T-Statistic = 1.091, P-Value = 0.278 → **tidak signifikan**  
- **Insight:** Nilai transaksi mirip antara jam sibuk dan normal, fokus pengurangan waktu tunggu pada efisiensi dapur dan alokasi staf.

---

## 🔑 Rekomendasi Bisnis
1. **Alokasi Staf & Persiapan Bahan**  
   Fokus pada jam sibuk (12, 14, 8) dan menu populer (Pizza, Brownie, Fries).  

2. **Pre-Cooking Menu Populer**  
   Persiapkan sebagian menu sebelumnya untuk mempercepat penyajian.

3. **Optimasi Proses Dapur**  
   Efisiensi workflow lebih penting daripada hanya mengurangi jumlah item.

4. **Monitoring Pelayanan**  
   Evaluasi transaksi ekstrem & waktu tunggu secara berkala.

5. **Strategi Jam Normal**  
   Gunakan promo untuk menarik pelanggan tambahan tanpa memengaruhi jam sibuk.

---

## 📌 Kesimpulan Ringkas
Jam sibuk terjadi pada pukul **12, 14, dan 8**, menu populer adalah **Pizza, Brownie, dan Fries**, kategori Main paling dominan, dan metode pembayaran tersebar merata. Rata-rata transaksi terdiri dari 3 item dengan estimasi waktu tunggu ~20 menit. Jumlah item tidak signifikan memengaruhi waktu tunggu, dan nilai transaksi antara jam sibuk dan normal tidak berbeda signifikan.  

**Fokus pengurangan waktu tunggu:** efisiensi dapur, alokasi staf, pre-cooking menu populer, dan pemanfaatan promo di jam normal.

---

## 🛠️ Metode & Tools
- **Python Libraries:** Pandas, Matplotlib, Seaborn, Scipy
- **Dashboard:** Tableau  
- **Metode:** Data cleaning, analisis deskriptif & inferensial, visualisasi

---

## 🔗 Dashboard Tableau
- **Data Visualization:** [Link Tableau](https://public.tableau.com/app/profile/annisa.herliansyah/viz/DataVisualization_17575217105160/RestaurantSalesDashboard)  

---

## 📖 Referensi Tambahan
- [GitHub Markdown Guide](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)  
- [How to Write a Good README](https://www.freecodecamp.org/news/how-to-write-a-good-readme-file/)
