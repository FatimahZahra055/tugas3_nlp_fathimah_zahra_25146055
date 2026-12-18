# Tugas 3 - Klasifikasi Sentimen Ulasan E-Commerce Berbahasa Indonesia

## Identitas Mahasiswa
- **Nama:** Fathimah Zahra
- **NIM:** 25146055
- **Program Studi:** Sistem Informasi
- **Fakultas:** Teknik
- **Universitas:** Universitas Abulyatama Aceh

## Dataset
Dataset yang digunakan berasal dari Hugging Face (sama dengan Tugas 2):
- [dipawidia/ecommerce-product-reviews-sentiment](https://huggingface.co/datasets/dipawidia/ecommerce-product-reviews-sentiment)

## Ringkasan Pengerjaan
1. Memuat dataset ulasan e-commerce berbahasa Indonesia dan menggunakan tahapan *preprocessing* yang sama dengan Tugas 2.
2. Membagi dataset menjadi data *training* (80%) dan data *testing* (20%).
3. Melakukan ekstraksi fitur teks menggunakan **TF-IDF**.
4. Membangun tiga model klasifikasi sentimen:
   - Naive Bayes (`MultinomialNB`)
   - Logistic Regression (`LogisticRegression`)
   - Support Vector Machine (`LinearSVC`)
5. Mengevaluasi setiap model menggunakan **Accuracy**, **Precision**, **Recall**, dan **F1-Score**.
6. Menampilkan **Confusion Matrix** untuk masing-masing model.
7. Membandingkan performa ketiga model dan menentukan model terbaik.

## Daftar File
- `Tugas_3_Klasifikasi_Sentimen_Fathimah_Zahra.ipynb` — File Jupyter Notebook implementasi Tugas 3.
- `README.md` — Informasi repositori dan identitas mahasiswa.