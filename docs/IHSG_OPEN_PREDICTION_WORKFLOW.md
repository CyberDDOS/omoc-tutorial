# IHSG Opening Prediction Workflow (LuckyCat)

## Objective
Memprediksi opening IHSG sesi berikutnya secara **probabilistik** dan **explainable**, dengan menggabungkan korelasi teknikal, breadth, flow, berita, geopolitik, dan volatilitas.

## Inputs
1. `performance/market_regime.json`
   - `ihsg.change_pct`, `ihsg.range_pct`
   - `breadth.adv_ratio`
   - `index_summary.positive_ratio`
   - `foreign.foreign_net_pct_of_volume`
   - `market_pulse.score`
2. `performance/news_advanced_latest.json`
   - `ihsg_drivers.sentiment_score`
   - `geopolitical_risk.score`
3. IndoPremier IHSG OHLCV (rolling 180 hari)

## Mathematical Layer

### 1) Feature Normalization
- `prev_close_change` → z-score terhadap distribusi return 30 bar.
- `day_range_pct` → z-score terhadap distribusi range (volatility context).
- `breadth_imbalance = adv_ratio - 0.5`
- `index_breadth = positive_ratio - 0.5`
- `foreign_flow = foreign_net_pct_of_volume / 2`
- `news_sentiment = ihsg_sentiment * 6`
- `market_pulse = pulse_score / 25`
- `geo_risk = geo_score / 8`

Semua fitur di-clamp agar robust terhadap outlier.

### 2) Logistic Direction Model
`P(open_up) = sigmoid(logit)`

`logit = b0 + Σ(w_i * feature_i) - w_vol * |volatility_z|`

Weight disimpan di `configs/ihsg_open_model.json` agar mudah tuning.

### 3) Gap Magnitude Model
Estimasi gap opening signed (%) dengan kombinasi:
- signed bias dari probabilitas arah
- referensi volatilitas rolling
- pulse adjustment
- news adjustment

### 4) Scenario Classification
Berdasarkan `predicted_gap_pct`:
- `GAP_UP_STRONG`
- `GAP_UP`
- `FLAT_OPEN`
- `GAP_DOWN`
- `GAP_DOWN_SHARP`

### 4b) Geopolitical Override (Automatic Downgrade)
Jika kondisi geopolitik ekstrem terpenuhi (config-driven):
- level geopolitik minimum (`HIGH`)
- score geopolitik minimum
- keyword shock energi/konflik (mis. Hormuz, Iran, Israel, war)

Maka model otomatis:
- menurunkan `prob_up_open`
- menggeser `predicted_gap_pct` ke sisi negatif
- memaksa skenario minimum downside (`GAP_DOWN`)
- menurunkan confidence

Semua jejak override tersimpan di field `explain.geopolitical_override`.

### 5) Confidence Model
`confidence = base + f(|logit|) + data_completeness`

Output label:
- HIGH
- MEDIUM
- LOW

## Outputs
1. Latest prediction
   - `performance/reports/ihsg_open_prediction_latest.json`
   - `performance/reports/ihsg_open_prediction_latest.txt`
2. History + settlement
   - `performance/reports/ihsg_open_prediction_history.json`
   - Menyimpan prediksi, lalu auto-settle saat data open aktual tersedia.

## Settlement & Evaluation
Setiap run:
1. Cari record prediksi yang target date-nya sudah punya data open aktual.
2. Hitung:
   - `actual_gap_pct`
   - `actual_direction`
   - `hit_direction`
   - `abs_error_gap_pct`
3. Update statistik:
   - sample count
   - hit rate direction
   - MAE gap

## Integration
- Intraday pipeline: `scripts/intraday_pipeline.sh`
- Daily close pipeline: `scripts/daily_close_pipeline.sh`
- Notification summary menampilkan `IHSG Next Open Forecast`
- Zero-miss check mewajibkan artefak prediksi tersedia.

## Governance
- Model param bersifat **config-driven** (`configs/ihsg_open_model.json`).
- Tuning mingguan disarankan kecil (incremental), jangan agresif.
- Gunakan evaluasi 1 minggu sebagai preliminary, 2–4 minggu untuk keputusan final.
