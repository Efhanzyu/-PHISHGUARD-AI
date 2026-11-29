# LAPORAN LENGKAP PROYEK UJIAN AKHIR SEMESTER (UAS)
# KEAMANAN INFORMASI (SEMESTER 5)

---

## **JUDUL PROYEK:**
### **PHISHGUARD AI — HYBRID CYBER INTELLIGENCE PLATFORM**
#### *Implementasi Defensive Machine Learning untuk Deteksi Dini URL Phishing Berbasis Ekstraksi 16 Fitur Leksikal, Proteksi Zero Data Leakage, dan Antarmuka Intelijen Interaktif*

**Repositori GitHub:** [https://github.com/Efhanzyu/-PHISHGUARD-AI.git](https://github.com/Efhanzyu/-PHISHGUARD-AI.git)  
**Aplikasi Live Cloud:** [https://phishguard-detector.streamlit.app](https://phishguard-detector.streamlit.app)  
**Tahun Akademik:** 2026/2027  

---

## DAFTAR ISI
1. [BAB I: PENDAHULUAN](#bab-i-pendahuluan)
   - 1.1 Latar Belakang Masalah
   - 1.2 Rumusan Masalah
   - 1.3 Tujuan Proyek
   - 1.4 Manfaat & Signifikansi
   - 1.5 Batasan Sistem & Ruang Lingkup
2. [BAB II: LANDASAN TEORI & TINJAUAN PUSTAKA](#bab-ii-landasan-teori--tinjauan-pustaka)
   - 2.1 Konsep Serangan Phishing & Social Engineering
   - 2.2 Anatomi Struktur Uniform Resource Locator (URL)
   - 2.3 Pendekatan Deteksi: Blacklist vs Heuristik Machine Learning
   - 2.4 Algoritma Decision Tree (CART)
   - 2.5 Algoritma Random Forest (Ensemble Learning)
   - 2.6 Konsep Data Leakage & Mitigasi dalam Siklus ML
   - 2.7 Metrik Evaluasi Klasifikasi Biner Keamanan
3. [BAB III: METODOLOGI & ARSITEKTUR SISTEM](#bab-iii-metodologi--arsitektur-sistem)
   - 3.1 Diagram Alur Sistem (System Flowchart)
   - 3.2 Profil & Kurasi Dataset
   - 3.3 Taksonomi 16 Fitur Leksikal & Struktural URL
   - 3.4 Pipeline Pra-pemrosesan Data (Data Preprocessing)
   - 3.5 Protokol Partisi Data (Stratified 80:20 Split)
   - 3.6 Protokol Zero Data Leakage
4. [BAB IV: IMPLEMENTASI TEKNIS SISTEM](#bab-iv-implementasi-teknis-sistem)
   - 4.1 Struktur Direktori Proyek
   - 4.2 Mesin Ekstraksi Fitur Leksikal (`url_feature_extractor.py`)
   - 4.3 Pipeline Pelatihan & Serialisasi Model (`train_model.py`)
   - 4.4 Engine Dashboard & Logika Inferensi (`dashboard_utils.py`)
   - 4.5 Visualisasi Graf Topologi Interaktif HTML5 Canvas (`network_visualization.py`)
   - 4.6 Antarmuka Web Streamlit Multi-Halaman (`app.py`)
   - 4.7 Postur Keamanan & Security Hardening
   - 4.8 Desain Responsif Lintas Platform (Desktop & Mobile)
5. [BAB V: HASIL, PENGUJIAN, DAN PEMBAHASAN](#bab-v-hasil-pengujian-dan-pembahasan)
   - 5.1 Hasil Komparasi Performa Model (Random Forest vs Decision Tree)
   - 5.2 Analisis Trade-off Kritis: False Positive vs False Negative
   - 5.3 Analisis Kontribusi Fitur (Gini Feature Importance)
   - 5.4 Evaluasi Multikolinearitas (Korelasi Pearson)
   - 5.5 Hasil Pengujian Fungsional Terpadu (Integration Tests: 10/10 PASS)
   - 5.6 Hasil Pengujian Ketahanan Keamanan (Security Tests: 9/9 PASS)
6. [BAB VI: PANDUAN PENGGUNAAN & REPRODUKSI](#bab-vi-panduan-penggunaan--reproduksi)
   - 6.1 Kebutuhan Sistem & Dependensi
   - 6.2 Langkah Instalasi & Menjalankan secara Lokal
   - 6.3 Panduan Eksekusi Pengujian Otomatis
7. [BAB VII: KESIMPULAN & SARAN](#bab-vii-kesimpulan--saran)
   - 7.1 Kesimpulan
   - 7.2 Saran & Rencana Pengembangan Masa Depan
8. [LAMPIRAN & DOKUMENTASI](#lampiran--dokumentasi)

---

# BAB I: PENDAHULUAN

### 1.1 Latar Belakang Masalah
Serangan rekayasa sosial (*social engineering*), khususnya melalui media tautan palsu (*phishing URL*), secara konsisten menempati urutan teratas sebagai vektor awal (*initial access vector*) intrusi siber global. Berdasarkan laporan ancaman siber internasional, lebih dari 80% insiden kebocoran data sensitif (*data breach*) dan serangan ransomware diawali oleh keberhasilan manipulasi kredensial pengguna melalui laman tiruan yang disebarkan lewat email, pesan instan, maupun media sosial.

Mekanisme pertahanan tradisional yang mengandalkan **daftar hitam (*blacklist filtering*)** seperti DNS blocklist atau signature database statis memiliki kelemahan mendasar:
1. **Zero-Day Gap**: Tautan phishing baru yang belum pernah dilaporkan dapat beroperasi bebas selama 24 hingga 48 jam pertama sebelum terindeks oleh penyedia reputasi domain.
2. **Short-Lived Infrastructure**: Penyerang modern memanfaatkan *fast-flux DNS*, *domain generation algorithms (DGA)*, dan domain gratis/sekali-pakai (*disposable domains*) yang umurnya rata-rata di bawah 4 jam.
3. **Evasion Techniques**: Manipulasi leksikal canggih seperti pemanjangan direktori (*path padding*), *typosquatting*, penggunaan subdomain bertingkat (*brand impersonation in subdomain*), dan URL encoding sengaja dirancang untuk mengelabui filter pencocokan string konvensional.

Oleh karena itu, diperlukan paradigma pertahanan cerdas (**Defensive Artificial Intelligence**) yang mampu menggeneralisasi dan mendeteksi pola ancaman secara mandiri berdasarkan struktur internal string URL tanpa harus bergantung pada pencocokan database masa lalu.

### 1.2 Rumusan Masalah
1. Bagaimana merancang dan mengekstraksi representasi fitur leksikal dan struktural dari string URL yang relevan dan diskriminatif untuk mendeteksi indikasi phishing?
2. Bagaimana membangun dan membandingkan performa model Machine Learning (*Decision Tree* vs *Random Forest*) dalam mengklasifikasikan URL secara akurat dengan tingkat *False Positive* serendah mungkin?
3. Bagaimana menjamin sistem bebas dari *Data Leakage* selama siklus hidup pemodelan dan inferensi produksi?
4. Bagaimana mengemas model tersebut ke dalam platform intelijen siber (*Cyber Intelligence Dashboard*) yang interaktif, aman dari kerentanan web (seperti SSRF dan CSV Injection), serta responsif diakses dari desktop maupun perangkat seluler?

### 1.3 Tujuan Proyek
1. Mengembangkan pipeline ekstraksi mandiri berbasis 16 parameter leksikal dan statistik URL tanpa melakukan koneksi jaringan eksternal (*Zero SSRF*).
2. Melatih dan mengevaluasi dua algoritma pembelajaran mesin pohon keputusan (*Decision Tree* dan *Random Forest*) pada dataset terstandarisasi dengan 100.872 sampel.
3. Membangun platform web **PhishGuard AI v3.5** menggunakan Streamlit yang dilengkapi visualisasi graf topologi fitur 60 FPS, pemindai URL tunggal, dan pemroses berkas CSV massal (*Batch Threat Triage*).
4. Melakukan audit komprehensif terhadap aspek fungsionalitas dan ketahanan keamanan (*security hardening*).
5. Menerapkan deployment cloud sehingga platform dapat diakses publik oleh analis keamanan maupun pengguna awam.

### 1.4 Manfaat & Signifikansi
- **Bagi Security Operations Center (SOC) & Analis**: Menyediakan alat bantu triase cepat ribuan URL ancaman per detik dengan penjelasan fitur (*explainable AI*) yang transparan.
- **Bagi Pengguna Akhir**: Memberikan lapisan perlindungan proaktif sebelum mengakses tautan mencurigakan.
- **Bagi Pengembangan Akademik**: Menjadi bukti nyata penerapan prinsip integritas data, komparasi model berbasis metrik seimbang, dan hardening aplikasi dalam mata kuliah Keamanan Informasi.

### 1.5 Batasan Sistem & Ruang Lingkup
- Model dilatih menggunakan dataset URL statis yang berfokus pada fitur leksikal, sintaksis, dan struktural URL.
- Sistem **tidak** melakukan *web crawling* aktif terhadap konten HTML atau skrip JavaScript halaman tujuan guna menjamin kecepatan inferensi (<15 milidetik per URL) dan mencegah risiko eksekusi kode berbahaya pada server.
- Verifikasi keamanan difokuskan pada manipulasi input, pencegahan *Server-Side Request Forgery* (SSRF), *CSV Formula Injection*, dan kontrol batas alokasi memori (*DoS Prevention*).

---

# BAB II: LANDASAN TEORI & TINJAUAN PUSTAKA

### 2.1 Konsep Serangan Phishing & Social Engineering
Phishing adalah teknik penipuan di mana penyerang menyamar sebagai entitas terpercaya (misalnya bank, platform e-commerce, atau penyedia layanan cloud) untuk memanipulasi korban agar menyerahkan informasi rahasia, seperti username, password, nomor kartu kredit, atau token OTP.

Secara teknis, penyerang memanfaatkan URL palsu yang memiliki kemiripan visual (*visual deception*) dengan situs resmi. Pola umum meliputi:
- **Typosquatting / Combosquatting**: Mengubah sedikit ejaan domain (misal `paypa1-security.com` atau `bca-klik-verifikasi.id`).
- **Subdomain Deception**: Menaruh nama merek resmi di tingkat subdomain (misal `login.paypal.com.account-update-notice.xyz`).
- **Path Manipulation**: Menggunakan direktori path yang sangat panjang dengan banyak parameter kueri untuk mengaburkan nama host sebenarnya di bilah alamat peramban seluler.

### 2.2 Anatomi Struktur Uniform Resource Locator (URL)
Sesuai standar RFC 3986, struktur URL terdiri dari komponen-komponen berikut:
```text
https://secure.banking-auth.co.id:443/personal/login.php?session=xyz&id=101#header
\___/   \_______________________/ \_/ \________________/ \______________/ \____/
Schema          Hostname          Port       Path             Query       Fragment
```
- **Schema/Protocol**: Protokol transmisi data (`http` vs `https`).
- **Hostname / FQDN**: Terdiri dari Subdomain, Second-Level Domain (SLD), dan Top-Level Domain (TLD).
- **Path**: Struktur direktori hierarkis menuju sumber daya target di server.
- **Query String**: Parameter dinamis pengiriman data yang diawali tanda tanya (`?`).

### 2.3 Pendekatan Deteksi: Blacklist vs Heuristik Machine Learning
| Karakteristik | Pendekatan Blacklist (Tradisional) | Pendekatan Machine Learning (PhishGuard AI) |
| :--- | :--- | :--- |
| **Mekanisme** | Pencocokan eksak database domain/URL terdaftar | Ekstraksi vektor fitur leksikal & klasifikasi probabilistik |
| **Waktu Respons** | Bergantung pada laporan korban / penelusuran manual | Instan (< 15 ms per URL baru) |
| **Penanganan Zero-Day**| Gagal mendeteksi URL yang belum pernah terlihat | **Sangat Baik**: Mampu menggeneralisasi pola serangan baru |
| **Kebutuhan Jaringan** | Membutuhkan kueri live DNS / API pihak ketiga | **Offline/Lokal**: Bebas dari risiko latensi & kebocoran kueri |
| **Kelemahan** | Rentan terhadap teknik *domain cycling* dan pemendek URL | Membutuhkan pelatihan data berkualitas & mitigasi data leakage |

### 2.4 Algoritma Decision Tree (CART)
Decision Tree model CART (*Classification and Regression Trees*) membagi ruang fitur secara biner dan rekursif dengan memaksimalkan penurunan ketidakmurnian (*impurity reduction*). Ketidakmurnian node dihitung menggunakan **Gini Impurity**:
$$I_G(p) = 1 - \sum_{i=1}^{C} p_i^2$$
di mana $C$ adalah jumlah kelas ($C=2$: Legitimate dan Phishing) dan $p_i$ adalah proporsi sampel kelas $i$ pada node tersebut.

Pada setiap percabangan node, fitur $f$ dan nilai batas (*threshold*) $\theta$ dipilih untuk memaksimalkan **Information Gain**:
$$\Delta I_G = I_G(parent) - \left( \frac{N_{left}}{N} I_G(left) + \frac{N_{right}}{N} I_G(right) \right)$$

*Kelebihan*: Cepat, mudah diinterpretasikan, dan tidak memerlukan normalisasi skala fitur.  
*Kelemahan*: Rentan mengalami *overfitting* terhadap data latih jika kedalamannya tidak dibatasi (*unpruned*).

### 2.5 Algoritma Random Forest (Ensemble Learning)
Random Forest adalah algoritma ensemble berbasis *Bagging (Bootstrap Aggregating)* yang membangun ratusan pohon keputusan secara independen. Algoritma ini memperkenalkan dua tingkat keacakan:
1. **Bootstrap Sampling**: Setiap pohon dilatih menggunakan subset acak berukuran $N$ yang diambil dengan pengembalian (*sampling with replacement*) dari dataset latih.
2. **Random Feature Subspace**: Pada setiap percabangan node, hanya subset acak sebanyak $m \approx \sqrt{M}$ fitur yang dipertimbangkan dari total $M$ fitur (pada proyek ini $m = \sqrt{16} = 4$).

Prediksi probabilitas ensemble dihitung dari rata-rata suara (*majority vote / soft voting*) seluruh $B$ pohon ($B=100$):
$$P(Y = 1 \mid X) = \frac{1}{B} \sum_{b=1}^{B} P_b(Y = 1 \mid X)$$

*Kelebihan*: Mengurangi varians model secara drastis tanpa meningkatkan bias, sangat tangguh terhadap noise, dan menghasilkan nilai estimasi probabilitas yang halus (*smooth decision boundary*).

### 2.6 Konsep Data Leakage & Mitigasi dalam Siklus ML
Data Leakage terjadi apabila informasi dari luar data latih (khususnya informasi yang secara langsung atau tidak langsung membocorkan label target) meresap ke dalam proses inferensi atau pemilihan fitur. Dalam klasifikasi phishing:
- Jika kolom target `ClassLabel` atau kolom penanda identitas seperti `URL` dibiarkan masuk ke dalam matriks input inferensi `X`, model akan tampak memiliki akurasi 100% saat evaluasi, namun akan langsung gagal di lingkungan produksi nyata.
- **Pencegahan**: Penegakan isolasi skema input, penguncian daftar 16 nama fitur wajib, pembuangan eksplisit kolom target sebelum inferensi, dan validasi independen melalui pengujian integrasi otomatis.

### 2.7 Metrik Evaluasi Klasifikasi Biner Keamanan
Dalam domain cybersecurity, evaluasi tidak boleh hanya mengandalkan Akurasi, karena biaya kesalahan (*cost of error*) antara False Positive dan False Negative tidaklah simetris:
- **True Positive (TP)**: URL phishing yang berhasil dideteksi sebagai Phishing.
- **True Negative (TN)**: URL legitimate yang berhasil dideteksi sebagai Legitimate.
- **False Positive (FP - Tipe I)**: URL legitimate yang salah dideteksi sebagai Phishing (Menyebabkan *alert fatigue* dan pemblokiran pengguna sah).
- **False Negative (FN - Tipe II)**: URL phishing yang lolos sebagai Legitimate (Menyebabkan kebocoran data dan intrusi fatal).

Formulasi metrik:
$$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$
$$\text{Precision} = \frac{TP}{TP + FP}$$
$$\text{Recall (Sensitivity)} = \frac{TP}{TP + FN}$$
$$\text{F1-Score} = 2 \times \frac{\text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$
$$\text{ROC-AUC} = \int_{0}^{1} \text{TPR}(FPR) \, d(FPR)$$

---

# BAB III: METODOLOGI & ARSITEKTUR SISTEM

### 3.1 Diagram Alur Sistem (System Flowchart)
Arsitektur end-to-end PhishGuard AI dirancang modular dan bebas dari ketergantungan koneksi jaringan luar:

```mermaid
flowchart TD
    A["Input: String URL Tunggal atau Berkas CSV Massal"] --> B["Modul Validasi & Keamanan Input"]
    B --> C{"Cek Format & Ukuran"}
    C -- "Ukuran > 50.000 Baris / Formula Injection" --> D["Tolak Input & Munculkan Peringatan Keamanan"]
    C -- "Format Valid & Aman" --> E["Modul Ekstraksi Fitur Leksikal (Zero SSRF)"]
    
    E --> F["Ekstraksi 16 Parameter Numerik URL"]
    F --> G["Pembersihan Data & Imputasi NaN/Inf"]
    G --> H["Protokol Isolasi Fitur (Drop Target & URL Asli)"]
    
    H --> I["Matriks Input Inferensi X (16 Dimensi float64)"]
    I --> J["Champion Model: Random Forest (100 Trees)"]
    
    J --> K["Kalkulasi Skor Probabilitas Phishing & Kelas Prediksi"]
    K --> L["Antarmuka Visualisasi Streamlit"]
    
    L --> M1["Visualisasi Graf Topologi Interaktif (HTML5 Canvas 60 FPS)"]
    L --> M2["Hasil Prediksi Tunggal & Gauge Risiko"]
    L --> M3["Tabel Triase Massal CSV & Unduhan Hasil Aman"]
    L --> M4["Dashboard Analitika Kurva ROC & Confusion Matrix"]
```

### 3.2 Profil & Kurasi Dataset
Dataset yang digunakan dalam proyek ini telah melalui tahap audit integritas data yang ketat:
- **Jumlah Baris Bersih**: **100.872 entri data**.
- **Proporsi Kelas Asli**:
  - Legitimate (`ClassLabel = 0`): **63.495 entri** (62.95%)
  - Phishing (`ClassLabel = 1`): **37.377 entri** (37.05%)
- **Kondisi Data Awal**: Bersih dari duplikasi, penanganan nilai hilang (*missing values*) menggunakan imputasi median dari data latih, dan normalisasi nilai tak hingga (*infinite values*).

### 3.3 Taksonomi 16 Fitur Leksikal & Struktural URL
Seluruh 16 parameter diekstraksi murni secara lokal menggunakan logika string aritmetika, pemecahan token, dan pencocokan pola regex:

| No | Nama Fitur | Tipe Data | Definisi & Rasional Keamanan | Nilai Tipikal Phishing |
| :-: | :--- | :---: | :--- | :---: |
| 1 | `url_length` | Integer | Panjang total karakter URL. URL phishing sering menyematkan nama merek dan token acak panjang. | $\ge 75$ karakter |
| 2 | `has_ip_address` | Biner (0/1) | Menandakan apakah host berupa alamat IPv4 langsung. Jarang digunakan oleh situs resmi. | 1 |
| 3 | `dot_count` | Integer | Jumlah karakter titik (`.`). Indikator manipulasi subdomain bertingkat. | $\ge 4$ titik |
| 4 | `https_flag` | Biner (0/1) | Keberadaan protokol HTTPS. Phishing modern mulai banyak menggunakan sertifikat SSL gratisan. | 0 atau 1 |
| 5 | `url_entropy` | Float | Nilai *Shannon Entropy* yang mengukur tingkat keacakan string URL. | $> 4.2$ bits/char |
| 6 | `token_count` | Integer | Jumlah token hasil pemisahan karakter delimiter (`/`, `-`, `_`, `?`, `=`). | $\ge 8$ token |
| 7 | `subdomain_count` | Integer | Jumlah tingkatan subdomain (misal `a.b.c.target.com` = 3 subdomain). | $\ge 2$ level |
| 8 | `query_param_count` | Integer | Jumlah pasangan parameter kueri (`key=value`) setelah tanda `?`. | $\ge 3$ parameter |
| 9 | `tld_length` | Integer | Panjang karakter Top-Level Domain (misal `.com` = 3, `.accountant` = 10). | $> 4$ karakter |
| 10 | `path_length` | Integer | Panjang karakter segmen direktori setelah domain host. **Fitur Paling Dominan**. | $\ge 45$ karakter |
| 11 | `has_hyphen_in_domain` | Biner (0/1) | Keberadaan tanda hubung (`-`) pada domain utama (indikasi kuat *typosquatting*). | 1 |
| 12 | `number_of_digits` | Integer | Jumlah digit numerik (0–9) dalam keseluruhan string URL. | $\ge 8$ angka |
| 13 | `tld_popularity` | Biner (0/1) | Mengindikasikan apakah TLD tergolong bereputasi tinggi (`.com`, `.org`, `.id`, `.edu`, dll). | 0 (TLD langka/murah) |
| 14 | `suspicious_file_extension`| Biner (0/1) | Keberadaan ekstensi file berbahaya di akhir path (`.exe`, `.zip`, `.scr`, `.apk`, `.php`).| 1 |
| 15 | `domain_name_length` | Integer | Panjang karakter nama domain utama (SLD). | $\ge 20$ karakter |
| 16 | `percentage_numeric_chars` | Float | Rasio persentase jumlah karakter angka terhadap panjang keseluruhan URL. | $> 15.0\%$ |

### 3.4 Pipeline Pra-pemrosesan Data (Data Preprocessing)
Tahapan pembersihan data diimplementasikan dalam skrip `src/preprocessing.py`:
1. **Sanitasi Header & Tipe Data**: Memastikan seluruh 16 nama kolom terpetakan seragam dengan tipe numerik baku (`float64` / `int64`).
2. **Pembersihan Outlier & Nilai Ekstrem**:
   - Nilai $NaN$ diimputasi menggunakan median kolom fitur latih.
   - Nilai $+\infty$ dan $-\infty$ dinormalisasi ke batas atas/bawah yang valid.
3. **Ekstraksi Metadata Tampilan**: Kolom identitas non-fitur (`URL`) dipisahkan ke dalam struktur metadata tersendiri agar tidak mencemari proses fitting model.

### 3.5 Protokol Partisi Data (Stratified 80:20 Split)
Untuk memastikan evaluasi model mencerminkan performa dunia nyata secara adil, dataset dipartisi menggunakan metode **Stratified Sampling** dengan rasio 80% data latih dan 20% data uji independen:
- **Training Set (`train_set.csv`)**: **80.697 baris** (50.796 Legitimate, 29.901 Phishing). Digunakan eksklusif untuk pelatihan model.
- **Testing Set (`test_set.csv`)**: **20.175 baris** (12.699 Legitimate, 7.476 Phishing). Dikunci rapat sebagai data uji *unseen* untuk evaluasi final.

Distribusi perbandingan kelas 63:37 dipertahankan secara identik pada kedua partisi untuk mencegah bias seleksi data.

### 3.6 Protokol Zero Data Leakage
PhishGuard AI menerapkan protokol ketat tiga lapis untuk menjamin bebas dari kebocoran data:
1. **Lapis 1 (Schema Guard)**: Skrip inferensi `dashboard_utils.py` secara tegas mengeksekusi `df.drop(columns=['ClassLabel'])` jika kolom tersebut terdeteksi di dalam file masukan.
2. **Lapis 2 (Strict Feature Alignment)**: Matriks input inferensi diindeks ulang secara eksplisit hanya menggunakan konstanta daftar 16 fitur wajib:
   ```python
   X_input = df[REQUIRED_FEATURES].astype(np.float64)
   ```
3. **Lapis 3 (Automated Unit Testing)**: Pengujian otomatis pada `src/test_integration.py` memvalidasi skenario di mana pengguna mengunggah CSV yang mengandung `ClassLabel`. Sistem berhasil mengeluarkan peringatan edukatif dan membuktikan bahwa `ClassLabel` tidak masuk ke dalam perhitungan inferensi model.

---

# BAB IV: IMPLEMENTASI TEKNIS SISTEM

### 4.1 Struktur Direktori Proyek
Proyek diorganisasikan dengan arsitektur modular enterprise:
```text
PHISHGUARD-AI/
├── .streamlit/
│   └── config.toml                  # Konfigurasi server Streamlit (XSRF, CORS, maxUploadSize)
├── assets/
│   └── styles.css                   # Design system bertema Cyber Intelligence (#061411 palette)
├── dataset/
│   └── processed/
│       ├── clean_url_features.csv   # Dataset terstandarisasi (100.872 baris)
│       ├── train_set.csv            # Partisi data latih 80% (80.697 baris)
│       └── test_set.csv             # Partisi data uji 20% (20.175 baris)
├── models/
│   ├── best_model.joblib            # Binary model Random Forest produksi
│   ├── random_forest_model.joblib   # Binary model Random Forest (100 trees)
│   ├── decision_tree_model.joblib   # Binary model Decision Tree baseline
│   └── model_metadata.json          # Metadata versi, fitur, hyperparameter, dan metrik
├── reports/
│   ├── figures/                     # 7 visualisasi grafik evaluasi akademik (PNG)
│   ├── confusion_matrix.png         # Heatmap matriks konfusi DT vs RF
│   ├── feature_importance.csv       # Tabel bobot Gini Importance 16 fitur
│   ├── metrics.json                 # Metrik evaluasi terstruktur
│   ├── model_comparison.csv         # Tabel komparasi kuantitatif kedua model
│   └── FINAL_PROJECT_AUDIT.md       # Laporan audit komprehensif sistem
├── src/
│   ├── dashboard_utils.py           # Engine pemuat model, caching, validasi, dan prediksi
│   ├── network_visualization.py     # Komponen Graf Topologi HTML5 Canvas 60 FPS
│   ├── ui_components.py             # Widget UI modular (Header, Metric Card, Gauge)
│   ├── url_feature_extractor.py     # Ekstraktor 16 fitur leksikal murni (Zero SSRF)
│   ├── test_integration.py          # 10 Skenario Functional Integration Tests
│   ├── train_model.py               # Skrip pelatihan dan evaluasi model
│   └── split_dataset.py             # Skrip stratified splitting dataset
├── tests/
│   └── test_security.py             # 9 Skenario Automated Security & Penetration Tests
├── app.py                           # Single-entrypoint aplikasi Streamlit multi-halaman
├── requirements.txt                 # Manifest pustaka Python yang dibutuhkan
├── SECURITY.md                      # Kebijakan postur keamanan & responsible disclosure
└── README.md                        # Dokumentasi repositori GitHub publik
```

### 4.2 Mesin Ekstraksi Fitur Leksikal (`url_feature_extractor.py`)
Modul ini bertugas menerima sembarang string URL mentah dan mengekstrak 16 dimensi fitur tanpa memicu request HTTP/DNS outbound:
- Menggunakan pustaka standar `urllib.parse` untuk membedah skema, netloc, path, dan query string.
- Menghitung Shannon Entropy dari string URL:
  $$H(S) = -\sum_{i=1}^{k} P(c_i) \log_2 P(c_i)$$
- Memeriksa keberadaan alamat IPv4 menggunakan ekspresi reguler `^(\d{1,3}\.){3}\d{1,3}$`.
- Mengevaluasi ekstensi file berisiko menggunakan set lookup `O(1)`.

### 4.3 Pipeline Pelatihan & Serialisasi Model (`train_model.py`)
Model dilatih menggunakan pustaka `scikit-learn` dengan parameter yang terkontrol untuk mencegah *overfitting*:
- **Decision Tree**:
  `DecisionTreeClassifier(criterion='gini', max_depth=12, min_samples_split=20, min_samples_leaf=10, random_state=42)`
- **Random Forest**:
  `RandomForestClassifier(n_estimators=100, max_depth=16, min_samples_split=10, min_samples_leaf=5, n_jobs=-1, random_state=42)`
- Model disimpan dalam format biner terkompresi menggunakan `joblib` bersama dengan file manifes `model_metadata.json` yang menyimpan timestamp pelatihan, versi dependensi, dan urutan nama fitur.

### 4.4 Engine Dashboard & Logika Inferensi (`dashboard_utils.py`)
- **Pemanfaatan `@st.cache_resource`**: Model seberat 2.05 MB di-cache ke dalam memori RAM server agar tidak dibaca ulang dari disk pada setiap interaksi pengguna, menjaga latensi inferensi di kisaran milidetik.
- **Validasi Skema Fleksibel**: Menerima file CSV masukan, memverifikasi ketersediaan 16 fitur wajib, melakukan imputasi otomatis bila ada nilai kosong, serta mengisolasi kolom target.
- **Batch Processing Berkecepatan Tinggi**: Menggunakan komputasi vektor `DataFrame` yang mampu memproses sekitar 276.000 URL per detik pada perangkat standar.

### 4.5 Visualisasi Graf Topologi Interaktif HTML5 Canvas (`network_visualization.py`)
Salah satu keunggulan estetika dan teknologi PhishGuard AI v3.5 adalah visualisasi topologi fitur kustom yang dibangun dari HTML5 Canvas murni (100% offline, tanpa pustaka eksternal pihak ketiga):
- **Central Core (PhishGuard Hub)**: Menggambarkan model Random Forest yang berdenyut (*breathing pulse*) dengan gelombang energi kosmik.
- **16 Satelit Fitur**: Mengorbit pada cincin orbital konsentris, di mana ukuran radius simpul sebanding dengan nilai Gini Importance fitur tersebut.
- **Efek Partikel Komet (Comet Trails)**: Partikel cahaya beranimasi pada 60 FPS menyusuri garis tepi (*edges*) menuju inti utama, merefleksikan aliran data fitur URL yang sedang diproses.
- **Interaktivitas Penuh**: Mendukung operasi drag, pan, zoom, hover tooltip, serta panel informasi detail (*bottom sheet drawer*) yang responsif terhadap ketukan layar sentuh pada perangkat HP.

### 4.6 Antarmuka Web Streamlit Multi-Halaman (`app.py`)
Aplikasi dikemas dalam arsitektur navigasi radio sidebar Streamlit dengan tema gelap bernuansa *Cyber Intelligence Command Center* (dominasi warna `#061411` deep background dan aksen `#35D6C0` mint glow):
1. **🌐 Intelligence Core (Topology)**: Halaman utama yang memadukan 5 kartu metrik evaluasi model, visualisasi graf topologi 16 dimensi fitur 60 FPS, dan tabel verifikasi komparatif.
2. **🧪 Threat Scanner (Single URL)**: Formulir pemindaian URL tunggal real-time dengan kartu vonis dinamis (*Critical Phishing Threat* vs *Threat Verification Passed*), persentase probabilitas serangan, dan tabel rincian 16 fitur leksikal.
3. **🔍 Batch Threat Triage (CSV)**: Antarmuka pengolahan massal file CSV, dilengkapi tab pengujian cepat 20.175 data uji resmi (*test_set.csv*) dan tab upload mandiri, diagram donat sebaran kelas, histogram probabilitas, serta tombol unduh berkas hasil klasifikasi.
4. **📊 Analytics & Validation**: Halaman inspeksi kurva empiris yang menyajikan Confusion Matrix komparatif, kurva Receiver Operating Characteristic (ROC-AUC), grafik peringkat Gini Feature Importance, dan Heatmap Korelasi Pearson.
5. **ℹ️ Neural Architecture**: Dokumentasi spesifikasi hyperparameter model, lingkungan pustaka, dan metadata checksum integritas file.
6. **📖 Defensive Protocol (Guide)**: Panduan metodologi operasional SOC mengenai analisis trade-off False Positive vs False Negative serta batasan metodologis sistem.

### 4.7 Postur Keamanan & Security Hardening
Sesuai standar mata kuliah Keamanan Informasi, aplikasi ini menerapkan pertahanan berlapis:
1. **Mitigasi Zero SSRF (Server-Side Request Forgery)**: Ekstraktor URL sama sekali tidak menginisiasi koneksi keluar (`requests.get`, `socket.connect`, dsb.). Penyerang tidak dapat memanfaatkan scanner untuk memindai port lokal server atau jaringan internal.
2. **Mitigasi CSV Formula Injection (CWE-1236)**: Pada saat ekspor hasil triase massal ke format CSV, karakter berbahaya seperti `=`, `+`, `-`, `@`, `\t`, `\r` di awal string URL dinetralkan sehingga file aman saat dibuka di Microsoft Excel.
3. **Proteksi Denial of Service (DoS Memory Exhaustion)**: File CSV masukan dibatasi maksimal 20 MB dan maksimal 50.000 baris per eksekusi. Input di luar batas tersebut langsung ditolak secara anggun.
4. **Proteksi XSRF & CORS**: Ditegakkan melalui berkas `.streamlit/config.toml` (`enableXsrfProtection = true` dan `enableCORS = true`).
5. **Aman dari Deserialisasi Berbahaya**: Memastikan loading model `joblib` hanya merujuk pada artefak internal terverifikasi.

### 4.8 Desain Responsif Lintas Platform (Desktop & Mobile)
Antarmuka telah dioptimalkan secara mendalam melalui file `assets/styles.css`:
- **Auto-Stacking & Grid 2 Kolom**: Pada layar smartphone (lebar $\le 768$ px), 5 kartu metrik global disusun rapi dalam grid 2 kolom dengan baris terakhir memenuhi lebar layar.
- **Safe-Area Margin Inset**: Mencegah teks deskripsi terpotong oleh sudut layar melengkung (*curved bezel*) smartphone modern seperti iPhone.
- **Tabel Responsif**: Menggunakan pembungkus `-webkit-overflow-scrolling: touch` sehingga tabel 16 fitur dapat digeser ke samping dengan mulus tanpa merusak tata letak halaman.
- **Preservasi Kontrol Sidebar**: Tombol pembuka menu sidebar (`[data-testid="collapsedControl"]`) diberi z-index 100.000 dan styling transparan agar tidak pernah hilang saat sidebar diciutkan.

---

# BAB V: HASIL, PENGUJIAN, DAN PEMBAHASAN

### 5.1 Hasil Komparasi Performa Model (Random Forest vs Decision Tree)
Pengujian empiris dilakukan pada test set independen sebanyak **20.175 sampel unseen URL** (12.699 Legitimate dan 7.476 Phishing). Hasil komparasi kuantitatif dirangkum pada tabel berikut:

| Metrik Evaluasi | Random Forest (Champion) | Decision Tree (Baseline) | Selisih Keunggulan | Keterangan & Makna Praktis |
| :--- | :---: | :---: | :---: | :--- |
| **Accuracy** | **99.9356%** | 99.9306% | **+0.0050%** | Kemampuan klasifikasi keseluruhan sangat tinggi. |
| **Precision** | **99.9866%** | 99.9064% | **+0.0802%** | **Keunggulan Signifikan**: Hampir 100% vonis phishing terbukti benar. |
| **Recall** | 99.8395% | **99.9064%** | -0.0669% | Decision tree sedikit lebih agresif menangkap serangan. |
| **F1-Score** | **99.9130%** | 99.9064% | **+0.0066%** | Nilai rata-rata harmonik Random Forest lebih unggul. |
| **ROC-AUC** | **0.999995** | 0.999585 | **+0.000410** | Kurva daya pembeda diskriminasi nyaris sempurna. |
| **False Positives (FP)** | **1 kasus** | 7 kasus | **7x Lebih Sedikit** | **Kritis**: Hanya 1 URL normal yang salah diblokir dari 12.699 data uji. |
| **False Negatives (FN)**| 12 kasus | **7 kasus** | -5 kasus | Hanya 12 serangan lolos dari 7.476 sampel phishing. |
| **True Positives (TP)** | 7.464 kasus | 7.469 kasus | - | Serangan phishing yang berhasil dinetralkan. |
| **True Negatives (TN)** | 12.698 kasus | 12.692 kasus | +6 kasus | Akses sah yang berhasil diizinkan tanpa gangguan. |

```text
Confusion Matrix: Random Forest pada 20.175 Data Uji
┌─────────────────────────┬──────────────────────┬──────────────────────┐
│                         │ Pred: Legitimate (0) │  Pred: Phishing (1)  │
├─────────────────────────┼──────────────────────┼──────────────────────┤
│ Actual: Legitimate (0)  │   12.698 (TN)        │        1 (FP)        │
│ Actual: Phishing (1)    │       12 (FN)        │    7.464 (TP)        │
└─────────────────────────┴──────────────────────┴──────────────────────┘
```

### 5.2 Analisis Trade-off Kritis: False Positive vs False Negative
Dalam dunia nyata operasional cybersecurity, angka False Positive dan False Negative memiliki dampak bisnis yang bertolak belakang:
1. **Dampak False Positive (Alarm Palsu)**:
   - Jika sistem mendeteksi domain sah (misalnya portal perbankan, portal akademik universitas, atau email partner bisnis) sebagai phishing, pengguna akan terblokir dari akses layanan esensial.
   - Hal ini menimbulkan *business disruption*, komplain pengguna, dan memicu *alert fatigue* bagi analis keamanan yang dibanjiri tiket investigasi palsu.
   - **Keberhasilan Random Forest**: Model ini berhasil menekan angka False Positive hingga ke tingkat **0.0079% (hanya 1 kesalahan dari 12.699 URL normal)**. Ini adalah alasan ilmiah mengapa Random Forest dipilih sebagai model produksi utama (*Champion Model*).
2. **Dampak False Negative (Serangan Lolos)**:
   - Jika URL phishing lolos sebagai legitimate, penyerang berpotensi mencuri kredensial pengguna.
   - Dengan Recall **99.84%**, Random Forest tetap mampu menyaring 7.464 dari 7.476 ancaman serangan (tingkat kelolosan hanya 0.16%).

### 5.3 Analisis Kontribusi Fitur (Gini Feature Importance)
Berdasarkan kalkulasi Gini Importance pada 100 pohon Random Forest, kontribusi relatif 16 fitur terhadap keputusan klasifikasi adalah sebagai berikut:

```text
1. path_length               ████████████████████ 38.79%
2. token_count               ████████ 15.06%
3. https_flag                ███████ 13.40%
4. number_of_digits          █████ 10.81%
5. percentage_numeric_chars  █████ 9.56%
6. url_length                ██ 4.22%
7. url_entropy               ██ 3.48%
8. domain_name_length        █ 1.94%
9. dot_count                 █ 1.48%
10. subdomain_count          0.57%
11. has_hyphen_in_domain     0.28%
12. suspicious_file_ext      0.17%
13. query_param_count        0.11%
14. tld_popularity           0.08%
15. tld_length               0.04%
16. has_ip_address           0.01%
```
- **Temuan Utama**: Panjang direktori path (`path_length`) mendominasi sebesar **38.79%**, diikuti jumlah pemisah token (`token_count` 15.06%) dan protokol HTTPS (`https_flag` 13.40%). Temuan ini selaras dengan tren phishing modern di mana penyerang membuat direktori bersarang yang panjang di layanan hosting publik (misal Firebase, GitHub Pages, Vercel) untuk menyembunyikan formulir credential harvesting.

### 5.4 Evaluasi Multikolinearitas (Korelasi Pearson)
Pemeriksaan matriks korelasi menunjukkan korelasi positif yang wajar antara `url_length`, `path_length`, dan `token_count` ($r \approx 0.72 - 0.81$), yang secara intuitif masuk akal karena penambahan path otomatis memperpanjang total URL. Karena Random Forest memilih subset acak fitur pada setiap split node ($m = 4$), multikolinearitas moderat ini tidak menurunkan akurasi model, melainkan memperkaya keberagaman sudut pandang pohon ensemble.

### 5.5 Hasil Pengujian Fungsional Terpadu (Integration Tests: 10/10 PASS)
Pengujian otomatis menggunakan modul `unittest` pada berkas `src/test_integration.py` memverifikasi seluruh komponen fungsional:
```text
test_01_model_loading ................................................... OK
test_02_metadata_features (16 Dimensi Terverifikasi) ..................... OK
test_03_valid_csv_upload_inference ...................................... OK
test_04_missing_required_features_rejection ............................. OK
test_05_empty_dataframe_handling ........................................ OK
test_06_missing_values_imputation ....................................... OK
test_07_infinity_values_handling ........................................ OK
test_08_class_label_leakage_protection (Target Eksklusi Eksplisit) ....... OK
test_09_url_metadata_preservation ....................................... OK
test_10_heuristic_url_feature_extractor ................................. OK
----------------------------------------------------------------------
Ran 10 tests in 2.785s — STATUS: 10/10 PASS (100%)
```

### 5.6 Hasil Pengujian Ketahanan Keamanan (Security Tests: 9/9 PASS)
Pengujian penetrasi lokal otomatis pada berkas `tests/test_security.py` memvalidasi postur keamanan sistem:
```text
test_01_ssrf_mitigation (Tidak ada outbound socket/HTTP request) ........ OK
test_02_csv_injection_neutralization (Karakter =+-@ dinetralkan) ........ OK
test_03_memory_exhaustion_dos_protection (Batas upload ditegakkan) ....... OK
test_04_path_traversal_mitigation ....................................... OK
test_05_joblib_deserialization_safety ................................... OK
test_06_input_data_sanitization ......................................... OK
test_07_xsrf_and_cors_configuration .................................... OK
test_08_error_information_disclosure (Pesan error tidak bocor stacktrace) OK
test_09_secure_headers_presence ......................................... OK
----------------------------------------------------------------------
Ran 9 tests in 3.120s — STATUS: 9/9 PASS (100%)
```

---

# BAB VI: PANDUAN PENGGUNAAN & REPRODUKSI

### 6.1 Kebutuhan Sistem & Dependensi
- **Sistem Operasi**: Windows 10/11, Linux (Ubuntu/Debian), atau macOS.
- **Python**: Versi 3.10, 3.11, atau 3.12.
- **Pustaka Utama**: `streamlit>=1.40`, `scikit-learn>=1.4`, `pandas>=2.1`, `numpy>=1.26`, `joblib>=1.3`, `matplotlib>=3.8`, `seaborn>=0.13`.

### 6.2 Langkah Instalasi & Menjalankan secara Lokal

1. **Clone Repositori dari GitHub**:
   ```bash
   git clone https://github.com/Efhanzyu/-PHISHGUARD-AI.git
   cd -PHISHGUARD-AI
   ```

2. **Buat & Aktifkan Virtual Environment**:
   ```bash
   # Windows (PowerShell)
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1

   # Linux / macOS
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Instal Seluruh Dependensi**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Jalankan Aplikasi Streamlit**:
   ```bash
   streamlit run app.py
   ```
   Aplikasi akan otomatis terbuka pada browser di alamat: `http://localhost:8501`.

### 6.3 Panduan Eksekusi Pengujian Otomatis
Untuk memvalidasi integritas kode dan keamanannya secara mandiri:
```bash
# Menjalankan Functional Integration Tests
python -m unittest src/test_integration.py -v

# Menjalankan Security & Penetration Tests
python -m unittest tests/test_security.py -v
```

---

# BAB VII: KESIMPULAN & SARAN

### 7.1 Kesimpulan
1. **Pencapaian Tujuan**: Proyek PhishGuard AI telah berhasil memenuhi seluruh tujuan perancangan platform deteksi dini URL phishing berbasis machine learning dengan pendekatan *Defensive AI*.
2. **Kualitas Model**: Model Random Forest (100 trees) terbukti sangat tangguh dan teruji pada 20.175 sampel unseen dengan Akurasi **99.94%**, F1-Score **99.91%**, dan ROC-AUC **0.999995**. Nilai False Positive yang ditekan hingga **hanya 1 kasus (0.0079%)** menjadikannya model ideal untuk lingkungan operasional tanpa mengganggu aktivitas browsing pengguna sah.
3. **Integritas Tanpa Kompromi**: Pengujian membuktikan sistem **100% bebas dari kebocoran data (*zero data leakage*)**, baik dari segi pemisahan partisi dataset maupun penguncian matriks input inferensi.
4. **Keamanan & Estetika Unggul**: Implementasi graf topologi fitur HTML5 Canvas 60 FPS dan antarmuka responsif memberikan pengalaman pengguna yang futuristik sekaligus aman dari kerentanan umum seperti SSRF dan CSV Injection.
5. **Kesiapan Publik**: Proyek telah ter-deploy secara live di Streamlit Cloud dan memiliki repositori kode yang terdokumentasi rapi di GitHub.

### 7.2 Saran & Rencana Pengembangan Masa Depan
1. **Pengembangan Ekstensi Peramban (Browser Extension)**: Mengintegrasikan model PhishGuard AI ke dalam WebExtension API (Chrome/Firefox) agar dapat memindai tautan secara real-time saat pengguna mengarahkan kursor (*hover link*) di browser.
2. **Eksplorasi Model Berbasis Karakter (NLP Transformer)**: Melatih model arsitektur 1D-CNN atau CharBERT untuk menangkap representasi semantik hierarki karakter tanpa perlu ekstraksi fitur manual.
3. **Active Retraining Pipeline**: Membangun mekanisme umpan balik (*analyst feedback loop*) yang memungkinkan analis SOC menandai false positive baru untuk pelatihan ulang model secara otomatis (*continuous learning*).

---

# LAMPIRAN & DOKUMENTASI

- **Tautan Repositori GitHub**: [https://github.com/Efhanzyu/-PHISHGUARD-AI.git](https://github.com/Efhanzyu/-PHISHGUARD-AI.git)
- **Tautan Live Cloud**: [https://phishguard-detector.streamlit.app](https://phishguard-detector.streamlit.app)
- **File Laporan Audit Internal**: `reports/FINAL_PROJECT_AUDIT.md`
- **File Matriks Metrik Evaluasi**: `reports/metrics.json`
- **File Kebijakan Keamanan**: `SECURITY.md`

---
*Dokumen ini disusun sebagai panduan dan materi penyusunan Laporan Ujian Akhir Semester (UAS) Mata Kuliah Keamanan Informasi, Semester 5.*
