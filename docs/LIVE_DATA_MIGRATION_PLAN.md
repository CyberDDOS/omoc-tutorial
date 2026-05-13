# 📋 Rencana Strategis: Migrasi ke Live Data
## LuckyCat Trading System — Full Real-Time Pipeline

**Tanggal:** 28 April 2026
**Status:** DRAFT — Menunggu Approval
**Scope:** Skill Summary Market, Context Market, Market ALERT

---

## 1. ANALISIS ARSITEKTUR SAAT INI (AS-IS)

### 1.1 Tech Stack Aktual
| Komponen | Teknologi |
|----------|-----------|
| **Backend/Core** | Python 3.10 (scripts standalone), Bash orchestration |
| **Data Storage** | JSON flat files (no database) |
| **Caching** | File-based (`idx_data.json`, `ipot_historical.json`, `ihsg_live_ipot.json`) |
| **Live Data Provider** | IndoPremier REST API (curl/requests), IDX.co.id via Playwright (broken — Cloudflare blocked) |
| **Realtime Collector** | `done_detail_collector.py` — scraping IndoPremier done-detail HTML setiap 30 detik |
| **Scheduler** | Cron (fixed time slots: 09:10, 10:00, 11:00, 13:40, 14:30, 15:30) |
| **Message Delivery** | OpenClaw Telegram plugin |
| **Alert Engine** | `target_watcher.py` + `alert_lifecycle_v1.json` (cron setiap 5 menit) |
| **News Intelligence** | `fetch_news_advanced.py` → subagent AI analysis |

### 1.2 Data Flow Saat Ini (Batch/Stale)
```
[IndoPremier REST] ──curl──→ [ipot_historical.json] ──scanner_v3──→ [scan_v3_result.json]
                                                                           │
[IDX.co.id Playwright] ──→ [idx_data.json] ──────────────────────────────→ │ (STALE! 6 minggu)
                            (BROKEN: Cloudflare)                           │
                                                                           ▼
[Cron setiap 5 menit] ──→ [target_watcher.py] ──→ [lifecycle alerts] ──→ Telegram
                                                                           
[Cron fixed slots] ──→ [intraday_pipeline.sh] ──→ [scan + regime + news] ──→ Telegram
```

### 1.3 Masalah Kritis yang Teridentifikasi

| # | Masalah | Dampak | Severity |
|---|---------|--------|----------|
| 1 | **`idx_data.json` stale 6 minggu** — IDX.co.id diblokir Cloudflare, Playwright browser belum terinstall | Scanner menghasilkan 54 false alerts vs 10 real alerts | 🔴 CRITICAL |
| 2 | **Tidak ada auto-refresh `idx_data.json`** — hanya bisa manual via Playwright atau bridge script ad-hoc | Data harga realtime tidak pernah ter-update otomatis | 🔴 CRITICAL |
| 3 | **Cron fixed-slot (6x/hari)** — scan hanya jalan di waktu tertentu | Miss breakout/crash yang terjadi di antara slot | 🟡 HIGH |
| 4 | **Alert lifecycle cron 5 menit** — `target_watcher.py` pakai data scan yang sudah stale | Alert terlambat 5+ menit, bisa miss flash crash | 🟡 HIGH |
| 5 | **`done_detail_collector.py` 30 detik** — sudah near-realtime tapi hanya untuk done-detail (trade-by-trade), tidak untuk harga summary | Hanya berguna untuk TP/SL touch detection, bukan price monitoring | 🟡 MEDIUM |
| 6 | **Tidak ada reconnection strategy** — jika IndoPremier down, semua pipeline gagal silent | Data gap tanpa notifikasi | 🟡 MEDIUM |
| 7 | **News dispatch cooldown 45 menit** — bisa miss breaking news berturut-turut | Tier-1 alert terlambat | 🟢 LOW |

---

## 2. ARSITEKTUR TARGET (TO-BE)

