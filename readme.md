# Pertemuan 9 — Transformasi Data: Kategori, Tanggal, Teks, dan Fitur Turunan
**BIFP-243 Akuisisi dan Manajemen Data · Program Studi Informatika INSTIKI**  
**Dosen:** Dr. I Gede Totok Suryawan, S.Kom., M.T. · `@igets.suryawan`

Repositori ini berisi alur kerja transformasi data (*Data Transformation*) untuk dataset fiktif **Event Budaya Bali** yang memuat tahapan normalisasi kategori, *parsing* tanggal campuran, pembersihan teks ulasan, pembuatan fitur turunan (*derived features*), transformasi bentuk data (*reshape wide ↔ long*), hingga penskalaan numerik (*scaling*).

**nama**: kadek satya giri sardhula
**NIM**: 2501010088
**Kelas**: E

---

## Struktur Folder Proyek
Mengikuti prinsip standar **Cookiecutter Data Science** untuk memastikan reproduksibilitas alur kerja:

```text
Pertemuan09_Transformasi_Event_Budaya/
│
├── data/
│   ├── raw/                  # Data mentah (read-only, tidak disentuh)
│   ├── interim/              # Data bersih hasil cleaning (event_budaya_bersih.csv)
│   └── processed/            # Data hasil transformasi siap analisis (.csv, .parquet)
│
├── docs/                     # Dokumentasi, metadata, mapping kategori (JSON), parameter scaler
│   ├── mapping_tiket.json
│   ├── mapping_asal_event.json
│   ├── scaler_params.json
│   └── catatan_transformasi.json
│
├── reports/
│   └── figures/              # Grafik visualisasi hasil analisis (cth: tren_penjualan_tiket.png)
│
├── notebooks/                # Berkas Jupyter Notebook (.ipynb)
│   └── 09_transformasi_data_event_budaya.ipynb
│
├── jalankan_transformasi.py  # Skrip otomatisasi Python
│   └── README.md             # Dokumentasi utama proyek
```

---

## Alur Tahapan Transformasi Data
1. **Normalisasi Kategori:** Menggunakan *mapping* eksplisit berbasis kamus (`dict`) untuk menyeragamkan variasi ejaan pada kolom `jenis_tiket` dan `asal_pengunjung`, lalu dikonversi ke tipe data `category` untuk efisiensi memori.
2. **Parsing Tanggal:** Mengonversi kolom tanggal dengan format campuran (`YYYY-MM-DD` dan `DD/MM/YYYY`) secara aman serta mengekstrak komponen waktu (tahun, bulan, hari, kuartal, minggu ke-, akhir pekan, dan musim liburan *high season*).
3. **Normalisasi Teks:** Melakukan *case folding*, pembersihan tanda baca/simbol, penghapusan kata depan umum (*stopwords* Bahasa Indonesia), serta menghitung jumlah kata pada kolom komentar.
4. **Fitur Turunan (*Derived Features*):** Menambahkan 6 fitur baru meliputi `total_pendapatan`, `kategori_durasi` (binning), `pendapatan_per_menit` (rasio), `event_populer` (kondisional), `akhir_pekan`, dan `high_season`.
5. **Reshape (Wide ↔ Long):** Melakukan konversi format data menggunakan `pivot_table` dan `melt` untuk menyesuaikan kebutuhan pelaporan ringkas maupun pemodelan statistik.
6. **Scaling Numerik & Pencegahan *Data Leakage*:** Menerapkan metode *Min-Max Scaling* dan *Z-Score Standardization*. Parameter statistik disimpan secara terpisah ke dalam direktori `docs/scaler_params.json`.
7. **Audit & Etika:** Melakukan pemeriksaan tingkat kerahasiaan data menggunakan *k-anonymity* serta mendokumentasikan metadata proses ke dalam format JSON.

---

## Cara Menjalankan Proyek
1. Pastikan pustaka pendukung (`pandas`, `numpy`, `matplotlib`) telah terpasang di lingkungan Python Anda.
2. Letakkan file dataset mentah di dalam folder **`data/interim/event_budaya_bersih.csv`**.
3. Jalankan skrip otomatisasi melalui terminal:
   ```bash
   python jalankan_transformasi.py
   ```
   Atau buka file Jupyter Notebook pada folder `notebooks/` menggunakan Google Colab / Jupyter Lab.
