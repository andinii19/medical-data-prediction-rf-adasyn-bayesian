# 🏥 Application of ADASYN and Bayesian Optimization to Random Forests for Cervical Cancer Classification
Proyek ini merupakan eksperimen **Machine Learning** untuk mengklasifikasikan data medis. 
Tantangan utama dalam dataset medis adalah **ketidakseimbangan kelas (Imbalanced Data)** dan **waktu komputasi yang besar** dari penggunaan metode optimasi konvesional seperti GridSearchCV, 
yang sering kali membuat model bias terhadap kelas mayoritas dan pemakaian waktu yang lama.
Untuk menyelesaikan masalah ini, 
proyek ini mengimplementasikan algoritma **Random Forest** yang dioptimasi menggunakan teknik *oversampling* **ADASYN** dan *hyperparameter tuning* dengan **Bayesian Optimization**.

Proyek ini juga sudah di publikasikan pada MEI 2026 di SISFO Jurnal Ilmiah yang terakreditasi Sinta 3 https://doi.org/10.29103/sisfo.v10i1.26973

## 📁 Struktur Proyek & Alur Eksperimen

Proyek ini dibangun melalui pendekatan iteratif dalam 3 tahapan eksperimen. Masing-masing tahapan didokumentasikan dalam *Jupyter Notebook* terpisah:

*   `notebooks/1_RF_Baseline.ipynb`: Membangun model klasifikasi dasar menggunakan algoritma Random Forest standar tanpa perlakuan khusus pada ketidakseimbangan data.
*   `notebooks/2_RF_ADASYN.ipynb`: Menerapkan teknik ADASYN (*Adaptive Synthetic*) untuk melakukan *oversampling* pada kelas minoritas, sehingga model dapat belajar dari distribusi data yang lebih seimbang.
*   `notebooks/3_RF_ADASYN_BO.ipynb`: Mengintegrasikan algoritma *Bayesian Optimization* untuk mencari kombinasi *hyperparameter* terbaik pada Random Forest baik itu sebelum _oversampling_ maupun sesudah

## 📊 Sumber Data
Dataset yang digunakan dalam riset ini adalah dataset publik yang diperoleh dari _UCI Machine Learning_. terdapat 858 rekam medis dan 36 fitur
dataset .csv dapat diakses pada folder dataset atau langsung ke https://uci-ics-mlr-prod.aws.uci.edu/dataset/383/cervical+cancer+risk+factors

## 📈 Hasil Evaluasi
Eksperimen bertahap ini membuktikan bahwa penanganan data yang tepat dan optimasi *hyperparameter* secara signifikan meningkatkan kemampuan model dalam mengenali kasus minoritas.

| Models | Data Split Ratio | Accuracy | Recall | Precision | F1-Score | Time (Seconds) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Random Forest | 90:10 | 0.963855 | 0.600000 | 0.750000 | 0.666667 | 353.45 |
| Random Forest | 80:20 | 0.975904 | 0.818182 | 0.818182 | 0.818182 | 353.45 |
| Random Forest | 70:30 | 0.959839 | 0.687500 | 0.687500 | 0.687500 | 353.45 |
| Random Forest and ADASYN | 90:10 | 0.980645 | 0.974026 | 0.986842 | 0.980392 | 385.05 |
| Random Forest and ADASYN | 80:20 | 0.987055 | 0.987013 | 0.987013 | 0.987013 | 385.05 |
| Random Forest and ADASYN | 70:30 | 0.980603 | 0.991342 | 0.970339 | 0.980728 | 385.05 |
| Random Forest and Bayesian Optimization | 90:10 | 0.951807 | 0.400000 | 0.666667 | 0.5 | 23.72 |
| Random Forest and Bayesian Optimization | 80:20 | 0.963855 | 0.63634 | 0.777778 | 0.7 | 24.51 |
| Random Forest and Bayesian Optimization | 70:30 | 0.951807 | 0.562500 | 0.642857 | 0.6 | 23.76 |
| **Random Forest, ADASYN and Bayesian optimization** | **90:10** | **0.980645** | **0.974026** | **0.986842** | **0.980392** | **30.32** |
| **Random Forest, ADASYN and Bayesian optimization** | **80:20** | **0.983819** | **0.987013** | **0.980645** | **0.983819** | **31.40** |
| **Random Forest, ADASYN and Bayesian optimization** | **70:30** | **0.980603** | **0.991342** | **0.970339** | **0.980728** | **32.66** |

*Kesimpulan: Kombinasi ADASYN untuk penyeimbangan data dan Bayesian Optimization untuk efisiensi tuning berhasil memberikan peningkatan performa terbaik pada metrik evaluasi akhir.*