### 2.1 Desain Arsitektur Live Data

```
┌─────────────────────────────────────────────────────────────────────┐
│                    LIVE DATA INGESTION LAYER                        │
│                                                                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────────┐  │
│  │ IPOT Price    │  │ IPOT Done    │  │ News Intelligence        │  │
│  │ Poller (10s)  │  │ Detail (30s) │  │ Poller (5min)            │  │
│  │ REST API      │  │ HTML Scrape  │  │ REST + Content-Aware     │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────────┘  │
│         │                  │                      │                  │
│         ▼                  ▼                      ▼                  │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              UNIFIED STATE STORE (JSON + SQLite)             │    │
│  │                                                              │    │
│  │  live_prices.json    — harga realtime per saham (10s refresh)│    │
│  │  live_ihsg.json      — IHSG composite realtime               │    │
│  │  live_trades.jsonl   — done-detail stream                    │    │
│  │  live_news.json      — berita terbaru + impact score         │    │
│  │  market_state.db     — SQLite untuk historical + query cepat │    │
│  └──────────────────────────┬──────────────────────────────────┘    │
│                              │                                      │
└──────────────────────────────┼──────────────────────────────────────┘
                               │
┌──────────────────────────────┼──────────────────────────────────────┐
│                    PROCESSING & DECISION LAYER                      │
│                              │                                      │
│  ┌───────────────────────────▼─────────────────────────────────┐    │
│  │              EVENT BUS (In-Process Python)                   │    │
│  │  on_price_update → scanner_engine.evaluate()                 │    │
│  │  on_trade_tick   → lifecycle_engine.check()                  │    │
│  │  on_regime_shift → alert_engine.escalate()                   │    │
│  │  on_news_ingest  → news_engine.classify()                    │    │
│  └──────┬──────────────┬──────────────┬────────────────────────┘    │
│         │              │              │                              │
│         ▼              ▼              ▼                              │
│  ┌──────────┐  ┌──────────────┐  ┌──────────────┐                  │
│  │ Scanner  │  │ Alert        │  │ Regime       │                  │
│  │ Engine   │  │ Lifecycle    │  │ Engine       │                  │
│  │ (live)   │  │ Engine (live)│  │ (continuous) │                  │
│  └──────┬───┘  └──────┬───────┘  └──────┬───────┘                  │
│         │              │                  │                          │
└─────────┼──────────────┼──────────────────┼─────────────────────────┘
          │              │                  │
┌─────────┼──────────────┼──────────────────┼─────────────────────────┐
│         ▼              ▼                  ▼                          │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │           DELIVERY LAYER (Throttled + Debounced)             │    │
│  │                                                              │    │
│  │  Throttle: max 1 alert per symbol per 15 menit               │    │
│  │  Debounce: tunggu 30 detik setelah trigger sebelum kirim     │    │
│  │  Priority: CRITICAL → immediate, HIGH → 1min, MEDIUM → batch │    │
│  │  Batch: kumpulkan MEDIUM alerts, kirim setiap 15 menit       │    │
│  └──────────────────────────┬──────────────────────────────────┘    │
│                              │                                      │
│                              ▼                                      │
│                     [Telegram / User]                                │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 State Management & Caching Strategy

| Layer | Storage | TTL | Purpose |
|-------|---------|-----|---------|
| **Hot Cache** | In-memory dict (Python process) | 0 (always fresh) | Harga terakhir per saham, IHSG level |
| **Warm Cache** | `live_prices.json` | 10 detik | Persist untuk crash recovery |
| **Cold Storage** | SQLite `market_state.db` | Permanent | Historical prices, alert history, regime transitions |
| **Scan Results** | `scan_v3_result.json` | Re-computed on price change >0.5% | Scanner output |
| **Regime State** | `market_regime.json` | Re-computed on IHSG change >0.2% | Market regime classification |

### 2.3 Reconnection & Resilience Strategy

```python
class DataSourceManager:
    """Multi-source failover with health tracking"""
    
    SOURCES = [
        {"name": "ipot_rest", "type": "rest", "interval": 10, "priority": 1},
        {"name": "ipot_chart", "type": "rest", "interval": 30, "priority": 2},
        {"name": "idx_api", "type": "rest", "interval": 60, "priority": 3},  # fallback
    ]
    
    RECONNECT_POLICY = {
        "max_retries": 5,
        "backoff_base_sec": 2,       # 2, 4, 8, 16, 32 seconds
        "backoff_max_sec": 60,
        "circuit_breaker_threshold": 3,  # 3 consecutive failures → circuit open
        "circuit_breaker_reset_sec": 300, # try again after 5 min
        "health_check_interval_sec": 60,
    }
