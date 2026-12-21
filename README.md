# Prediksi Saham BBCA: Persiapan Data dan Feature Engineering

Tahap persiapan data untuk memprediksi harga saham Bank Central Asia (`BBCA.JK`): mengambil data harian dari Yahoo Finance, membersihkannya, lalu membuat fitur indikator teknikal. **Model prediksi belum dibuat**; repositori ini baru mencakup dua tahap pertama.

## Isi

| File | Fungsi |
| --- | --- |
| `Scrap_data_saham.ipynb` | Mengunduh harga harian BBCA.JK dengan `yfinance` (permintaan sampai 30 Okt 2025), merapikan kolom dan urutan tanggal |
| `BBCA_cleaned.csv` | Hasil pembersihan: `Date, Close, High, Low, Open, Volume` (5.280 baris, 8 Jun 2004 sampai 29 Okt 2025) |
| `feature_engineering.ipynb` | Membuat fitur dari harga penutupan dan menggabungkannya dengan kolom harga lain |
| `main_data.csv` | Dataset akhir fitur (5.231 baris) |

## Fitur yang dibuat

- `MA_10` dan `MA_50`: rata-rata bergerak sederhana 10 dan 50 hari.
- `RSI`: Relative Strength Index periode 14 (rata-rata eksponensial).
- `Day_0` sampai `Day_4`: one-hot hari dalam pekan (Senin sampai Jumat).
- Kolom harga asli: `Close`, `High`, `Low`, `Open`, `Volume`.

Baris awal yang belum punya nilai indikator dibuang.

## Cara menjalankan

```bash
pip install -r requirements.txt
```

Jalankan `Scrap_data_saham.ipynb` untuk mengunduh ulang data, lalu `feature_engineering.ipynb`. Notebook kedua membaca `BBCA_cleaned.csv` langsung dari GitHub, jadi ubah URL-nya ke file lokal bila perlu.

## Catatan data

- Harga lama berupa angka desimal karena `yfinance` mengembalikan harga yang sudah disesuaikan (adjusted) untuk aksi korporasi, bukan harga transaksi mentah.
- Ada hari dengan `Volume` 0 dan harga yang sama dengan hari sebelumnya, perlu ditinjau sebelum dipakai untuk pelatihan.

## Langkah berikutnya

Membagi data berdasarkan waktu (bukan acak), melatih model baseline, dan mengevaluasinya dengan metrik error harga dan akurasi arah.

Proyek ini untuk pembelajaran, bukan saran investasi.
