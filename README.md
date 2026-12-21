# Prediksi IPK Kelulusan

Aplikasi Streamlit untuk memprediksi IPK akhir mahasiswa dari IP semester 1 sampai 3
menggunakan pipeline StandardScaler + LinearRegression (scikit-learn 1.6.1).

## Menjalankan secara lokal

```
pip install -r requirements.txt
streamlit run ipk_app.py
```

## Struktur

- `ipk_app.py` : kode aplikasi
- `model_ipk_pipeline.pkl` : model pipeline hasil serialisasi (joblib)
- `requirements.txt` : dependensi