```

---

## 3. DAFTAR KOMPONEN/FILE YANG TERPENGARUH

### 3.1 Komponen yang Perlu Di-REFACTOR (Existing → Live)

| # | File/Modul | Perubahan | Effort |
|---|-----------|-----------|--------|
| 1 | `scripts/fetch_idx_realtime.py` | **REPLACE** — Playwright → REST API poller dengan fallback multi-source | HIGH |
| 2 | `scripts/scanner_v3_idx.py` | **REFACTOR** — Dari batch file-read ke event-driven (dipanggil oleh event bus saat harga berubah signifikan) | HIGH |
| 3 | `scripts/target_watcher.py` | **REFACTOR** — Dari cron 5-min ke continuous loop dengan live price feed | HIGH |
| 4 | `scripts/market_regime.py` | **REFACTOR** — Dari one-shot ke continuous regime tracker | MEDIUM |
| 5 | `scripts/ihsg_adaptive_monitor.py` | **ENHANCE** — Sudah near-realtime, integrasikan dengan event bus | MEDIUM |
| 6 | `scripts/send_intraday_scan_update.py` | **REFACTOR** — Dari fixed-slot ke event-triggered (kirim saat ada perubahan material) | MEDIUM |
| 7 | `scripts/send_target_lifecycle_alerts.py` | **ENHANCE** — Tambah throttle/debounce layer | LOW |
| 8 | `scripts/fetch_ipot_marketstat.py` | **KEEP** — Sudah REST-based, jadikan salah satu source di poller | LOW |
| 9 | `scripts/done_detail_collector.py` | **KEEP** — Sudah 30s near-realtime, integrasikan ke event bus | LOW |
| 10 | `scripts/fetch_historical.py` | **KEEP** — Tetap batch daily untuk historical backfill | NONE |

### 3.2 Komponen BARU yang Perlu Dibuat

| # | File/Modul Baru | Fungsi | Priority |
|---|----------------|--------|----------|
| 1 | `scripts/live_data_daemon.py` | **Master daemon** — orchestrate semua poller, event bus, dan engine dalam satu long-running process | 🔴 P0 |
| 2 | `scripts/price_poller.py` | **Price poller** — fetch harga saham dari IndoPremier REST setiap 10 detik, emit event on change | 🔴 P0 |
| 3 | `scripts/event_bus.py` | **Event bus** — in-process pub/sub untuk decouple data ingestion dari processing | 🔴 P0 |
| 4 | `scripts/alert_throttle.py` | **Throttle/debounce** — anti-spam layer untuk semua outbound alerts | 🔴 P0 |
| 5 | `scripts/source_health_monitor.py` | **Health monitor** — track uptime/latency per data source, auto-failover | 🟡 P1 |
| 6 | `scripts/live_scanner_engine.py` | **Live scanner** — incremental scan yang hanya re-evaluate saham yang harganya berubah | 🟡 P1 |
| 7 | `scripts/market_state_db.py` | **SQLite layer** — persistent storage untuk historical data dan query cepat | 🟡 P1 |
| 8 | `configs/live_data_config.json` | **Config** — semua parameter poller, throttle, reconnect dalam satu file | 🟡 P1 |
| 9 | `scripts/live_regime_tracker.py` | **Continuous regime** — update regime setiap kali IHSG berubah >0.2% | 🟢 P2 |
| 10 | `scripts/data_quality_guard.py` | **Data quality** — detect anomali (harga 0, spike >20%, stale >5min) | 🟢 P2 |

### 3.3 Konfigurasi & Infrastruktur

| # | Item | Perubahan |
|---|------|-----------|
| 1 | `crontab` | Simplify — hapus fixed-slot scan crons, ganti dengan 1 entry untuk `live_data_daemon.py` |
| 2 | `systemd` service | Buat `luckycat-live.service` untuk daemon auto-restart |
| 3 | `HEARTBEAT.md` | Update checklist untuk monitoring daemon health |
| 4 | `configs/alert_lifecycle_v1.json` | Tambah throttle/debounce parameters |

---

## 4. FASE IMPLEMENTASI (ROADMAP)

### FASE 0: Quick Fix — Bridge Data Gap (✅ DONE)
**Timeline:** Hari ini (28 April 2026)
**Status:** Sudah dieksekusi

- [x] Buat bridge script: generate `idx_data.json` dari `ipot_historical.json` (IndoPremier)
- [x] Refresh `idx_vol_averages.json` dari data historical terbaru
- [x] Re-run scanner dengan data fresh
- [x] Verifikasi: alerts turun dari 54 (stale) ke 10 (akurat)

### FASE 1: Reliable Price Poller (P0)
**Timeline:** 2-3 hari
**Goal:** Harga saham selalu fresh (<30 detik)

```
Hari 1:
├── Buat `scripts/price_poller.py`
│   ├── IndoPremier REST API sebagai primary source
│   ├── Multi-stock batch fetch (50 saham per request)
│   ├── Watchlist-first priority (scan alerts + user watchlist)
│   ├── Full universe refresh setiap 5 menit
│   └── Output: `live_prices.json` + event emit
├── Buat `configs/live_data_config.json`
│   ├── poller_interval_sec: 10
│   ├── watchlist_priority_interval_sec: 10
│   ├── full_universe_interval_sec: 300
│   ├── rate_limit_requests_per_min: 30
│   └── source_failover_order: ["ipot_rest", "ipot_chart"]
└── Test: verifikasi harga PTPP match dengan screenshot live

