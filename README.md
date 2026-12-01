# UAS Pemrograman - Analisis Kinerja Ruas Jalan Perkotaan & Level of Service (PKJI 2023)

## Identitas

- **Nama:** Gusti Gumara Surya Alam
- **NIM:** D1011221102
- **Prodi:** Teknik Sipil, Universitas Tanjungpura
- **Repo:** [Gusti-Gumara-Surya-Alam-UAS-Pemrog-D1011221102](https://github.com/GustiGumara/Gusti-Gumara-Surya-Alam-UAS-Pemrog-D1011221102)

## Ringkasan Proyek
Kasus ini menganalisis kinerja operasional dan tingkat pelayanan ruas jalan perkotaan berdasarkan data pencacahan volume lalu lintas survei 12 jam (sepeda motor MC, kendaraan ringan LV, dan kendaraan berat HV). Mahasiswa mengonversi volume kendaraan ke satuan mobil penumpang (smp/jam) berdasarkan Pedoman Kapasitas Jalan Indonesia (PKJI 2023), menghitung kapasitas riil (C) dengan faktor penyesuaian geometri dan hambatan samping, lalu mengevaluasi Derajat Kejenuhan (DS), kecepatan arus bebas (VB), serta menetapkan klasifikasi Tingkat Pelayanan (Level of Service / LOS A s.d. F) per jam pengamatan.
## Struktur Repository

- `data/` — berisi data sondir mentah dan data hasil pengolahan.
- `notebooks/` — berisi notebook analisis pengolahan data sondir.
- `output/` — berisi grafik profil sondir hasil visualisasi.

## Cara Menjalankan

1. Pastikan Python dan Jupyter Notebook telah tersedia.
2. Instal pustaka yang diperlukan:
   ```bash
   pip install pandas numpy matplotlib
   ```
3. Jalankan notebook:
   ```bash
   jupyter notebook notebooks/analisis_kinerja_jalan_D1011221102.ipynb
   ```
