# Analisis Kinerja Arsitektur ResNet50 untuk Klasifikasi Varietas Mangga Berbasis Citra Digital

Repositori ini berisi kode eksperimen pelatihan dan evaluasi model *Deep Learning* menggunakan arsitektur **ResNet50 (Transfer Learning)** untuk mengklasifikasikan tiga varietas mangga lokal Indonesia (**Gadung**, **Manalagi**, dan **Podang**) yang memiliki tingkat kemiripan visual tinggi.

## Publikasi Ilmiah
- **Judul Paper:** Analisis Kinerja Arsitektur ResNet50 untuk Klasifikasi Varietas Mangga Berbasis Citra Digital
- **Penulis:** Mohamad Fajar A'la Udin, Daniel Swanjaya, Resty Wulanningrum (Teknik Informatika, Universitas Nusantara PGRI Kediri)
- **Prosiding:** Seminar Nasional Inovasi Teknologi (SEMNAS INOTEK) ke-X Tahun 2026, Vol. 10 (Paper #76)
- **ISSN:** 2580-3336 (Print) / 2549-7952 (Online)
- **Tautan Prosiding:** [proceeding.unpkediri.ac.id/index.php/inotek](https://proceeding.unpkediri.ac.id/index.php/inotek/)

---

## Ringkasan Dataset
Penelitian menggunakan total **2.220 citra digital** yang terbagi secara seimbang ke dalam 3 kelas varietas (masing-masing 740 citra):

| Varietas Mangga | Data Training | Data Validation | Data Testing | Total Citra |
| :--- | :---: | :---: | :---: | :---: |
| **GADUNG** | 520 | 110 | 110 | 740 |
| **MANALAGI** | 520 | 110 | 110 | 740 |
| **PODANG** | 520 | 110 | 110 | 740 |
| **Total** | **1.560** | **330** | **330** | **2.220** |

---

## Metodologi & Konfigurasi Model
- **Preprocessing & Augmentasi:** Seluruh citra diubah ukurannya menjadi `224 × 224` piksel dan dinormalisasi menggunakan `preprocess_input` standar ResNet50. Augmentasi (*horizontal flip, random rotation, random zoom, random contrast, Gaussian noise*) diterapkan khusus pada data *training*.
- **Arsitektur & Regularisasi:** Base model **ResNet50** berbobot awal *ImageNet* (`trainable=False`) yang dipadukan dengan *classifier head* kustom menggunakan **BatchNormalization**, **Dropout (0,5)**, dan **Regularisasi L2 (0,001)**.
- **Parameter Pelatihan:** Optimizer **Adam** (`learning_rate = 5e-5`), *Batch Size* **32**, *Epoch Maksimum* **15**, serta fungsi *loss* `Sparse Categorical Crossentropy`.
- **Callbacks:** `EarlyStopping` (*patience* = 4), `ReduceLROnPlateau` (*factor* = 0,2), dan `ModelCheckpoint` (*save best model*).

---

## Hasil Evaluasi (Data Testing)
Pengujian pada **330 citra baru** menghasilkan **Test Accuracy sebesar 93,64%** dan **Test Loss sebesar 0,4108**:

| Kelas Varietas | Precision | Recall | F1-Score | Keterangan Evaluasi |
| :--- | :---: | :---: | :---: | :--- |
| **GADUNG** | 0,94 | 0,86 | 0,90 | 95/110 citra tepat (15 citra tertukar ke Manalagi karena kemiripan warna & tekstur) |
| **MANALAGI** | 0,87 | 0,95 | 0,91 | 104/110 citra tepat (6 citra tertukar ke Gadung) |
| **PODANG** | 1,00 | 1,00 | 1,00 | 110/110 citra terklasifikasi sempurna |

---

## Teknologi yang Digunakan
- **Bahasa Pemrograman:** Python (VS Code)
- **Framework & Library:** TensorFlow / Keras, NumPy, OpenCV, Matplotlib, Scikit-Learn