Hari 2:
├── Buat `scripts/source_health_monitor.py`
│   ├── Track latency per request
│   ├── Circuit breaker (3 failures → pause 5 min)
│   ├── Auto-failover ke secondary source
│   └── Health status file untuk HEARTBEAT monitoring
├── Integrasikan `fetch_ipot_marketstat.py` sebagai IHSG poller
└── Test: simulate source failure, verify failover

Hari 3:
├── Buat `scripts/live_data_daemon.py` (master orchestrator)
│   ├── Start price_poller thread
│   ├── Start done_detail_collector thread
│   ├── Start IHSG poller thread
│   ├── Graceful shutdown handler
│   └── Health heartbeat file
├── Buat systemd service `luckycat-live.service`
└── Test: run daemon 1 jam penuh, verify data freshness
```

### FASE 2: Event-Driven Scanner & Alerts (P0)
**Timeline:** 3-4 hari
**Goal:** Scanner dan alerts react ke perubahan harga dalam <30 detik

```
Hari 4-5:
├── Buat `scripts/event_bus.py`
│   ├── In-process pub/sub (asyncio atau threading)
│   ├── Events: PRICE_UPDATE, IHSG_UPDATE, TRADE_TICK, REGIME_SHIFT
│   ├── Subscriber registration
│   └── Event replay untuk crash recovery
├── Refactor `scanner_v3_idx.py` → `live_scanner_engine.py`
│   ├── Incremental: hanya re-evaluate saham yang harganya berubah >0.5%
│   ├── Subscribe ke PRICE_UPDATE event
│   ├── Emit SCAN_ALERT event saat ada breakout/signal baru
│   └── Tetap support batch mode untuk backward compatibility
└── Test: inject price change, verify scanner re-evaluates dalam <5 detik

