# Estimasi Konsentrasi PM2.5 Berbasis Parameter Meteorologi di Sulawesi Selatan

Repositori ini berisi dataset, notebook eksperimen, notebook uji sensitivitas, dan seluruh keluaran hasil penelitian untuk tugas akhir mengenai estimasi konsentrasi partikulat halus ($\text{PM}_{2.5}$) berbasis parameter meteorologi di **Sulawesi Selatan**.

Eksperimen membandingkan tiga model regresi — **Multiple Linear Regression (MLR)** sebagai baseline, **Random Forest Regression (RFR)**, dan **Linear Support Vector Regression (LinearSVR)** — pada dua skenario evaluasi: **Random Split (80:20)** dan **Leave-One-Location-Out (LOLO)** dengan validasi silang internal (*nested cross-validation* menggunakan `GroupKFold`).

---

## Ringkasan Dataset

- **Berkas:** `dataset_pm25_meteorologi_sulawesi_selatan_2024_2026.csv`
- **Jumlah observasi:** **192.768 baris** data per jam (24.096 baris per lokasi)
- **Periode waktu:** **1 Januari 2024 – 30 September 2026** (`2024-01-01T00:00` s.d. `2026-09-30T23:00`)
- **Cakupan lokasi (8 wilayah di Sulawesi Selatan):**
  `Bulukumba`, `Makale (Tana Toraja)`, `Makassar`, `Malili (Luwu Timur)`, `Masamba (Luwu Utara)`, `Parepare`, `Selayar`, dan `Watampone (Bone)`.
- **Sumber data:** Dikompilasi dari **Open-Meteo** (Air Quality API berbasis Copernicus Atmosphere Monitoring Service/CAMS dan Weather API).

### Struktur Kolom Dataset

| Kolom | Tipe / Satuan | Peran dalam Eksperimen |
| --- | --- | --- |
| `time` | Datetime (per jam) | Indeks waktu & audit kontinuitas |
| `lokasi` | Kategorikal (8 lokasi) | Grup spasial untuk evaluasi LOLO & `GroupKFold` |
| `pm2_5_ug_m3` | Numerik (µg/m³) | Variabel target ($\text{PM}_{2.5}$) |
| `temperature_2m_c` | Numerik (°C) | Fitur meteorologi (suhu udara pada ketinggian 2 m) |
| `relative_humidity_2m_pct` | Numerik (%) | Fitur meteorologi (kelembapan relatif pada 2 m) |
| `precipitation_mm` | Numerik (mm) | Fitur meteorologi (curah hujan) |
| `wind_speed_10m_kmh` | Numerik (km/jam) | Fitur meteorologi (kecepatan angin pada 10 m) |
| `wind_direction_10m_deg` | Numerik (derajat, 0–360) | Ditransformasi menjadi fitur siklikal `wind_sin` dan `wind_cos` |

Setelah transformasi arah angin ($\theta$ dalam radian) menjadi `wind_sin` dan `wind_cos`, model menggunakan **6 fitur prediktor**: `temperature_2m_c`, `relative_humidity_2m_pct`, `precipitation_mm`, `wind_speed_10m_kmh`, `wind_sin`, dan `wind_cos`.

---

## Struktur Repositori

```text
.
├── dataset_pm25_meteorologi_sulawesi_selatan_2024_2026.csv
├── EKSPERIMEN DAMING.ipynb       # Notebook utama: audit, EDA, preprocessing, tuning, evaluasi, PFI, Wilcoxon
├── EVALUASI HASIL.ipynb          # Notebook pendukung: uji sensitivitas prediksi & diagnostik input manual
├── output_eksperimen/            # Seluruh tabel audit, evaluasi, tuning, PFI, Wilcoxon, dan grafik EDA/hasil
├── output_evaluasi/              # Hasil uji sensitivitas input meteorologi manual & sampel acak data uji
├── hasil_eksperimen_pm25/        # Ringkasan tabel CSV utama hasil eksperimen
├── hasil_eksperimen_pm25.zip     # Arsip ZIP dari folder hasil_eksperimen_pm25/
├── requirements.txt              # Daftar pustaka utama Python
├── LICENSE                       # Ketentuan lisensi akademik/edukasi & atribusi Open-Meteo/CAMS
├── .gitignore                    # Pengecualian virtual environment dan berkas cache
└── README.md
```

> Folder `.venv/` tidak disertakan dalam repositori. Buat *virtual environment* baru secara lokal saat hendak menjalankan ulang notebook. Seluruh keluaran pada `output_eksperimen/`, `output_evaluasi/`, dan `hasil_eksperimen_pm25/` telah tersedia langsung di repositori sebagai bukti hasil eksperimen.

---

