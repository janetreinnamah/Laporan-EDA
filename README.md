# Exploratory Data Analysis (EDA) – Customer Churn Q Optik

## 1. Deskripsi Proyek

Proyek ini merupakan kegiatan Exploratory Data Analysis (EDA) terhadap data transaksi pelanggan Q Optik. Analisis dilakukan untuk memahami karakteristik pelanggan, pola pembelian, kualitas data, serta faktor-faktor yang berkaitan dengan kondisi customer churn.

Proyek ini menjadi tahap eksplorasi dan persiapan data untuk pengembangan sistem prediksi churn pelanggan menggunakan pendekatan Machine Learning berbasis Ensemble Learning.

## 2. Latar Belakang

Kehilangan pelanggan merupakan salah satu permasalahan yang dapat memengaruhi keberlangsungan bisnis. Oleh karena itu, analisis terhadap riwayat transaksi pelanggan diperlukan untuk memahami pola pembelian dan mengidentifikasi pelanggan yang tidak melakukan transaksi kembali dalam periode pengamatan.

Melalui analisis data transaksi Q Optik, diharapkan diperoleh informasi yang dapat mendukung pengembangan sistem prediksi churn serta penyusunan strategi retensi pelanggan yang lebih terarah.

## 3. Tujuan Analisis

1. Memeriksa kualitas dan struktur data transaksi pelanggan.
2. Mengidentifikasi missing values, duplikasi, dan pencilan.
3. Memahami karakteristik dan distribusi data pelanggan.
4. Menganalisis pola pembelian berdasarkan frekuensi, nilai transaksi, dan waktu pembelian.
5. Menganalisis hubungan antarvariabel numerik dan kategorikal.
6. Mengidentifikasi distribusi pelanggan berdasarkan status churn.
7. Menyiapkan informasi dan fitur yang relevan untuk pengembangan model prediksi churn.

## 4. Dataset

Dataset berasal dari catatan transaksi operasional Q Optik yang mencakup periode Maret 2023 hingga Oktober 2026. Data tersebut digunakan untuk menganalisis karakteristik pelanggan dan pola transaksi.

Dataset akhir pelanggan yang digunakan dalam analisis memiliki:
- Jumlah data: 2.260 pelanggan.
- Jumlah atribut awal: 14 kolom.
- Jumlah missing values: 0.

Selanjutnya, dilakukan proses feature engineering dengan menambahkan empat atribut, yaitu `LAST_PURCHASE_MONTH`, `LAST_PURCHASE_DAYOFWEEK`, `LAST_PURCHASE_IS_WEEKEND`, dan `RECENCY_GROUP`. Dengan demikian, dataset hasil feature engineering memiliki 18 kolom.

## 5. Definisi dan Periode Customer Churn

Penentuan status churn menggunakan dua periode:

- Periode observasi: 9 Januari 2024 sampai 2 Januari 2025.
- Periode prediksi: 3 Januari 2025 sampai 13 Oktober 2026.

Pelanggan dikategorikan sebagai churn apabila tidak melakukan transaksi selama periode prediksi. Pelanggan yang melakukan setidaknya satu transaksi dalam periode tersebut dikategorikan sebagai non-churn.

Definisi ini merupakan definisi operasional berdasarkan rentang data yang tersedia dan tidak secara langsung membuktikan bahwa pelanggan telah berhenti menggunakan layanan Q Optik secara permanen.

## 6. Metodologi Analisis

Tahapan analisis meliputi:

1. Pemeriksaan dan inspeksi data.
2. Pemeriksaan kualitas data.
3. Identifikasi dan penanganan missing values.
4. Pemeriksaan duplikasi dan konsistensi data.
5. Analisis karakteristik dan distribusi data.
6. Transformasi data.
7. Analisis hubungan antarvariabel.
8. Deteksi dan penanganan pencilan menggunakan metode Interquartile Range (IQR).
9. Pembentukan dan analisis fitur pelanggan.
10. Analisis distribusi status churn.

## 7. Hasil dan Temuan Utama