Hari 6-7:
├── Refactor `target_watcher.py` → subscribe ke PRICE_UPDATE
│   ├── Continuous check (bukan cron 5 menit)
│   ├── Immediate trigger saat harga cross target/SL
│   └── Emit LIFECYCLE_EVENT
├── Buat `scripts/alert_throttle.py`
│   ├── Per-symbol throttle: max 1 alert per 15 menit
│   ├── Debounce: tunggu 30 detik setelah trigger
│   ├── Priority queue: CRITICAL → immediate, HIGH → 1min, MEDIUM → batch
│   ├── Batch aggregator: kumpulkan MEDIUM, kirim setiap 15 menit
│   ├── Daily cap: max 50 alerts per hari (configurable)
│   └── Cooldown override untuk TP_HIT dan SL_HIT (selalu immediate)
├── Integrasikan throttle ke `send_target_lifecycle_alerts.py`
└── Test: simulate 100 rapid price changes, verify max 5-6 alerts keluar
```

### FASE 3: Continuous Regime & Context (P1)
**Timeline:** 2-3 hari
**Goal:** Market regime dan context selalu up-to-date

```
Hari 8-9:
├── Refactor `market_regime.py` → `live_regime_tracker.py`
│   ├── Subscribe ke IHSG_UPDATE event
│   ├── Re-compute regime saat IHSG change >0.2%
│   ├── Emit REGIME_SHIFT event saat regime berubah
│   └── Hysteresis: butuh 3 consecutive signals untuk shift
├── Integrasikan regime shift ke alert escalation
│   ├── RISK_ON → RISK_OFF = immediate alert ke user
│   └── Regime context otomatis masuk ke scan summary
└── Test: simulate IHSG drop 2%, verify regime shift + alert