## Metodologi dan Konfigurasi Eksperimen

1. **Audit Data & EDA:** Memeriksa kelengkapan kolom, tipe data, nilai hilang (*missing values*), duplikasi waktu-lokasi, interval waktu, statistik deskriptif per lokasi, korelasi antarvariabel, serta identifikasi kandidat *outlier* menggunakan metode IQR (kandidat *outlier* dicatat untuk analisis dan **tidak** dihapus otomatis).
2. **Preprocessing:** Mengubah `wind_direction_10m_deg` menjadi `wind_sin` dan `wind_cos`. Standardisasi fitur (`StandardScaler`) diterapkan di dalam `Pipeline` untuk **MLR** dan **LinearSVR** agar tidak terjadi kebocoran data (*data leakage*).
3. **Skenario Validasi:**
   - **Random Split (80:20):** Pembagian acak dengan `RANDOM_STATE = 42` dan `TEST_SIZE = 0.20`.
   - **Leave-One-Location-Out (LOLO):** Validasi silang spasial 8 *fold*; setiap lokasi diuji oleh model yang dilatih hanya menggunakan 7 lokasi lainnya.
4. **Tuning Hiperparameter Internal (*Nested CV*):** Menggunakan `GridSearchCV` dengan `GroupKFold(n_splits=4)` berdasarkan `lokasi` dan metrik optimasi `neg_mean_absolute_error`:
   - **RFR:** `n_estimators` $\in \{200, 300\}$, `max_depth` $\in \{\text{None}, 20\}$, `min_samples_leaf` $\in \{1, 2\}$ (`random_state=42`).
   - **LinearSVR:** `C` $\in \{0.1, 1.0, 10.0\}$, `epsilon` $\in \{0.0, 0.1, 0.2\}$ (`max_iter=20000`, `random_state=42`).
5. **Evaluasi & Uji Statistik:**
   - Metrik performa: **MAE**, **RMSE**, dan **$R^2$**, serta analisis bias per lokasi pada skenario LOLO.
   - **Permutation Feature Importance (PFI):** Dihitung pada skenario LOLO untuk RFR dan LinearSVR dengan `N_PERMUTASI = 5` (komponen `wind_sin` dan `wind_cos` dipermutasi bersama sebagai satu parameter *Arah angin*).
   - **Uji Wilcoxon Signed-Rank (*Exact Permutation*) + Koreksi Holm:** Menguji signifikansi perbedaan performa antarpasangan model di 8 lokasi uji LOLO pada tingkat signifikansi $\alpha = 0{,}05$.

---

## Ringkasan Hasil Utama

### 1. Skenario Random Split (80:20)

| Model | MAE (µg/m³) | RMSE (µg/m³) | $R^2$ |
| --- | ---: | ---: | ---: |
| **RFR** | **4,793** | **7,397** | **0,177** |
| **LinearSVR** | 4,871 | 8,234 | -0,020 |
| **MLR** | 5,240 | 7,958 | 0,048 |

### 2. Skenario Leave-One-Location-Out (LOLO, 8 Lokasi)

| Model | MAE (Mean ± SD) | RMSE (Mean ± SD) | $R^2$ (Mean ± SD) |
| --- | ---: | ---: | ---: |
| **LinearSVR** | **5,240 ± 2,883** | **7,539 ± 4,529** | **-0,244 ± 0,355** |
| **MLR** | 5,889 ± 2,345 | 7,958 ± 3,852 | -0,602 ± 0,767 |
| **RFR** | 6,197 ± 2,092 | 8,611 ± 3,375 | -1,058 ± 1,146 |

- **Uji Wilcoxon Signed-Rank (Koreksi Holm):** Tidak ditemukan perbedaan signifikan secara statistik di antara ketiga model pada metrik MAE, RMSE, maupun $R^2$ setelah koreksi Holm ($p_{\text{Holm}} \ge 0{,}352$ untuk seluruh pasangan).
- **Permutation Feature Importance (LOLO):** Parameter **Suhu udara** memberikan kontribusi kenaikan MAE rata-rata terbesar pada **LinearSVR** ($0{,}365\ \mu\text{g/m}^3$) maupun **RFR** ($0{,}301\ \mu\text{g/m}^3$).

Detail lengkap per lokasi, konfigurasi hiperparameter terbaik, dan seluruh grafik tersedia di `output_eksperimen/`.

---

## Lingkungan Perangkat Lunak

Versi paket pada *virtual environment* saat eksperimen dijalankan:

- **Python:** 3.13.17
- **NumPy:** 2.5.5
- **pandas:** 3.1.1
- **scikit-learn:** 1.9.1
- **SciPy:** 1.18.1
- **Matplotlib:** 3.11.2
- **ipykernel:** 7.4.0
- **JupyterLab** (tersedia di `requirements.txt`)

