#  Heart Priority Triage System

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine_Learning-yellow.svg)](https://scikit-learn.org/)
[![SHAP](https://img.shields.io/badge/SHAP-Explainable_AI-green.svg)](https://shap.readthedocs.io/)

**Heart Priority Triage System** adalah sebuah simulasi sistem pendukung keputusan tingkat lanjut (Advanced Clinical DSS) yang mengintegrasikan teknik **Machine Learning** dan **Multi-Criteria Decision Making (MCDM)**. Sistem ini dirancang untuk melakukan proses triase otomatis pada pasien guna mengidentifikasi probabilitas risiko penyakit serangan jantung, dan secara dinamis memberikan urutan prioritas penanganan (ranking) berdasarkan tingkat kegawatan klinis yang diamati.

##  Tujuan Proyek
- Memprediksi **risiko terjadinya masalah kardiovaskular kritis** pada pasien secara seketika berdasarkan data biometrik medis (seperti detak jantung, usia, tekanan darah, dan tipe diskomfort).
- Mengintegrasikan hasil probabilitas Machine Learning ke dalam kerangka kerja multi-kriteria menggunakan **Analytical Hierarchy Process (AHP)** dan metode **Simple Additive Weighting (SAW)**.
- Menentukan daftar **Prioritas Penanganan (Ranking)** secara adaptif untuk meminimalisir kesalahan atau keterlambatan diagnostik manusia dalam situasi IGD (Triage).
- Menyediakan **Explainable AI (XAI)** kepada para tenaga medis, meretas keraguan "black-box" untuk menjelaskan akar analisis diagnostik di balik setiap prediksi model.

---

##  Arsitektur & Pipeline Sistem
Proyek ini mengadopsi standar alur *data science* hulu ke hilir dengan penekanan pada faktor keamanan dalam ranah klinis, terbagi dalam tahapan:

1. **Data Ingestion & Preprocessing**:
   - Pembersihan *dataset* bersumber rekam medis (Heart Disease Dataset).
   - Penanganan dan kliping nilai observasi ekstrim (*Outlier*) pada fitur sensitif seperti `trtbps` (Tekanan Darah) menggunakan deteksi sebaran **IQR Clipping/Winsorization**.
2. **Feature Transformation**:
   - Isolasi fitur diagnostik penentu (`age`, `trtbps`, `chol`, `cp`, `thalachh`).
   - Memastikan sentralisasi sebaran variabel via metode `StandardScaler`.
3. **Predictive Analytics (Random Forest)**:
   - Pelatihan algoritma prediktif iteratif **Random Forest Classifier** didukung hiperparameter mitigasi imbalansi rasio (`class_weight='balanced'`) untuk memaksimalkan presisi pendeteksian kelainan patologis.
4. **Clinical Safety Validation & Threshold Tuning**:
   - Penyesuaian/modifikasi nilai *Threshold* standar menjadi probabilitas agresif (Tuned: $\sim$ 0.02) demi mengakomodir **Sensitivity/Recall $\ge$ 85%**. Tujuan medis utamanya adalah menekan rasio kehilangan penanganan mendesak (*False Negatives* $\approx$ 0).
5. **Hybrid MCDM Implementation (AHP - SAW)**:
   - **AHP:** Penegasan justifikasi bobot urgensi medis, mengutamakan gejala klinis `cp` (Nyeri Dada) di atas fitur Prediksi Risiko, divalidasi rasio konsistensi di bawah tingkat batas kelayakan numerik (CR < 0.1).
   - **SAW:** Kalkulator normalisasi pengubahan skoring parameter untuk merangking status perbandingan antar-pasien (Patient Contrast Matrix).
   - **Dynamic Responsiveness (Simulation):** Injeksi skenario aktual ketika pasien yang sebelumnya dalam status 'Moderat' dapat mengalami krisis sekejap, diiringi pembaruan nilai rangking triase sistem secara waktu-nyata (*Real-Time*).
6. **Sensitivity Audit (SHAP)**:
   - Mengaplikasikan teori *game* kooperatif melalui **SHapley Additive exPlanations (SHAP)** untuk menyajikan rasio dampak tiap indikator risiko kepada diagnostician, memastikan fitur seperti `cp` atau `thalachh` tidak dikalkulasi melenceng.

---

##  Visualisasi & Evaluasi Model

Berikut merupakan artefak luaran evaluasi keamanan klinis model Machine Learning dan eksplanasi pengaruh dari seluruh studi observasional:

### 1. Confusion Matrix (Tuned Clinical Threshold)
Dengan menekan parameter prioritas identifikasi kritis (Threshold Tuning), proporsi *false-negatives* sengaja dirancang sedistruktif mungkin agar nyaris tak ada pasien berstatus *High Risk* yang tak mendapatkan jangkauan prioritas.

![Confusion Matrix](Confusion-Matrix.png)

### 2. Area Under ROC Curve
Membuktikan ketangguhan separasi kelas Risiko Tinggi dan Rendah kendati distribusi ter-modifikasi oleh Thresholding sensitif. Posisi optimal penyesuaian ditautkan demi referensi klinis.

![ROC Curve](ROC-Curve.png)

### 3. SHAP Explanation (Global Feature Impact)
Analisis sensitivitas fitur membongkar kontribusi kausalitas masing-masing rekaman pasien: memperjelas fitur dengan variasi probabilitas yang paling memicu pergeseran batas kelas pasien yang diamati (e.g., Nyeri Dada tipe 3 sering menyusup sebagai variabel absolut).

![SHAP Feature Impact](SHAP-Feature-Impact.png)

---

##  Repositori Sistem Berkas

```text
├── Heart Priority Triage System.ipynb  # Notebook Utama (Dari Preprocessing data s/d penerapan SHAP)
├── Confusion-Matrix.png                # Grafis evaluasi Confusion Matrix & Tuned Parameter Rekalibrasi
├── ROC-Curve.png                       # Ploting evaluasi performa ketahanan model ROC
├── SHAP-Feature-Impact.png             # Visualisasi Global audit XAI
├── archive.zip                         # Bundel material mentah data atau sumber cadangan terkait
└── README.md                           # Berkas dokumentasi
```

---

##  Instalasi & Tata Cara Simulasi

Anda dipersilakan untuk menelusuri secara menyeluruh replikasi proyek hibrida triase ini:

1. *Clone*/unduh repositori di *local machine* maupun mesin virtual (VS Code / Jupyter IDE favorit Anda):
   ```bash
   git clone https://github.com/USERNAME/heart-priority-triage-system.git
   ```
2. Persiapkan dependensi analitik wajib di pustaka *Python environment* Anda:
   ```bash
   pip install pandas numpy scikit-learn matplotlib shap
   ```
3. Buka **`Heart Priority Triage System.ipynb`** dan gunakan metode pengeksekusian linear (*Run All*). 
4. Hasil pemodelan prediktif hingga implementasi *Real-Time Dynamic Changing Data Simulation* atas Pasien dapat divalidasi langsung di baris respons sel terakhir.

---

##  Konklusi

Desain **Heart Priority Triage System** terbukti memecahkan kebuntuan "skor klasifikasi statis" tradisional berbasis ML pada dunia perumahsakitan, mentransformasikannya menjadi skema prioritas triase nyata yang dapat diandalkan, dapat diprakirakan secara aman (*safe to overtriage, dangerous to undertriage*), dan diaudit oleh rasionalisasi XAI demi pengadopsian penuh untuk kemaslahatan instansi kedokteran darurat yang mutakhir.