Hari 10:
├── Buat `scripts/data_quality_guard.py`
│   ├── Detect: harga 0, spike >20% dalam 1 menit, stale >5 menit
│   ├── Auto-quarantine bad data (jangan masuk ke scanner)
│   ├── Alert ke system log jika data quality degraded
│   └── Fallback: gunakan last-known-good price
├── Update `HEARTBEAT.md` dengan daemon health checks
└── Test: inject bad data, verify quarantine works
```

### FASE 4: Cron Migration & Cleanup (P2)
**Timeline:** 1-2 hari
**Goal:** Hapus cron legacy, semua via daemon

```
Hari 11-12:
├── Migrate cron jobs:
│   ├── KEEP: daily_close_pipeline (16:10) — tetap batch
│   ├── KEEP: weekly reports — tetap scheduled
│   ├── KEEP: pre-market checklist (08:45) — tetap scheduled
│   ├── REMOVE: intraday_pipeline.sh fixed slots (6x/hari)
│   ├── REMOVE: target_watcher cron 5-min
│   ├── REMOVE: send_intraday_scan_update fixed slots
│   └── REPLACE: semua di atas → event-driven via daemon
├── Update `send_intraday_scan_update.py`
│   ├── Dari fixed-slot → event-triggered
│   ├── Kirim saat: new HIGH alert, regime shift, atau material change
│   └── Tetap ada scheduled summary (09:13, 15:33, 16:10) sebagai safety net
├── Cleanup: hapus file/script yang tidak lagi dipakai
└── Full integration test: 1 hari penuh live trading
```

### FASE 5: SQLite & Advanced Features (P2)
**Timeline:** 2-3 hari (opsional, bisa ditunda)

```
Hari 13-15:
├── Buat `scripts/market_state_db.py`
│   ├── SQLite schema: prices, alerts, regime_history, trades
│   ├── Migration dari JSON flat files
│   ├── Query API untuk historical analysis
│   └── Auto-vacuum dan size management
├── Buat `scripts/live_dashboard_api.py` (opsional)
│   ├── Simple HTTP endpoint untuk status monitoring
│   └── JSON API: /health, /prices, /alerts, /regime
└── Performance tuning dan load testing
```

---

## 5. MITIGASI RISIKO

### 5.1 Rate Limiting IndoPremier
| Strategi | Detail |
|----------|--------|
| **Request budgeting** | Max 30 req/menit ke IndoPremier (observed safe limit) |
| **Batch fetching** | Fetch 50 saham per request via chart endpoint |
| **Priority queue** | Watchlist saham (10-20) di-poll setiap 10s, sisanya setiap 5 menit |
| **User-Agent rotation** | 3 UA strings, rotate per request |
| **Backoff on 429** | Exponential backoff 2-4-8-16-32 detik |

### 5.2 Anti-Spam Alert
| Mekanisme | Parameter |
|-----------|-----------|
| **Per-symbol throttle** | Max 1 alert per symbol per 15 menit |
| **Debounce** | Tunggu 30 detik setelah trigger sebelum kirim |
| **Priority tiers** | CRITICAL: immediate, HIGH: 1min delay, MEDIUM: batch 15min |
| **Daily cap** | Max 50 alerts/hari (configurable) |
| **Cooldown exception** | TP_HIT, SL_HIT, REGIME_SHIFT selalu immediate |
| **Dedup** | Hash-based dedup, same alert tidak dikirim 2x dalam 1 jam |

### 5.3 Reconnection Strategy
| Scenario | Response |
|----------|----------|
| **Single request timeout** | Retry 3x dengan backoff (2s, 4s, 8s) |
| **3 consecutive failures** | Circuit breaker OPEN → pause source 5 menit |
| **Source down >5 menit** | Failover ke secondary source + alert ke system log |
| **All sources down** | Freeze last-known-good state + alert user "Data feed interrupted" |
| **Source recovery** | Warmup period 30 detik, verify 3 successful requests sebelum trust |

---

## 6. ESTIMASI EFFORT & TIMELINE

| Fase | Durasi | Effort | Dependency |
|------|--------|--------|------------|
| Fase 0: Quick Fix | ✅ Done | — | — |
| Fase 1: Price Poller | 3 hari | ~800 LOC | None |
| Fase 2: Event-Driven | 4 hari | ~1200 LOC | Fase 1 |
| Fase 3: Continuous Regime | 3 hari | ~500 LOC | Fase 2 |
| Fase 4: Cron Migration | 2 hari | ~300 LOC (refactor) | Fase 2 |
| Fase 5: SQLite (opsional) | 3 hari | ~600 LOC | Fase 3 |
| **Total** | **~15 hari kerja** | **~3400 LOC** | |

### Quick Win Path (Fase 0-2 saja):
Jika hanya implementasi Fase 0-2, dalam **~7 hari** sudah mendapat:
- ✅ Harga selalu fresh (<30 detik)
- ✅ Scanner react ke perubahan harga real-time
- ✅ Alert lifecycle continuous (bukan cron 5 menit)
- ✅ Anti-spam throttle/debounce
- ✅ Reconnection & failover

---

## 7. KEPUTUSAN YANG PERLU DIAMBIL

1. **Approve roadmap?** Full (Fase 0-5) atau Quick Win (Fase 0-2)?
2. **IndoPremier rate limit** — perlu test berapa max req/menit yang aman sebelum di-block?
3. **Alert daily cap** — 50/hari cukup atau perlu disesuaikan?
4. **SQLite migration** — perlu sekarang atau bisa ditunda?
5. **Mulai dari fase mana?** Fase 1 sudah bisa dimulai sekarang.

---

*Dokumen ini di-generate berdasarkan analisis langsung terhadap 80+ file di workspace LuckyCat.*
*Semua path, fungsi, dan data flow diverifikasi dari source code aktual.*
