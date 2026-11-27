# Retail Sales Performance Dashboard — Q3 2026 (PT Nusantara Mart)

![Dashboard Charts Preview](assets/dashboard-charts-preview.png)

## Project Overview
Proyek ini merupakan studi kasus analisis data penjualan ritel selama Kuartal 3 tahun 2026 (**Juli – September 2026**) di 4 cabang operasional Jabodetabek (**Bekasi, Jakarta Timur, Bogor, dan Depok**). 

Analisis dilakukan menggunakan **Microsoft Excel** dengan menggabungkan log transaksi mentah dan tabel referensi produk melalui fungsi `VLOOKUP`, melakukan agregasi multidimensi menggunakan **Pivot Table**, serta menyajikan ringkasan indikator kinerja utama (**KPI**) dalam bentuk **Interactive Executive Dashboard**.

---

## Struktur Folder Repositori
```text
retail-sales-dashboard-q3-2026/
├── assets/
│   └── dashboard-charts-preview.png   # Visualisasi grafik ringkasan performa cabang & tren bulanan
├── data/
│   └── lat1.xlsx                      # File utama Excel (Dashboard, Pivot, Data Transaksi, Master Produk)
└── README.md                          # Dokumentasi proyek, metodologi, key insights, & rekomendasi bisnis
```

---

## Metodologi & Struktur Workbook (`data/lat1.xlsx`)
Workbook Excel disusun ke dalam 4 *worksheet* terstruktur:
1. **`Master Produk`**: Tabel referensi berisi 6 SKU produk (`PRD-01` s.d. `PRD-06`) lengkap dengan Nama Produk, Kategori, Harga Satuan, HPP Satuan, dan Margin per Unit.
2. **`Data Transaksi`**: 80 baris log transaksi POS yang diperkaya secara otomatis menggunakan rumus `VLOOKUP` untuk menarik atribut produk, menghitung `Total_Omzet`, `Total_HPP`, dan `Profit_Kotor`.
3. **`Pivot`**: Tabel agregasi dinamis untuk merangkum total omzet dan profit kotor berdasarkan **Cabang** serta **Tren Bulanan**.
4. **`Dashboard`**: Halaman utama berisi 4 KPI Cards, tabel ringkasan Pivot, serta visualisasi grafik batang (*Bar Chart*) dan tren garis (*Line Chart*).

---

## Key Insights & Temuan Utama (Q3 2026)

### 1. Ringkasan Eksekutif (KPI)
| Metrik Utama | Hasil Q3 2026 | Keterangan |
| :--- | :--- | :--- |
| **Total Pendapatan (Omzet)** | **Rp 28.616.500** | Dari 80 transaksi (752 unit terjual) |
| **Total Profit Kotor** | **Rp 4.874.000** | Rata-rata margin kotor keseluruhan **17,0%** |
| **Cabang Terbaik** | **Bekasi** | Rp 11.541.000 (40,3% dari total omzet) |
| **Produk Terlaris (Omzet)** | **Beras Premium 5kg** | Rp 15.192.000 (211 unit terjual) |

### 2. Analisis Mendalam
- **Konsentrasi Pendapatan Wilayah Timur (Prinsip Pareto 80/20):**
  Cabang **Bekasi** (Rp 11,54 juta / 40,3%) dan **Jakarta Timur** (Rp 11,33 juta / 39,6%) menyumbang **79,9% dari total pendapatan perusahaan**. Sebaliknya, cabang **Depok** tertinggal di angka **9,4%** (Rp 2,69 juta) akibat frekuensi dan ukuran pembelian (*basket size*) yang lebih rendah.
- **Kesenjangan Volume vs. Margin Produk:**
  - *High Volume, Low Margin:* **Beras Premium 5kg** menyumbang 53,1% dari total omzet (Rp 15,19 juta), namun memiliki margin kotor yang tipis (~13,9%).
  - *Low Volume, High Margin:* **Kopi Bubuk 200g** (margin 31,3%) dan **Sabun Mandi Cair 450ml** (margin 30,4%) memberikan persentase keuntungan tertinggi per unit, tetapi volume penjualannya masih paling rendah (71 dan 41 unit).
- **Lonjakan Musiman pada Bulan Agustus:**
  Omzet bulanan mencapai titik tertinggi pada bulan **Agustus** sebesar **Rp 10.226.500** (tumbuh **+9,9% MoM** dibandingkan Juli sebesar Rp 9.303.500), sebelum kembali stabil di angka **Rp 9.086.500** pada bulan September.

---

## Rekomendasi Strategis (Actionable Recommendations)
1. **Strategi *Product Bundling* & *Cross-Selling*:** Menggabungkan produk berputar cepat (*Beras Premium 5kg*) dengan produk bermargin tinggi (*Kopi Bubuk 200g* atau *Susu UHT 1L*) di cabang Bekasi dan Jakarta Timur untuk meningkatkan margin profit keseluruhan.
2. **Optimasi Cabang Depok:** Melakukan evaluasi ketersediaan stok dan meluncurkan promosi lokal khusus cabang Depok untuk mendongkrak jumlah unit per transaksi.
3. **Replikasi Kampanye Bulan Agustus:** Menganalisis pola belanja pelanggan selama bulan Agustus sebagai acuan program promosi pada kuartal berikutnya (Q4).
