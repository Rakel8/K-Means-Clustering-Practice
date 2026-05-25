
# Implementasi K-Means — Ringkasan Proyek

Repositori ini berisi contoh penerapan algoritma K-Means menggunakan Python dan Jupyter Notebook. Fokus utamanya adalah alur kerja praktis: membaca data, memahami karakteristik dataset, melakukan pra-pemrosesan, membangun model K-Means, mengevaluasi hasil, lalu memvisualisasikan cluster agar mudah diinterpretasikan.

## Gambaran Dataset

Saat ini repositori memuat dua dataset utama di folder `datasets/`.

| File dataset | Jumlah data | Deskripsi |
|---|---:|---|
| [datasets/go_track_tracks.csv](datasets/go_track_tracks.csv) | 162 baris data | Data perjalanan GPS / trip tracking dengan atribut seperti `id_android`, `speed`, `time`, `distance`, rating, dan jenis kendaraan. Dataset ini cocok untuk melihat pola perjalanan berdasarkan kecepatan dan jarak. |
| [datasets/Mall_Customers.csv](datasets/Mall_Customers.csv) | 200 baris data | Data pelanggan mall untuk segmentasi, berisi `CustomerID`, `Gender`, `Age`, `Annual Income (k$)`, dan `Spending Score (1-100)`. Dataset ini umum dipakai untuk customer segmentation. |

Catatan: jumlah data di atas dihitung sebagai jumlah baris isi dataset, tidak termasuk baris header.

## Penjelasan Tiap Dataset

### 1. Go Track

Dataset ini memuat catatan perjalanan dengan beberapa atribut numerik yang menggambarkan perilaku trip, misalnya kecepatan, durasi, jarak, rating, dan sinyal kendaraan. Secara analitis, data seperti ini berguna untuk mengelompokkan perjalanan singkat, perjalanan cepat, atau perjalanan yang menempuh jarak lebih jauh. Notebook [notebooks/K_Means_go_tracks.ipynb](notebooks/K_Means_go_tracks.ipynb) menyiapkan proses eksplorasi, normalisasi, dan clustering untuk tujuan tersebut.

### 2. Mall Customers

Dataset ini berfokus pada profil pelanggan mall. Dua fitur utama yang dipakai untuk clustering adalah pendapatan tahunan dan skor belanja, sedangkan usia dipakai untuk membantu interpretasi hasil cluster. Notebook [notebooks/kmeans_mall_customers.ipynb](notebooks/kmeans_mall_customers.ipynb) menjalankan proses lengkap dari visualisasi awal, scaling, pemilihan jumlah cluster, pelatihan model, sampai evaluasi silhouette score.

## Hasil Analisis per Dataset

### Go Track

Analisis pada notebook ini berorientasi pada pola mobilitas perjalanan. Dari struktur datanya, terlihat ada variasi kecepatan dan jarak yang cukup besar, sehingga K-Means relevan untuk memisahkan trip menjadi beberapa kelompok dengan karakteristik berbeda. Secara interpretatif, hasil yang dicari adalah segmentasi perjalanan seperti:

- trip lambat dan pendek,
- trip menengah dengan jarak sedang,
- trip cepat atau perjalanan dengan jarak lebih jauh.

Notebook ini juga menyiapkan normalisasi Min-Max agar fitur berada pada skala yang sebanding sebelum clustering.

### Mall Customers

Notebook Mall Customers sudah menuliskan ringkasan cluster akhir dengan `K = 4`. Interpretasi cluster pada hasil saat ini adalah:

| Cluster | Karakteristik |
|---|---|
| Cluster 0 | Pendapatan menengah, spending menengah cenderung tinggi, sehingga bisa dibaca sebagai pelanggan aktif. |
| Cluster 1 | Pendapatan rendah, spending rendah, cenderung pelanggan hemat. |
| Cluster 2 | Pendapatan tinggi, spending tinggi, cenderung pelanggan premium atau sangat aktif berbelanja. |
| Cluster 3 | Pendapatan tinggi, spending rendah, cenderung pelanggan potensial. |

Notebook juga mengevaluasi model dengan silhouette score untuk melihat kualitas pemisahan cluster, lalu menampilkan visualisasi scatter dan heatmap agar perbedaan antar cluster lebih mudah dibaca.

## Struktur Repo

Struktur proyek saat ini adalah sebagai berikut:

```text
.
├── README.md
├── datasets/
│   ├── go_track_tracks.csv
│   └── Mall_Customers.csv
└── notebooks/
	├── K_Means_go_tracks.ipynb
	└── kmeans_mall_customers.ipynb
```

Penjelasan isi folder:

- `README.md` berisi ringkasan proyek, dataset, hasil analisis, dan panduan menjalankan proyek.
- `datasets/` menyimpan data mentah yang dipakai notebook.
- `notebooks/` menyimpan notebook analisis K-Means untuk masing-masing dataset.

## Persyaratan

- Python 3.8+
- Virtual environment disarankan
- Paket yang umum dipakai: `pandas`, `numpy`, `scikit-learn`, `matplotlib`, `seaborn`, `jupyter`

Instalasi singkat:

```bash
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

## Cara Menjalankan Proyek

1. Buat dan aktifkan virtual environment.
2. Install dependensi yang diperlukan.
3. Jalankan `jupyter notebook` dari root proyek.
4. Buka notebook di folder `notebooks/`.
5. Jalankan sel dari atas ke bawah agar proses load data, preprocessing, clustering, dan visualisasi berjalan berurutan.

Jika memakai VS Code, pastikan interpreter Python mengarah ke environment proyek agar package yang dipakai notebook sesuai.

## Praktik yang Disarankan

- Lakukan eksplorasi awal untuk memeriksa missing value, distribusi, dan outlier.
- Gunakan scaling saat fitur memiliki rentang nilai yang berbeda.
- Coba beberapa nilai `n_clusters` dan bandingkan inertia atau silhouette score.
- Gunakan visualisasi scatter plot dan centroid untuk memeriksa pemisahan cluster.


