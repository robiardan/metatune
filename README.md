# Tuning Metaheuristik untuk Peramalan Volatilitas: Rata-rata Setelan Terbaik dari Beberapa Pencarian

Kode dan data untuk eksperimen tuning hyperparameter LSTM/GRU dengan metaheuristik (PSO, DE, GA, GWO, WOA) untuk meramalkan log volatilitas realisasi 5 hari ke depan pada 9 aset keuangan.

Tiga cara memakai hasil pencarian dibandingkan pada budget yang sama (budget = jumlah pelatihan model selama pencarian):

| Cara | Keterangan |
|---|---|
| Satu pemenang | 1 optimizer, setelan dengan skor validasi terbaik |
| Rata-rata 5 terbaik | 1 optimizer, rata-rata ramalan dari 5 setelan terbaik |
| Metode usulan | 1 optimizer dijalankan 5 kali dengan seed berbeda (budget dibagi 5), rata-rata ramalan dari 5 setelan terbaik tiap pencarian |

## Isi repositori

| File | Isi |
|---|---|
| `01_budget_40_120.ipynb` | Variasi budget (40, 120), gabungan beberapa optimizer, kontrol multi-start, stabilitas antar seed |
| `02_budget_240_konvergensi.ipynb` | Budget 240 dan kurva konvergensi pencarian |
| `03_ablasi_validasi_ukuran_ensemble.ipynb` | Ablasi: pemecahan pencarian, periode validasi berbeda vs sama, ukuran ensemble |
| `04_pembanding_gru_var.ipynb` | Pembanding HAR-RV dan GARCH(1,1), model GRU, backtest Value at Risk, uji Ljung-Box |
| `data/data_keuangan.xlsx` | Harga penutupan harian 9 aset, satu sheet per aset |
| `results/` | Hasil dalam bentuk CSV |

## Data

Sembilan aset: IHSG, S&P 500, Bitcoin, emas, minyak Brent, TLT, USD/IDR, EUR/USD, dan VIX. Data harian 2010 sampai Oktober 2026 (kolom `Date` dan `Close`). Sumber data: _(lengkapi)_.

Pembagian data berurutan waktu, dengan jeda 5 hari antar bagian:
- Notebook 01–02: train 60% | validasi 15% | validasi cadangan 10% (tidak dipakai) | test 15%
- Notebook 03–04: train 60% | validasi 25% | test 15%

## Cara menjalankan

1. Pasang paket: `pip install -r requirements.txt` (atau jalankan bagian 0 di tiap notebook). GPU opsional.
2. Jalankan notebook dari folder utama repositori ini, dengan urutan:
   - **01 lalu 02.** Keduanya memakai cache `cache/` yang sama.
   - **03 lalu 04.** Notebook 04 memakai cache LSTM `cache_mw/` dari notebook 03, sehingga hasil LSTM tidak perlu dilatih ulang dan identik dengan notebook 03.
3. Setiap notebook menampilkan estimasi waktu sebelum eksperimen dimulai. Kalau proses terhenti, jalankan ulang; job yang sudah selesai dilewati.
4. Untuk uji cepat (2 aset, 1 seed, budget kecil), ubah `PILOT = False` menjadi `PILOT = True` di bagian Jalankan eksperimen.

## Reprodusibilitas

- Lima pengulangan (seed 0–4) untuk setiap aset.
- Seed pelatihan tiap setelan diturunkan dari setelan itu sendiri, jadi setelan yang sama selalu menghasilkan model yang sama, dalam pencarian mana pun.
- Pelatihan di GPU dapat memberi selisih angka yang sangat kecil antar perangkat.
- Folder cache tidak disertakan karena ukurannya besar. Cache dibuat ulang saat notebook dijalankan.
