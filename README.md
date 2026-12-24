# Prediksi Sisa Umur Baterai Kendaraan Listrik Menggunakan Rantai Markov Diskrit dan Simulasi Monte Carlo

## Deskripsi Proyek

Proyek ini merupakan tugas Ujian Akhir Semester (UAS) mata kuliah **Pemodelan Stokastik** Program Studi S1 Sains Data, Universitas Negeri Surabaya.

Proyek bertujuan untuk memprediksi sisa umur baterai kendaraan listrik (*Remaining Useful Life* / RUL) berdasarkan penurunan kapasitas baterai menggunakan Rantai Markov Diskrit dan simulasi Monte Carlo. Analisis dilakukan untuk mengamati pola perpindahan kondisi baterai, memperkirakan jumlah siklus hingga mencapai kondisi *End-of-Life* (EoL), serta mengevaluasi dampak gangguan sensor terhadap hasil prediksi.

Penelitian dilakukan menggunakan data kapasitas baterai asli dan data yang telah diberikan gangguan Gaussian Noise. Hasil dari kedua skenario kemudian dibandingkan untuk mengetahui perubahan estimasi RUL dan tingkat ketidakpastian prediksi.

## Anggota Kelompok

1. **Yanaka Sofia Pardede** — Simulasi Monte Carlo, analisis distribusi RUL, visualisasi histogram, dan penyusunan kesimpulan.
2. **Desnanty Ratna Aulia** — Pengolahan data, transformasi kapasitas, diskritisasi state, dan visualisasi penurunan kapasitas.
3. **Shakyla Andhara Chandraningtyas** — Perhitungan matriks peluang transisi Rantai Markov dan analisis perubahan probabilitas transisi.
4. **Annisa Ramadhani** — Perhitungan RUL analitik, matriks fundamental, dan perbandingan hasil RUL analitik dengan Monte Carlo.

## Latar Belakang

Kapasitas baterai kendaraan listrik mengalami penurunan seiring bertambahnya siklus pengisian dan pemakaian. Penurunan tersebut menyebabkan kondisi kesehatan baterai (*State-of-Health* / SoH) berubah secara bertahap hingga mencapai batas akhir masa pakainya.

Dalam studi kasus ini, baterai dinyatakan mencapai *End-of-Life* apabila kapasitasnya berada di bawah 70%. Prediksi sisa umur baterai diperlukan untuk memperkirakan jumlah siklus yang masih dapat dilalui sebelum mencapai kondisi tersebut.

Rantai Markov Diskrit digunakan untuk memodelkan peluang perpindahan antarstate kondisi baterai, sedangkan simulasi Monte Carlo digunakan untuk menghasilkan distribusi estimasi sisa umur baterai berdasarkan peluang transisi tersebut.

Selain menggunakan data asli, penelitian ini juga menerapkan gangguan Gaussian Noise untuk mengevaluasi bagaimana gangguan sensor dapat memengaruhi pola transisi state, estimasi RUL, dan ketidakpastian hasil prediksi.

## Dataset

Dataset yang digunakan adalah **Data 3 (sheet Data_3)** dari dataset utama yang diberikan dalam tugas UAS.

Karakteristik dataset:

- Jumlah data: 180 siklus.
- Kapasitas awal: 100,00%.
- Kapasitas akhir data asli: 64,39%.
- Tidak terdapat nilai kosong maupun duplikasi berdasarkan pemeriksaan awal.
- Data digunakan untuk membentuk state dan matriks peluang transisi Rantai Markov.

Dataset dibagi menjadi dua skenario analisis:

- **Bagian A – Data Asli:** Menggunakan nilai kapasitas baterai tanpa modifikasi.
- **Bagian B – Gaussian Noise:** Menggunakan data kapasitas yang telah ditambahkan gangguan acak berdistribusi normal.

Pada Bagian B, gangguan dibangkitkan menggunakan distribusi normal dengan rata-rata 0 dan standar deviasi 2, sesuai ketentuan tugas. Nilai kapasitas yang melebihi 100% tetap dipertahankan.

## Metode yang Digunakan

### 1. Diskritisasi State

Nilai kapasitas baterai dikonversi menjadi empat state berdasarkan tingkat kesehatannya.

| State | Kondisi | Rentang Kapasitas |
|---|---|---|
| State 1 | Sehat / Prima | Kapasitas ≥ 90% |
| State 2 | Degradasi Ringan | 80% ≤ Kapasitas < 90% |
| State 3 | Degradasi Berat | 70% ≤ Kapasitas < 80% |
| State 4 | Rusak / End-of-Life | Kapasitas < 70% |

State 4 merupakan *absorbing state*, yaitu kondisi ketika baterai telah mencapai akhir masa pakainya dan tidak dapat kembali ke state sebelumnya dalam model.

### 2. Rantai Markov Diskrit

Rantai Markov digunakan untuk menghitung peluang perpindahan dari satu state ke state lainnya berdasarkan pasangan state berurutan pada data.

Matriks peluang transisi dibentuk untuk Bagian A dan Bagian B dengan ukuran 4 × 4. Matriks tersebut digunakan sebagai dasar dalam perhitungan RUL analitik dan simulasi Monte Carlo.

