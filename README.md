# Robotika-Jaringan-Cerdas-Otomasi
PROJEK MACHINE LEARNING
# Klasifikasi Tingkat Popularitas Video YouTube (Tinggi/Rendah)

Praktikum machine learning: mengklasifikasikan video YouTube ke dalam popularitas **Tinggi** atau **Rendah** menggunakan algoritma **Decision Tree** dan **Gaussian Naive Bayes**.

- **Nama:** Zahrawani
- **NIM:** 2023903430047
- **Kelas:** TRKJ 4A
- **Program Studi:** Teknologi Rekayasa Komputer Jaringan
- **Institusi:** Politeknik Negeri Lhokseumawe
- **Dosen Pengampu:** Musta'inul Abdi, S.S.T., M.Kom.

## Dataset

**Trending YouTube Video Statistics** oleh Mitchell J (Kaggle, lisensi CC0), file `USvideos.csv` (video trending Amerika Serikat).

Tautan: https://www.kaggle.com/datasets/datasnaek/youtube-new

> File dataset **tidak disertakan** di repositori ini karena berukuran besar. Unduh sendiri dari Kaggle, ekstrak, lalu letakkan `USvideos.csv` di folder yang sama dengan notebook.

## Alur Praktikum

1. Memuat dataset (40.949 baris, 16 kolom).
2. Eksplorasi data (EDA).
3. Preprocessing: hapus duplikat berdasarkan `video_id` (menjadi 6.351 video unik), buat fitur turunan (`jam_unggah`, `panjang_judul`, `jumlah_tag`), transformasi `log1p` pada `likes` dan `comment_count`.
4. Pelabelan: kelas **Tinggi** jika `views` >= median (518.107), selain itu **Rendah**.
5. Pembagian data 80:20 (stratified).
6. Pelatihan Decision Tree (`max_depth=5`) dan Gaussian Naive Bayes.
7. Evaluasi: akurasi, precision, recall, F1-score, confusion matrix, validasi silang 5-fold.
8. Analisis feature importance dan skenario tanpa fitur `likes` dan `comment_count`.

## Hasil Ringkas

| Model | Akurasi | Precision | Recall | F1-score |
|---|---|---|---|---|
| Decision Tree | 0,8505 | 0,8704 | 0,8239 | 0,8465 |
| Naive Bayes | 0,8206 | 0,7713 | 0,9119 | 0,8357 |

Tanpa fitur `likes` dan `comment_count`, akurasi turun menjadi 0,5799 (Decision Tree) dan 0,5578 (Naive Bayes), mendekati tebakan acak.

## Struktur Repositori

```
.
├── klasifikasi_popularitas_youtube.ipynb   # notebook utama
├── requirements.txt                        # daftar library
└── README.md
```

## Cara Menjalankan

1. Pastikan Python 3.9 atau lebih baru sudah terpasang.
2. Pasang library:

   ```
   pip install -r requirements.txt
   ```

3. Unduh `USvideos.csv` dari Kaggle dan letakkan di folder yang sama dengan notebook.
4. Jalankan Jupyter Notebook:

   ```
   jupyter notebook
   ```

5. Buka `klasifikasi_popularitas_youtube.ipynb`, lalu pilih **Kernel > Restart & Run All**.

## Keterbatasan

- Data hanya video trending Amerika Serikat periode 2017-2018.
- Label bergantung pada nilai median `views`.
- Parameter model tidak dituning.
- `likes` dan `comment_count` baru diketahui setelah video tayang, sehingga model ini lebih tepat disebut klasifikasi popularitas berdasarkan interaksi penonton, bukan prediksi sebelum video diunggah.

## Referensi

- Mitchell J. (2018). *Trending YouTube Video Statistics* [Dataset]. Kaggle.
- Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python. *Journal of Machine Learning Research, 12*, 2825-2830.