### 7.1 Distribusi Status Churn

Dari total 2.260 pelanggan:
- Churn: 1.960 pelanggan (86,73%).
- Non-Churn: 300 pelanggan (13,27%).

Distribusi tersebut menunjukkan adanya ketidakseimbangan kelas (class imbalance).

### 7.2 Karakteristik Pembelian

- Rata-rata FREQUENCY sebesar 1,16 dengan median 1.
- Rata-rata MONETARY sebesar Rp610.143,80.
- Rata-rata AVG_PURCHASE sebesar Rp528.068,80.
- Rata-rata PRODUCT_DIVERSITY sebesar 1,14.
- Rata-rata LENS_DIVERSITY sebesar 1,07.

Hasil tersebut menunjukkan bahwa sebagian besar pelanggan memiliki frekuensi pembelian dan keragaman produk yang relatif terbatas.

### 7.3 Analisis Korelasi

Beberapa hubungan kuat antarvariabel numerik ditemukan berdasarkan analisis korelasi Pearson dan Spearman:

- FREQUENCY dan PRODUCT_DIVERSITY: Pearson 0,952 dan Spearman 0,959.
- RECENCY dan TENURE: Pearson 0,927 dan Spearman 0,922.
- MONETARY dan AVG_PURCHASE: Pearson 0,810 dan Spearman 0,885.

Hasil tersebut menunjukkan adanya keterkaitan informasi antarfitur yang perlu diperhatikan dalam proses pemilihan fitur dan pengembangan model prediksi churn.

### 7.4 Penanganan Pencilan

Deteksi pencilan dilakukan menggunakan metode Interquartile Range (IQR). Dari 6.808 transaksi valid yang diperiksa, ditemukan 446 pencilan atau sekitar 6,55%. Seluruh pencilan yang terdeteksi berada di atas batas atas IQR.

Sebagian besar pencilan dipertahankan karena masih berpotensi merepresentasikan transaksi yang valid. Namun, ditemukan satu transaksi pada Sheet_5 dengan nominal awal Rp18.000.000 yang telah dikonfirmasi sebagai kesalahan pencatatan dan diperbaiki menjadi Rp1.800.000.

## 8. Kesimpulan

Hasil EDA menunjukkan bahwa pelanggan Q Optik didominasi oleh kategori churn berdasarkan definisi operasional periode prediksi yang digunakan. Mayoritas pelanggan memiliki frekuensi pembelian yang relatif rendah, sementara distribusi nominal pembelian cenderung menceng ke kanan.

Analisis korelasi juga menunjukkan adanya hubungan kuat pada beberapa fitur numerik. Temuan tersebut menjadi dasar untuk mempertimbangkan proses pemilihan fitur, penanganan ketidakseimbangan kelas, serta pengembangan model prediksi churn berbasis Ensemble Learning.

## 9. Tools dan Library

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## 10. Struktur Repository

- `README.md` – Dokumentasi dan ringkasan proyek.
- `datascienceJanet.ipynb` – Notebook pengolahan data dan analisis EDA.
- `Laporan EDA JanetRosellaReinnamah_2MA41D020.pdf` – Laporan lengkap hasil analisis.

## 11. Dokumentasi Proyek

### 11.1 Distribusi Customer Churn

![Distribusi Customer Churn](images/churn_distribution.png)

### 11.2 Korelasi Antarvariabel

![Correlation Heatmap](images/correlation_heatmap_spearman.png)
![Correlation Heatmap](images/correlation_heatmap_pearson.png)

### 11.3 Identifikasi Outlier

![Outlier Boxplot](images/outlier_boxplot.png)

### 11.4 Distribusi Nilai Pembelian

![Purchase Distribution](images/purchase_distribution.png)

### 11.5 Analisis Karakteristik Churn

![Churn Analysis](images/churn_analysis.png)

## 12. Penulis

Janet Rosella Reinnamah

Program Studi Magister Ilmu Komputer  
Universitas AMIKOM Purwokerto  
2026
