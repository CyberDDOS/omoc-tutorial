# LuckyCat Operational Runbook

## 1) Jika monitor FAIL
1. Jalankan manual:
   - `python3 scripts/scanner_monitor.py`
2. Cek log terakhir:
   - `tail -n 120 logs/daily_close_*.log`
   - `tail -n 120 logs/intraday_*.log`
3. Jika regression fail:
   - lihat `python3 scripts/regression_check.py`
   - cek profile aktif: `cat performance/profile_runtime.json`
   - jika profile conservative, coverage benchmark bisa turun (normal)
4. Jika unit test fail:
   - `python3 scripts/unit_tests.py`
   - rollback ke commit/script stabil

## 2) Jika data stale
- Refresh realtime IDX:
  - `python3 scripts/fetch_idx_realtime.py`
- Recompute regime:
  - `python3 scripts/market_regime.py`
- Re-run scanner:
  - `python3 scripts/scanner_v3_idx.py`

## 3) Jika pipeline cron miss
- Run manual intraday:
  - `./scripts/intraday_pipeline.sh`
- Run manual close:
  - `./scripts/daily_close_pipeline.sh`
- Verifikasi crontab:
  - `crontab -l`

## 4) Jika performa memburuk
1. Cek report:
   - `performance/reports/daily_report_*.md`
   - `performance/reports/walkforward_latest.json`
2. Lihat metrik utama:
   - TP/SL ratio
   - WinRate
   - ExpectancyR
   - Profit Factor
3. Bandingkan per regime:
   - RISK_ON / NEUTRAL / RISK_OFF
4. Turunkan profile ke conservative sementara

## 5) Rule tuning checklist
- Simpan perubahan di `scanner_config.json`
- Jalankan:
  - `python3 scripts/scanner_v3_idx.py`
  - `python3 scripts/regression_check.py`
  - `python3 scripts/unit_tests.py`
  - `python3 scripts/scanner_monitor.py`
- Update `docs/CHANGELOG.md`

## 6) Incident documentation
- Tambahkan kejadian ke `logs/incidents/INCIDENTS.md`:
  - symptom
  - root cause
  - mitigation
  - preventive action
