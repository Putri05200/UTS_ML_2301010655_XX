**# UTS Machine Learning**



**## Identitas**

\- Nama: Enjela Susana Putri

\- NIM: 2301010655

\- Kelas: XX

\- Program Studi: Informatika



**## Judul Proyek**

Klasifikasi Jumlah Penghuni Ruangan Berdasarkan Data Sensor Lingkungan Menggunakan Algoritma Support Vector Machine (SVM).



**## Deskripsi Proyek**

Proyek ini bertujuan untuk mengklasifikasikan jumlah penghuni ruangan berdasarkan data sensor lingkungan menggunakan algoritma Support Vector Machine (SVM). Hasil klasifikasi digunakan untuk memperkirakan jumlah penghuni ruangan berdasarkan pembacaan sensor.



**## Dataset**

\- Nama: Room Occupancy Estimation

\- Sumber: UCI Machine Learning Repository

\- Link: https://archive.ics.uci.edu/dataset/864/room+occupancy+estimation

\- DOI: https://doi.org/10.24432/C5P605

\- Jumlah data: 10.129 baris

\- Jumlah kolom CSV: 19

\- Target: Room\_Occupancy\_Count

\- Lisensi: CC BY 4.0



**## Metode**

\- Jalur: A - Klasifikasi

\- Algoritma utama: Support Vector Machine (SVM)

\- Baseline: DummyClassifier

\- Cross-validation: Stratified 5-Fold

\- Hyperparameter tuning: GridSearchCV

\- Evaluasi: Accuracy, Precision, Recall, F1-score, dan Confusion Matrix.



**## Tahapan Pengerjaan**

1\. Pemahaman masalah dan data.

2\. Eksplorasi dan visualisasi data.

3\. Pra-pemrosesan data.

4\. Pemodelan SVM dan DummyClassifier.

5\. Hyperparameter tuning menggunakan GridSearchCV.

6\. Evaluasi dan interpretasi hasil.

7\. Kesimpulan.



**## Hasil Pengujian**



Berdasarkan hasil pengujian di Google Colab, diperoleh hasil sebagai berikut:



\- Kernel SVM terbaik: Linear

\- Nilai C terbaik: 10

\- Skor Cross Validation: 0.9946928812423362

\- Akurasi Training SVM: 0.9953103788720227

\- Akurasi Testing SVM: 0.993583415597236



**### Perbandingan Model**



| Model | Accuracy | Precision | Recall | F1-Score |

|---|---:|---:|---:|---:|

| SVM | 0.993583 | 0.993577 | 0.993583 | 0.993578 |

| DummyClassifier | 0.812438 | 0.660056 | 0.812438 | 0.728362 |



Berdasarkan hasil tersebut, SVM memperoleh accuracy lebih tinggi dibandingkan DummyClassifier. Oleh karena itu, SVM dipilih sebagai model utama dalam proyek klasifikasi ini.



**## Keterbatasan**

Dataset berasal dari pengamatan satu ruangan dalam periode pengumpulan data yang terbatas. Hasil model belum tentu langsung berlaku untuk ruangan lain dengan kondisi dan karakteristik sensor yang berbeda.



**## Saran**

Penelitian selanjutnya dapat menggunakan data dari lebih banyak ruangan dan periode waktu yang lebih panjang. Pengujian juga dapat dilakukan menggunakan pembagian data berdasarkan urutan waktu.



**## Pernyataan Penggunaan AI**

ChatGPT digunakan sebagai alat bantu untuk:

\- Memahami instruksi tugas dan konsep Machine Learning.

\- Memperoleh arahan penyusunan dan pemeriksaan kode Python.

\- Memahami proses preprocessing, pemodelan SVM, GridSearchCV, dan evaluasi.

\- Membantu menyusun  penjelasan hasil proyek.



Hasil bantuan AI diperiksa kembali dengan membandingkannya terhadap instruksi UTS, sumber dataset, kode Python, serta output aktual Google Colab. Kode dan hasil praktik dipelajari kembali agar dapat dijelaskan dan dipertanggungjawabkan saat presentasi.



**## Referensi**

Singh, A., \& Chaudhari, S. (2018). Room Occupancy Estimation \[Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5P605

