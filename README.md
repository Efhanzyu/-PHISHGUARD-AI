<div align="center">

# 🛡️ PHISHGUARD AI
### **Hybrid Cyber Intelligence Platform v3.5**

*Sistem Deteksi Dini Tautan Phishing Berbasis Machine Learning dengan Ekstraksi 16 Fitur Leksikal (Zero SSRF), Proteksi Zero Data Leakage, dan Antarmuka Intelijen Interaktif.*

[![Live App](https://img.shields.io/badge/Live%20Demo-Streamlit%20Cloud-35D6C0?style=for-the-badge&logo=streamlit&logoColor=white)](https://phishguard-detector.streamlit.app)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.9.1-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![Security Tests](https://img.shields.io/badge/Security%20Tests-9%2F9%20PASS-success?style=for-the-badge&logo=shield&logoColor=white)](tests/test_security.py)
[![Integration Tests](https://img.shields.io/badge/Integration%20Tests-10%2F10%20PASS-brightgreen?style=for-the-badge)](src/test_integration.py)

<br />

<img src="reports/screenshots/redesign/topology_graph_v35_showcase.png" alt="PhishGuard AI Hybrid Topology Showcase" width="90%" />

</div>

---

## 📋 Ringkasan Proyek

**PhishGuard AI** adalah platform pertahanan siber (*Defensive AI*) untuk mendeteksi, mengklasifikasikan, dan menganalisis URL *phishing* secara **cepat, offline, dan aman**. Berbeda dari filter *blacklist* konvensional yang tertinggal menghadapi domain baru (*zero-day gap*), sistem ini mengekstraksi **16 parameter leksikal dan struktural** langsung dari teks URL tanpa mengirim permintaan jaringan keluar (**Zero SSRF**).

Platform ini menggabungkan model ensemble **Random Forest (100 Trees)** dengan antarmuka **Streamlit** bernuansa *Cyber Intelligence Command Center* yang responsif di desktop maupun perangkat seluler (*smartphone*).

---

## ✨ Fitur Utama Platform (6 Modul Terpadu)

| Modul | Fungsi Utama |
| :--- | :--- |
| 🌐 **Intelligence Core (Topology)** | Ringkasan metrik global, graf topologi 16 dimensi fitur berbasis **HTML5 Canvas 60 FPS** (*interactive pan/zoom/node inspect*), serta komparasi model. |
| 🧪 **Threat Scanner (Single URL)** | Pemindaian satu URL secara *real-time* (< 15 ms) dengan banner vonis adaptif, probabilitas *phishing*, dan rincian nilai 16 fitur leksikal. |
| 🔍 **Batch Threat Triage (CSV)** | Pemrosesan file CSV massal (hingga **50.000 baris / 20 MB**), isolasi kolom `ClassLabel` (*Zero Data Leakage*), grafik sebaran, verifikasi *Ground Truth*, dan ekspor CSV aman. |
| 📊 **Analytics & Validation** | Inspeksi empiris **Confusion Matrix**, kurva **ROC-AUC**, peringkat **Gini Feature Importance**, dan **Heatmap Korelasi Pearson**. |
| ℹ️ **Neural Architecture** | Transparansi penuh metadata model (`model_metadata.json`), hyperparameter, partisi dataset (`100.872` sampel), dan versi pustaka. |
| 📖 **Defensive Protocol (Guide)** | Panduan operasional SOC terkait *trade-off* False Positive vs False Negative serta batasan metodologis sistem. |

---

## 🏗️ Arsitektur & Alur Pemrosesan

```mermaid
flowchart LR
    A["Input: Single URL / CSV Batch"] --> B["Security & Schema Guard<br/>(Max 50K rows / 20MB, CWE-22)"]
    B --> C["Lexical Extractor<br/>(16 Fitur, Zero SSRF)"]
    C --> D["Data Sanitization<br/>(Drop ClassLabel & URL,<br/>Median & Inf Handling)"]
    D --> E["Random Forest<br/>(100 Trees, max_depth=20)"]
    E --> F["Verdict & Risk Score<br/>(Explainable 16-Feature Breakdown)"]
    F --> G["Safe CSV Export<br/>(CWE-1236 Sanitized)"]
```

---

## 📊 Evaluasi Kinerja Model (20.175 Data Uji Independen)

Dataset bersih berjumlah **100.872 sampel unik** (`63.492` Legitimate / `37.380` Phishing) dipartisi secara *Stratified 80:20* (`random_state=42`) menjadi **80.697 data latih** dan **20.175 data uji** (`12.699` Legitimate / `7.476` Phishing).

| Metrik Evaluasi | Decision Tree *(Baseline)* | Random Forest *(Champion)* | Keunggulan Random Forest |
| :--- | :---: | :---: | :--- |
| **Accuracy** | 99,9306% | **99,9356%** | Klasifikasi keseluruhan lebih tinggi |
| **Precision** | 99,9064% | **99,9866%** | Hampir 100% vonis *phishing* tepat sasaran |
| **Recall** | **99,9064%** | 99,8395% | Menangkap 7.464 dari 7.476 ancaman |
| **F1-Score** | 99,9064% | **99,9130%** | Keseimbangan harmonik terbaik |
| **ROC-AUC** | 0,999585 | **0,999995** | Daya pisah kelas nyaris sempurna |
| **False Positive (FP)** | 7 kasus | **1 kasus (0,0079%)** | **7x lebih rendah** — menekan salah blokir situs sah |
| **False Negative (FN)** | **7 kasus** | 12 kasus (0,16%) | Tingkat kelolosan sangat rendah |

### Kontributor Fitur Teratas (Gini Importance)
1. `path_length` — **38,79%**
2. `token_count` — **15,06%**
3. `https_flag` — **13,40%**
4. `number_of_digits` — **10,81%**
5. `percentage_numeric_chars` — **9,56%**

---

## 🔐 Postur Keamanan & Pengujian (*Security Hardening*)

Seluruh kontrol keamanan dan fungsionalitas diverifikasi melalui test suite otomatis (`19/19 PASS`):

* **Zero SSRF (`tests/test_security.py`):** Ekstraksi fitur murni memakai `urllib.parse` & ekspresi reguler secara lokal — **0 pemanggilan socket/HTTP keluar** ke target URL.
* **CSV Formula Injection Mitigation (CWE-1236):** Menetralkan awalan `=`, `+`, `-`, `@`, `\t`, dan `\r` (termasuk spasi tersembunyi) pada ekspor CSV hasil deteksi.
* **Path Traversal Protection (CWE-22):** Resolusi path artefak model terkunci via `os.path.realpath` dan validasi `os.path.commonpath`.
* **Anti-DoS / Resource Exhaustion:** Pembatasan unggahan CSV maksimal `20 MB` (`.streamlit/config.toml`), `50.000 baris`, dan panjang string URL `2.048` karakter.
* **Zero Data Leakage (`src/test_integration.py`):** Kolom `ClassLabel` dan identifier `URL` dipisahkan secara ketat dari matriks fitur input `X` sebelum inferensi model.
* **XSRF & CORS Protection:** Diaktifkan penuh pada konfigurasi server Streamlit.

---

## 🧬 Spesifikasi 16 Fitur Leksikal & Struktural

<details>
<summary><b>Klik untuk melihat daftar lengkap 16 fitur prediktor</b></summary>

| No | Nama Fitur | Tipe | Deskripsi |
| :-: | :--- | :---: | :--- |
| 1 | `url_length` | Integer | Total panjang karakter string URL |
| 2 | `has_ip_address` | Biner | Bernilai `1` jika host berupa alamat IPv4 (mendukung port opsional) |
| 3 | `dot_count` | Integer | Jumlah karakter titik (`.`) pada URL |
| 4 | `https_flag` | Biner | Bernilai `1` jika skema menggunakan HTTPS, `0` jika HTTP |
| 5 | `url_entropy` | Float | Nilai *Shannon Entropy* untuk mengukur keacakan karakter URL |
| 6 | `token_count` | Integer | Jumlah segmen token hasil pemisahan delimiter URL |
| 7 | `subdomain_count` | Integer | Jumlah tingkatan subdomain pada host |
| 8 | `query_param_count` | Integer | Jumlah parameter query (default `1` jika kosong sesuai dataset) |
| 9 | `tld_length` | Integer | Panjang karakter Top-Level Domain (TLD) |
| 10 | `path_length` | Integer | Panjang karakter direktori path pada URL |
| 11 | `has_hyphen_in_domain` | Biner | Bernilai `1` jika terdapat tanda hubung (`-`) pada domain |
| 12 | `number_of_digits` | Integer | Jumlah karakter angka numerik (`0-9`) dalam URL |
| 13 | `tld_popularity` | Biner | Bernilai `1` jika TLD termasuk `.com`, `.org`, `.net`, `.edu`, `.gov`, `.mil`, `.int` |
| 14 | `suspicious_file_extension` | Biner | Bernilai `1` jika path berakhiran ekstensi berisiko (`.exe`, `.zip`, `.apk`, `.php`, dll.) |
| 15 | `domain_name_length` | Integer | Panjang nama domain utama (SLD) |
| 16 | `percentage_numeric_chars` | Float | Persentase karakter numerik terhadap panjang total URL |

</details>

---

## 📁 Struktur Direktori Repositori

```text
-PHISHGUARD-AI/
├── .streamlit/
│   └── config.toml                 # Konfigurasi server, tema gelap, CORS & XSRF
├── assets/
│   └── styles.css                  # Design system Cyber Intelligence (Desktop & Mobile)
├── dataset/
│   └── processed/
│       ├── clean_url_features.csv  # 100.872 baris data bersih
│       ├── train_set.csv           # 80.697 data latih (80%)
│       └── test_set.csv            # 20.175 data uji (20%)
├── models/
│   ├── best_model.joblib           # Model produksi Random Forest
│   ├── random_forest_model.joblib  # Artefak model Random Forest (100 trees)
│   ├── decision_tree_model.joblib  # Artefak model Decision Tree baseline
│   └── model_metadata.json         # Metadata model, hyperparameter, & metrik uji
├── reports/
│   ├── figures/                    # Grafik evaluasi (ROC, Heatmap, Feature Importance)
│   ├── screenshots/                # Tangkapan layar UI aplikasi
│   ├── metrics.json                # Rekapitulasi metrik evaluasi model
│   └── model_comparison.csv        # Tabel perbandingan Random Forest vs Decision Tree
├── src/
│   ├── dashboard_utils.py          # Loader aman, sanitasi CSV, & pipeline inferensi
│   ├── network_visualization.py    # Visualisasi graf topologi HTML5 Canvas 60 FPS
│   ├── ui_components.py            # Komponen UI modular responsif
│   ├── url_feature_extractor.py    # Ekstraktor 16 fitur leksikal (Zero SSRF)
│   ├── train_model.py              # Pipeline pelatihan & 5-Fold Cross-Validation
│   ├── evaluate_model.py           # Evaluasi model & pembangkit metadata
│   └── test_integration.py         # 10 pengujian integrasi fungsional
├── tests/
│   └── test_security.py            # 9 pengujian keamanan otomatis
├── app.py                          # Entrypoint aplikasi Streamlit multi-halaman
├── requirements.txt                # Daftar dependensi Python
├── SECURITY.md                     # Kebijakan keamanan & daftar mitigasi
└── README.md
```

---

## 🚀 Instalasi & Penggunaan Lokal

### 1. Clone Repositori
```bash
git clone https://github.com/Efhanzyu/-PHISHGUARD-AI.git
cd -PHISHGUARD-AI
```

### 2. Buat Virtual Environment & Instal Dependensi
```powershell
# Windows (PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

```bash
# Linux / macOS
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Jalankan Dashboard Aplikasi
```bash
streamlit run app.py
```
Buka browser pada alamat `http://localhost:8501`, atau akses versi cloud di **[phishguard-detector.streamlit.app](https://phishguard-detector.streamlit.app)**.

### 4. Jalankan Automated Test Suite
```bash
# Functional & Integration Tests (10 Skenario)
python -m unittest src/test_integration.py -v

# Security & Hardening Tests (9 Skenario)
python -m unittest tests/test_security.py -v
```

---

## ⚠️ Batasan Metodologis

1. **Analisis Statis Berbasis URL:** PhishGuard AI menganalisis karakteristik leksikal dan sintaksis string URL secara lokal tanpa melakukan *web crawling* konten HTML/DOM, pemeriksaan sertifikat TLS, atau kueri DNS secara *live*.
2. **Evaluasi *Random Stratified Split*:** Partisi data secara acak terstratifikasi menyisakan irisan domain antara data latih dan uji (`4.681` domain *overlap*, `10.937` domain *unseen* di data uji). Pengujian lanjutan berbasis *domain-based split* disarankan untuk mengukur generalisasi ketat pada domain *zero-day*.
3. **Sifat Prediksi Probabilistik:** Skor probabilitas merupakan estimasi statistik model Machine Learning sebagai alat bantu triase keamanan, bukan keputusan mutlak atas status hukum suatu situs web.

---

## 👥 Tim Pengembang

Proyek ini dikembangkan untuk Ujian Akhir Semester (UAS) Mata Kuliah **Keamanan Informasi**, Program Studi Informatika, Fakultas Teknik, **Universitas Siliwangi** (2026):

* **Rahman Riana Zulfikri** (`247006111188`)
* **Parhan** (`247006111183`)
* **Muhammad Kent Faiq Arifien** (`247006111192`)