### 3. Perhitungan RUL Analitik

RUL analitik dihitung menggunakan submatriks transien Q yang diperoleh dari matriks peluang transisi dengan mengambil State 1 hingga State 3.

Selanjutnya, matriks fundamental dihitung menggunakan:

N = (I - Q)⁻¹

Vektor ekspektasi jumlah siklus hingga mencapai State 4 diperoleh melalui perkalian matriks fundamental dengan vektor satuan.

### 4. Simulasi Monte Carlo

Simulasi Monte Carlo dilakukan sebanyak 1.000 iterasi untuk memperkirakan distribusi RUL berdasarkan peluang transisi Rantai Markov.

Pada setiap iterasi:

1. Simulasi dimulai dari State 1.
2. State berikutnya ditentukan berdasarkan peluang transisi pada matriks Markov.
3. Jumlah siklus bertambah setiap kali terjadi perpindahan state.
4. Simulasi berhenti ketika baterai mencapai State 4.
5. Jumlah siklus hingga mencapai State 4 dicatat sebagai hasil simulasi.

Simulasi dilakukan pada Bagian A dan Bagian B dengan menggunakan `np.random.seed(42)` untuk menjaga konsistensi hasil pembangkitan bilangan acak.

## Teknologi dan Pustaka

Proyek ini menggunakan beberapa pustaka Python untuk pengolahan data, perhitungan numerik, simulasi, dan visualisasi.

- **Python** — Bahasa pemrograman utama.
- **NumPy** — Perhitungan numerik, matriks, dan pembangkitan bilangan acak.
- **Pandas** — Pengolahan dan transformasi dataset.
- **Matplotlib** — Visualisasi grafik penurunan kapasitas dan histogram distribusi RUL.
- **Google Colab / Jupyter Notebook** — Lingkungan pengembangan dan eksekusi program.

## Hasil Analisis

Hasil prediksi RUL dari kedua skenario dirangkum sebagai berikut.

| Statistik | Bagian A (Data Asli) | Bagian B (Gaussian Noise) |
|---|---:|---:|
| RUL Analitik State 1 | 157 siklus | 147 siklus |
| Mean Monte Carlo | 157,325 siklus | 149,802 siklus |
| Standar Deviasi | 94,3029 | 145,1984 |
| Persentil ke-5 | 43,95 | 14 |
| Persentil ke-95 | 328,05 | 454 |

Hasil menunjukkan bahwa rata-rata simulasi Monte Carlo relatif dekat dengan hasil perhitungan RUL analitik pada kedua skenario.

Penambahan Gaussian Noise menyebabkan penurunan estimasi RUL dan meningkatkan variasi hasil simulasi. Hal tersebut ditunjukkan oleh peningkatan standar deviasi dan rentang persentil yang lebih luas pada Bagian B.

Dengan demikian, gangguan sensor dapat memengaruhi estimasi sisa umur baterai serta meningkatkan ketidakpastian hasil prediksi.

## Visualisasi

Analisis dilengkapi dengan beberapa visualisasi untuk membantu memahami hasil pemodelan dan simulasi.

- Grafik penurunan kapasitas baterai terhadap siklus.
- Grafik perbandingan kapasitas data asli dan data dengan Gaussian Noise.
- Histogram distribusi RUL Monte Carlo Bagian A.
- Histogram distribusi RUL Monte Carlo Bagian B.
- Histogram perbandingan distribusi RUL Monte Carlo Bagian A dan Bagian B.

## Cara Menjalankan Program

Program dapat dijalankan melalui Google Colab atau Jupyter Notebook.

### Google Colab

1. Unduh file notebook `.ipynb` dari repository.
2. Buka [Google Colab](https://colab.research.google.com/).
3. Unggah notebook melalui menu File > Upload Notebook.
4. Siapkan dataset yang digunakan pada notebook.
5. Sesuaikan lokasi dataset apabila diperlukan.
6. Jalankan seluruh cell notebook secara berurutan menggunakan menu **Runtime > Run all**.
7. Periksa hasil pengolahan data, matriks transisi, perhitungan RUL, simulasi Monte Carlo, dan visualisasi.

### Persyaratan

Pastikan pustaka berikut tersedia pada lingkungan Python:

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

## Tujuan Pembelajaran

Melalui proyek ini, mahasiswa diharapkan dapat:

- Memahami penerapan Rantai Markov Diskrit dalam pemodelan kondisi baterai.
- Menghitung estimasi RUL secara analitik menggunakan matriks fundamental.
- Mengimplementasikan simulasi Monte Carlo untuk memperkirakan distribusi RUL.
- Menganalisis perbedaan hasil prediksi pada data asli dan data dengan gangguan sensor.
- Memahami pengaruh kualitas data dan gangguan pengukuran terhadap ketidakpastian hasil pemodelan.

## Penutup

Proyek ini menunjukkan penerapan metode stokastik dalam memperkirakan sisa umur baterai kendaraan listrik melalui pemodelan state dan simulasi probabilistik. Perbandingan data asli dengan data yang diberikan Gaussian Noise memberikan gambaran mengenai pengaruh gangguan sensor terhadap estimasi RUL dan variasi hasil prediksi.
