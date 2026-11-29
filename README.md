# Estimasi PM2.5 Berbasis Parameter Meteorologi di Sulawesi Selatan

Repositori ini berisi notebook dan dataset untuk mereproduksi eksperimen estimasi konsentrasi PM2.5 menggunakan **Multiple Linear Regression (MLR)** sebagai baseline, **Random Forest Regression (RFR)**, dan **Linear Support Vector Regression (LinearSVR)**. Evaluasi dilakukan dengan skenario **Random Split** dan **Leave-One-Location-Out (LOLO)**.

## Isi repositori

```text
.
├── dataset_pm25_meteorologi_sulawesi_selatan_2024_2026.csv
├── EKSPERIMEN DAMING.ipynb
├── EVALUASI HASIL.ipynb
├── output_eksperimen/
│   ├── tabel hasil evaluasi, tuning, audit, PFI, dan uji Wilcoxon
│   └── grafik EDA dan hasil eksperimen
├── output_evaluasi/
│   └── hasil uji sensitivitas/input meteorologi manual
├── README.md
├── requirements.txt
└── .gitignore
```

> Folder `.venv` lokal tidak disertakan. Jangan mengunggah virtual environment ke GitHub; setiap pengguna sebaiknya membuat environment sendiri.

## Lingkungan perangkat lunak

Versi yang tercatat pada virtual environment yang digunakan saat eksperimen:

- **Python:** 3.13.17
- **NumPy:** 2.5.5
- **pandas:** 3.1.1
- **scikit-learn:** 1.9.1
- **SciPy:** 1.18.1
- **Matplotlib:** 3.11.2
- **IPython:** 9.19.1
- **ipykernel:** 7.4.0

Versi paket utama tersebut dicantumkan agar lingkungan dapat direkonstruksi. `requirements.txt` memuat dependensi yang dibutuhkan notebook, bukan salinan seluruh paket yang kebetulan terpasang pada komputer penulis.

## Persyaratan

- Python 3.13.x (versi yang digunakan: 3.13.17).
- pip.
- JupyterLab atau Jupyter Notebook.
- RAM yang memadai. Dataset berisi sekitar 192 ribu baris; pelatihan Random Forest dan evaluasi LOLO dapat memerlukan waktu dan memori cukup besar.

## Instalasi

### 1. Clone repositori

```bash
git clone https://github.com/USERNAME/NAMA-REPOSITORI.git
cd NAMA-REPOSITORI
```

Ganti URL di atas dengan URL repositori GitHub yang sebenarnya.

### 2. Buat dan aktifkan virtual environment

Windows PowerShell:

```powershell
py -3.13 -m venv .venv
.venv\Scripts\Activate.ps1
```

Windows Command Prompt:

```bat
py -3.13 -m venv .venv
.venv\Scripts\activate.bat
```

macOS/Linux:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
```

### 3. Pasang dependensi

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 4. Jalankan Jupyter

```bash
jupyter lab
```

Buka notebook dari direktori utama repositori.

## Urutan menjalankan eksperimen

### Notebook 1 — `EKSPERIMEN DAMING.ipynb`

Notebook utama untuk:
1. Memuat dan memeriksa dataset.
2. Melakukan eksplorasi data dan statistik deskriptif.
3. Memeriksa kandidat outlier dengan metode IQR (kandidat tidak otomatis dihapus).
4. Membentuk fitur arah angin menggunakan transformasi sinus dan kosinus (`wind_sin` dan `wind_cos`).
5. Melatih dan mengevaluasi MLR, RFR, dan LinearSVR.
6. Menjalankan skenario Random Split dan LOLO, termasuk pencarian hiperparameter yang tercantum dalam notebook.
7. Menghitung metrik MAE, RMSE, dan R², serta analisis Permutation Feature Importance (PFI) dan uji Wilcoxon dengan koreksi Holm.
8. Menyimpan tabel dan grafik ke folder `output_eksperimen/`.

Jalankan sel secara berurutan dari atas ke bawah (**Run All**). Notebook mengharapkan dataset berada di direktori yang sama dengan notebook, sesuai konfigurasi `CSV_PATH`.

### Notebook 2 — `EVALUASI HASIL.ipynb`

Notebook pendukung untuk menguji sensitivitas prediksi berdasarkan input meteorologi manual. Notebook ini membaca dataset dan hasil eksperimen dari `output_eksperimen/`, kemudian menyimpan hasil diagnostik ke `output_evaluasi/`.

**Jalankan Notebook 1 terlebih dahulu**, karena Notebook 2 memerlukan berkas hasil eksperimen berikut:
- `output_eksperimen/hasil_model_random_split_nested.csv`
- `output_eksperimen/hasil_model_lolo_nested_per_lokasi.csv`
- Berkas konfigurasi hasil tuning/audit yang dirujuk di dalam notebook.

Notebook evaluasi ini bukan pengganti evaluasi utama pada artikel. Jika input manual tidak memiliki nilai PM2.5 aktual, notebook hanya menghasilkan prediksi dan tidak menghitung metrik akurasi.

## Konfigurasi penting

Pada notebook utama, konfigurasi yang tercantum antara lain:

- `RANDOM_STATE = 42`
- `TEST_SIZE = 0.20`
- Target: `pm2_5_ug_m3`
- Fitur meteorologi awal: suhu 2 m, kelembapan relatif 2 m, curah hujan, kecepatan angin 10 m, dan arah angin 10 m.
- Fitur model: empat fitur meteorologi numerik serta `wind_sin` dan `wind_cos`.

Untuk menjaga keterbandingan dengan hasil penelitian, jangan mengubah seed, pembagian data, preprocessing, fitur, atau hiperparameter tanpa mendokumentasikan perubahan tersebut.

## Dataset dan sumber data

Dataset yang disertakan adalah `dataset_pm25_meteorologi_sulawesi_selatan_2024_2026.csv`. Notebook mengharapkan kolom waktu, lokasi, PM2.5, dan parameter meteorologi dengan nama kolom sebagaimana didefinisikan pada bagian konfigurasi notebook.

Sebelum menggunakan ulang dataset, baca dokumentasi sumber data dan ketentuan lisensinya. Cantumkan atribusi sumber data CAMS/Open-Meteo sesuai ketentuan yang berlaku pada publikasi atau penggunaan ulang.

## Hasil keluaran

Notebook menyimpan hasil berupa CSV dan PNG pada `output_eksperimen/` dan `output_evaluasi/`. Folder hasil yang sudah ada di repositori merupakan keluaran yang disimpan pada saat eksperimen sebelumnya; menjalankan ulang notebook dapat memperbarui atau menimpa berkas dengan nama yang sama.

## Catatan reproduksibilitas

- Hasil dapat sedikit berbeda jika versi Python, scikit-learn, NumPy, perangkat keras, atau konfigurasi eksekusi berbeda.
- Notebook perlu dijalankan dari direktori utama repositori agar path relatif dataset dan folder output ditemukan.
- Jangan menganggap hasil uji input manual sebagai hasil evaluasi utama.
- Jika melakukan modifikasi, catat perubahan kode, versi paket, dan seed agar eksperimen dapat ditelusuri.

## Sitasi

Jika kode atau dataset ini digunakan dalam penelitian lain, sitasikan artikel penelitian yang menjadi dasar repositori ini dan sumber dataset aslinya. Tambahkan informasi sitasi artikel setelah metadata publikasi final tersedia.

## Lisensi

Belum ditentukan. Sebelum repositori dipublikasikan secara terbuka, pemilik repositori perlu memilih lisensi perangkat lunak dan memastikan hak distribusi dataset serta seluruh berkas hasil.
