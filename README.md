# Customer Segmentation for Personalized Retail Marketing
Capstone Project Program Asah led by Dicoding in association with Accenture

- ID Tim Capstone Project : A25-CS287
- ID Use Case : AC-06
- List Anggota : 
  1. M891D5Y1676 - Reinoufal Ramadhan - Machine Learning
  2. M891D5Y0551 - Fachri Rachmansyah Putra - Machine Learning
  3. M891D5Y0336 - Azsa Nurwahyudi - Machine Learning - Aktif

**Sumber Dataset:**\
https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci

## Deskripsi Singkat Proyek
Proyek ini bertujuan untuk meningkatkan efektivitas strategi pemasaran pada perusahaan ritel daring melalui pendekatan segmentasi pelanggan berbasis data transaksi. Dengan memanfaatkan analisis RFM (Recency, Frequency, Monetary) dan algoritma K-Means Clustering, pelanggan dievaluasi dan dikelompokkan berdasarkan perilaku belanja mereka, sehingga perusahaan dapat memahami perbedaan karakteristik pelanggan secara lebih mendalam. Hasil segmentasi ini digunakan untuk mendukung strategi pemasaran yang lebih personal, efisien, dan berbasis data, dengan tujuan meningkatkan engagement, retensi pelanggan, serta optimalisasi anggaran promosi.

## Petunjuk Setup Environment
Pastikan Python telah terpasang pada sistem.\
Instal seluruh dependensi yang dibutuhkan menggunakan perintah berikut:
```python
pip install -r requirements.txt
```

## Cara Menjalankan Proyek
### 1. Menjalankan di Local Environment
Unduh dataset dari Kaggle melalui tautan yang telah disediakan.\
Letakkan file online_retail_II.csv pada folder yang sama dengan file notebook (.ipynb).
\
Pada notebook, ubah bagian pembacaan dataset menjadi relative path:
```python
file_path = "online_retail_II.csv"
df = pd.read_csv(file_path)
```
Kemudian instal dependensi dan jalankan notebook:
```python
pip install -r requirements.txt
jupyter notebook
```
Buka file ipynb dan jalankan seluruh sel secara berurutan.

### 2. Menjalankan di Google Colab
Upload file notebook dan dataset `online_retail_II.csv` ke Google Colab, lalu gunakan path Colab berikut:
```python
file_path = "/content/online_retail_II.csv"
df = pd.read_csv(file_path)
```
Jalankan notebook secara berurutan hingga selesai.