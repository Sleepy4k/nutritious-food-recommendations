# Sistem Rekomendasi Berbasis Pengetahuan untuk Perencanaan Makanan Bergizi Gratis

Proyek ini adalah sebuah sistem rekomendasi berbasis pengetahuan (*knowledge-based recommendation system*) yang dirancang untuk merencanakan makanan bergizi secara gratis guna mengurangi potensi limbah pangan, dengan penyesuaian khusus pada pemenuhan kebutuhan protein harian.

## Deskripsi

Proyek ini bertujuan untuk mencari kombinasi resep makanan yang dapat memenuhi target nutrisi (khususnya protein) dengan meminimalkan penggunaan jumlah bahan makanan agar efisien dan mengurangi risiko limbah pangan (*food waste*). 

Proses yang dilakukan meliputi analisis data, *Exploratory Data Analysis* (EDA), pra-pemrosesan data nutrisi, serta membandingkan beberapa pendekatan pemodelan sistem rekomendasi untuk menemukan solusi yang paling optimal.

## Struktur Proyek

- `dataset/`: Folder yang berisi dataset (`recipes.csv`, `interactions.csv`).
- `notebook/`: Berisi file Jupyter Notebook (`main.ipynb`) yang merupakan kode utama untuk analisis, pemrosesan data, pelatihan model, dan evaluasi.
- `pyproject.toml` & `uv.lock`: File konfigurasi manajemen dependensi menggunakan `uv`.

## Dataset

Dataset yang digunakan berisikan informasi resep masakan, termasuk:
- Nama resep, waktu memasak, serta langkah-langkah pembuatannya.
- Data nutrisi makanan (Kalori, Protein, Lemak, Karbohidrat, dll).
- Jumlah bahan yang diperlukan.

## Model yang Digunakan

Proyek ini membandingkan 4 model pendekatan:

1. **Rule-Based Sederhana (Baseline):** Menyaring resep berdasarkan kandungan protein tertinggi dengan kalori yang wajar.
2. **Greedy Heuristic (Knapsack Variant):** Mementingkan rasio penghematan bahan, memprioritaskan makanan dengan protein tinggi namun jumlah bahan yang sedikit.
3. **Linear Programming (Constraint Optimization):** Menggunakan optimasi matematis untuk meminimalkan kalori dan jumlah bahan, sekaligus memastikan target protein terpenuhi secara presisi.
4. **K-Nearest Neighbors (KNN Target Profiling):** Menggunakan perhitungan *euclidean distance* untuk mencari resep yang paling mendekati "Profil Ideal" nutrisi yang ditentukan.

Berdasarkan evaluasi, **Linear Programming** memberikan hasil kalkulasi mutlak terbaik, dengan akurasi presisi dalam memenuhi target tanpa penumpukan kalori serta menjaga penggunaan jumlah bahan serendah mungkin.

## Prasyarat dan Instalasi

Proyek ini menggunakan `uv` sebagai package manager. Pastikan Anda telah menginstal Python 3.12+ dan `uv`.

1. **Clone repositori:**
   ```bash
   git clone <repo-url>
   cd nutritious-food-recommendations
   ```

2. **Instalasi Dependensi:**
   ```bash
   uv sync
   ```

## Cara Menjalankan

1. Aktifkan *virtual environment* yang telah dibuat oleh `uv` (`.venv`).
2. Jalankan Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
3. Buka file `notebook/main.ipynb` dan jalankan seluruh *cell* (Run All) untuk memproses data, melihat komparasi model, dan menampilkan hasil rekomendasi akhir.
