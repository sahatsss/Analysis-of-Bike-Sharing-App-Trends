# Bike Sharing Trends Analysis

Analisis data eksploratif pada Bike Sharing Dataset untuk melihat pengaruh musim, cuaca, dan jam terhadap jumlah penyewaan sepeda. Hasil analisis disajikan dalam dashboard Streamlit.

## Pertanyaan

1. Bagaimana musim dan kondisi cuaca memengaruhi jumlah pengguna?
2. Bagaimana pola penyewaan sepeda berdasarkan jam?

## Temuan

- Cuaca cerah menyumbang sekitar 2 juta penyewaan, cuaca mendung atau gerimis sekitar 996 ribu, dan cuaca buruk hanya sekitar 37 ribu.
- Musim gugur adalah musim dengan penyewaan tertinggi (sekitar 1 juta), disusul musim panas (sekitar 900 ribu). Musim semi adalah yang terendah.
- Penyewaan per jam memiliki jam sibuk dan jam sepi yang jelas. Rinciannya ada di notebook dan dashboard.

## Struktur

```
.
├── bike_sharing_analysis.ipynb
├── Data/
│   ├── day.csv
│   └── hour.csv
├── dashboard/
│   ├── dashboard.py
│   ├── day.csv
│   └── hour.csv
└── requirements.txt
```

## Menjalankan

```bash
conda create --name main-ds python=3.9
conda activate main-ds
pip install -r requirements.txt
```

Menjalankan dashboard:

```bash
cd dashboard
streamlit run dashboard.py
```
