# LuckyCat Changelog

## 2026-02-28
- Added daily performance tracker with TP/SL evaluation (`scripts/performance_tracker.py`).
- Added daily close auto pipeline (`scripts/daily_close_pipeline.sh`) + cron schedule.
- Added scanner monitoring and regression checks.
- Added scanner config externalization (`scanner_config.json`).
- Added profile presets:
  - `configs/scanner_conservative.json`
  - `configs/scanner_normal.json`
  - `configs/scanner_aggressive.json`
- Added walk-forward report script (`scripts/walkforward_eval.py`).
- Added unit tests (`scripts/unit_tests.py`).