**Persyaratan sistem:** Python 3.13.x, `pip`, JupyterLab/Jupyter Notebook, serta RAM yang memadai untuk memproses 192.768 baris data pada pelatihan Random Forest dan validasi LOLO.

---

## Cara Instalasi dan Menjalankan Ulang

### 1. Clone repositori

```bash
git clone https://github.com/IkzanMusyawir/Eksperimen-Data-Mining-PM2.5.git
cd Eksperimen-Data-Mining-PM2.5
```

### 2. Buat dan aktifkan virtual environment

**Windows PowerShell:**

```powershell
py -3.13 -m venv .venv
.venv\Scripts\Activate.ps1
```

**Windows Command Prompt:**

```bat
py -3.13 -m venv .venv
.venv\Scripts\activate.bat
```

**macOS / Linux:**

```bash
python3.13 -m venv .venv
source .venv/bin/activate
```

### 3. Pasang dependensi

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Jalankan JupyterLab dan eksekusi notebook

```bash
jupyter lab
```

Jalankan notebook secara berurutan dari direktori utama repositori agar seluruh *path* relatif terbaca dengan benar:

1. **`EKSPERIMEN DAMING.ipynb`** — Jalankan semua sel dari atas ke bawah (**Run All**). Menghasilkan seluruh tabel dan grafik di `output_eksperimen/`, serta ringkasan di `hasil_eksperimen_pm25/` dan `hasil_eksperimen_pm25.zip`.
2. **`EVALUASI HASIL.ipynb`** — Jalankan setelah Notebook 1 (atau menggunakan konfigurasi hasil tuning dari `output_eksperimen/`). Digunakan untuk uji sensitivitas input meteorologi manual, diagnostik kondisi cuaca identik antar-model, dan verifikasi pada sampel acak data uji. Hasil disimpan ke `output_evaluasi/`.

> **Catatan:** Uji input manual pada `EVALUASI HASIL.ipynb` bersifat diagnostik/sensitivitas dan tidak menggantikan metrik evaluasi utama pada `EKSPERIMEN DAMING.ipynb`. Menjalankan ulang notebook akan memperbarui berkas keluaran dengan nama yang sama.

---

## Sitasi

Apabila kode, notebook, atau hasil eksperimen dalam repositori ini digunakan dalam penelitian, tugas akhir, atau publikasi ilmiah, cantumkan sitasi repositori ini beserta sumber dataset aslinya:

**Format Referensi (APA):**

> Musyawir, I. (2026). *Estimasi Konsentrasi PM2.5 Berbasis Parameter Meteorologi di Sulawesi Selatan* [Perangkat lunak dan eksperimen data mining]. GitHub. https://github.com/IkzanMusyawir/Eksperimen-Data-Mining-PM2.5

**Format BibTeX:**

```bibtex
@misc{musyawir2026pm25sulsel,
  author       = {Ikzan Musyawir},
  title        = {Estimasi Konsentrasi PM2.5 Berbasis Parameter Meteorologi di Sulawesi Selatan},
  year         = {2026},
  howpublished = {\url{https://github.com/IkzanMusyawir/Eksperimen-Data-Mining-PM2.5}},
  note         = {Repositori eksperimen data mining (MLR, RFR, LinearSVR) dengan evaluasi Random Split dan LOLO}
}
```

**Sitasi / Atribusi Sumber Data Asli:**

> Data meteorologi dan kualitas udara ($\text{PM}_{2.5}$) diperoleh melalui Open-Meteo API (<https://open-meteo.com/>) yang mengintegrasikan informasi dari *Copernicus Atmosphere Monitoring Service* (CAMS) di bawah lisensi CC BY 4.0.

---

## Lisensi

- **Kode Sumber, Notebook, dan Dokumentasi:** Dilisensikan untuk **penggunaan akademik, penelitian ilmiah, dan edukasi (non-komersial)** dengan kewajiban mencantumkan atribusi kepada penulis. Penggunaan untuk tujuan komersial memerlukan izin tertulis dari pemilik repositori. Ketentuan lengkap tercantum pada berkas [LICENSE](LICENSE).
- **Dataset (`dataset_pm25_meteorologi_sulawesi_selatan_2024_2026.csv`):** Data berasal dari **Open-Meteo** dan **Copernicus Atmosphere Monitoring Service (CAMS)** yang tunduk pada lisensi **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Penggunaan ulang atau distribusi ulang dataset wajib menyertakan atribusi kepada Open-Meteo serta pernyataan resmi CAMS/ECMWF sebagaimana tertulis pada berkas [LICENSE](LICENSE).
