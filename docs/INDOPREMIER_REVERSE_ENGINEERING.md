# 🔍 IndoPremier (IPOT) Reverse Engineering Report
## Realtime Data Architecture

**Tanggal:** 28 April 2026
**Target:** https://www.indopremier.com/#ipot/app

---

## 1. ARSITEKTUR OVERVIEW

IndoPremier menggunakan **SocketCluster** (WebSocket framework) untuk semua data realtime. Ini bukan REST polling — ini true realtime push via WebSocket.

```
Browser ←→ SocketCluster WSS ←→ IPOT Backend Services
              (ipotapp.ipot.id:443)
```

### Connection Parameters
```javascript
{
  hostname: "ipotapp.ipot.id",
  port: 443,
  secure: true  // WSS (WebSocket Secure)
}
```

Library: `socketcluster-client` (npm package)

---

## 2. DATA STREAMS (Realtime Channels)

Dari analisis `socketcluster.js`, berikut semua stream yang tersedia:

### 2.1 Market Info Streams (service: "mi")

| Stream Name | rtype | Deskripsi | Data |
|-------------|-------|-----------|------|
| **orderbook** | `OB2` | Order book level 2 (Regular) | bid/ask prices, volumes |
| **orderbook.TN** | `OB2.TN` | Order book (Tunai/Cash) | bid/ask |
| **orderbook.NG** | `OB2.NG` | Order book (Negotiated) | bid/ask |
| **livetrade** | `LT` | Live trade tick-by-tick | price, volume, time |
| **stocksum** | `SS2` | Stock summary (Regular) | OHLCV, freq, buy/sell vol |
| **stocksum.TN** | `SS2.TN` | Stock summary (Tunai) | OHLCV |
| **stocksum.NG** | `SS2.NG` | Stock summary (Negotiated) | OHLCV |
| **indices** | `IDX` | Index data (IHSG, LQ45, etc) | value, change |
| **news** | `NEWS` | Breaking news | title, content |
| **lastprice** | `LP` | Last price update | code, price |
| **lastprice2** | `LP2` | Extended last price | code, price, prev, open, hi, lo, avg, chg |
| **xstocksum** | `XSS` | Extended stock summary | detailed metrics |
| **xstocksum_rank** | `XSS_R` | Stock ranking | ranked by criteria |
| **auction** | `AUC` | Pre-open auction | auction prices |
| **jtm** | `JTM` | JATS session info | market session status |

### 2.2 Stock Summary Data Format (SS2)

Dari `handleStockData()`:
```
Format: "C|U|{code}|{board}|{pprev}|{phi}|{plo}|{plast}|{tvol}|{tval}|{tfreq}|{popen}|{pavg}|{bbprice}|{bbvol}|{boprice}|{bovol}|{bvol}|{svol}|{chg}|{chgchg}|...|{tradedir}|{chgtvol}|{chgtfreq}|{chgbvol}|{chgsvol}"
```

Parsed fields:
```javascript
{
  code: "BBCA",        // Stock code
  board: "RG",         // Board (RG=Regular, TN=Tunai, NG=Negotiated)
  pprev: 6000,         // Previous close
  phi: 6075,           // High
  plo: 5950,           // Low
  plast: 6025,         // Last price
  tvol: 114569200,     // Total volume
  tval: 689000000000,  // Total value
  tfreq: 12345,        // Trade frequency
  popen: 6000,         // Open price
  pavg: 6010,          // Average price
  bbprice: 6020,       // Best bid price
  bbvol: 50000,        // Best bid volume
  boprice: 6025,       // Best offer price
  bovol: 30000,        // Best offer volume
  bvol: 60000000,      // Buy volume
  svol: 54000000,      // Sell volume
  chg: 25,             // Change (points)
  chgchg: 0,           // Change of change
  tradedir: 1,         // Trade direction (1=up, -1=down, 0=flat)
  chgtvol: 1000,       // Change in total volume
  chgtfreq: 5,         // Change in frequency
  chgbvol: 500,        // Change in buy volume
  chgsvol: -300,       // Change in sell volume
  chgpct: 0.4          // Change percentage (calculated)
}
```

### 2.3 Order Book Data Format (OB2)

```
INIT format: "C|U|{code}|{board}|{pprev}|{popen}|{plast}|{phi}|{plo}|{pavg}|{tfreq}|{bvol}|{svol}|{tvol}|{tval}|{bbvol}|{bovol}|{chg}|{chgchg}|..."
UPDATE format: same header + "|;|{bbprice}|{boprice}|P|{plast}|{bbvol}|0|{boprice}|{bovol}|0|...|X|1"
```

### 2.4 Last Price 2 Format (LP2)

```
"J|L|{code}|{board}|{plast}|{pprev}|{popen}|{phi}|{plo}|{pavg}|{chg}|{chgchg}"
```

---

## 3. QUERY ENDPOINTS (Request-Response)

### 3.1 Market Data Queries (service: "midata")

```javascript
// Broker Summary
{service: "midata", cmd: "query", param: {source: "datafeed", index: "en_qu_top_bs", args: [...]}}

// Stock Names
{service: "mi", cmd: "query", param: {source: "jsx", index: "stockname", args: {code: "*"}}}

// Previous Prices (all stocks)
{service: "mi", cmd: "query", param: {source: "jsx", index: "prevprice", args: {code: "*"}}}

// Index Data
{service: "mi", cmd: "query", param: {source: "jsx", index: "indexdata", args: {code: "*"}}}

// Sector Data
{service: "mi", cmd: "query", param: {source: "jsx", index: "sector", args: {code: "*"}}}

// Broker Data
{service: "mi", cmd: "query", param: {source: "jsx", index: "brokerdata", args: {code: "*"}}}

// Corporate Actions
{service: "midata", cmd: "query", param: {source: "common", index: "NEARCA", args: []}}
```

### 3.2 Portfolio Queries (service: "porto") — Requires Auth

```javascript
// Cash Position
{service: "porto", cmd: "CASHPOS", param: {custcode: "T01234567"}}

// Stock Position
{service: "porto", cmd: "STOCKPOS", param: {custcode: "T01234567", code: "*"}}

// Cash Info
{service: "porto", cmd: "CASHINFO", param: {custcode: "T01234567"}}

// My Account
{service: "porto", cmd: "MYACCOUNT", param: {}}
```

### 3.3 Trading (service: "stocktrade") — Requires Auth + PIN

```javascript
// Order Summary
{service: "stocktrade", cmd: "ORDERSUM", param: {custcode: "T01234567", code: "*"}}

// Order by Price
{service: "stocktrade", cmd: "ORDER", param: {custcode: "T01234567", code: "*"}}

// Order Placed
{service: "stocktrade", cmd: "ORDERPLACED", param: {custcode: "T01234567", code: "*"}}
```

---

## 4. AUTHENTICATION FLOW

```
1. Connect WSS → ipotapp.ipot.id:443
2. On connect → check for saved token (localStorage/cookie)
3. If token exists → emit "login" with {cmd: "autologin", lasttoken: token}
4. If no token → show login form
5. Login: emit "login" with {cmd: "login", username, password, session, device}
6. On authenticate → receive auth token
7. PIN verification → separate "request" flow with OTP
```

### Auth Token Structure
```javascript
{
  token: "...",      // JWT or session token
  loginpin: true,    // PIN verified
  lid: "L12345",     // Login ID
}
```

---

## 5. EXISTING REST ENDPOINTS (Already Used)

Selain WebSocket, IndoPremier juga punya REST endpoints yang sudah kita gunakan:

| Endpoint | Method | Data | Interval |
|----------|--------|------|----------|
| `/module/programer_script/source_json_ipotstock.php?type=compositechart` | GET | IHSG composite | Unreliable (timeout) |
| `/module/programer_script/source_json_ipotstock.php?type=additionaldatamarketstatistic` | GET | Breadth (adv/dec) | OK |
| `/module/programer_script/source_json_ipotstock.php?type=istradingtime` | GET | Trading status | OK |
| `/module/saham/include/ma-stockleader.php?contenttable=yes` | POST | 913 stocks bulk | OK (2-4s) |
| `/module/saham/include/json-charting.php?code={SYM}` | GET | OHLCV history | OK |
| `/module/saham/include/data-donedetail.php?code={SYM}` | GET | Trade-by-trade | OK (30s) |

---

## 6. REKOMENDASI IMPLEMENTASI

### 6.1 Opsi A: SocketCluster Client (BEST — True Realtime)

**Pro:** Data push setiap tick, latensi <1 detik, semua data tersedia
**Con:** Butuh auth (akun IPOT), lebih kompleks

```python
# Python SocketCluster client
# pip install socketcluster-client
import socketcluster

sc = socketcluster.Socketcluster(
    hostname="ipotapp.ipot.id",
    port=443,
    secure=True
)

# Subscribe to stock summary
sc.subscribe("mi", "SS2", code="BBCA", callback=on_stock_update)

# Subscribe to IHSG index
sc.subscribe("mi", "IDX", code="COMPOSITE", callback=on_ihsg_update)

# Subscribe to live trades
sc.subscribe("mi", "LT", code="BBCA", callback=on_trade)
```

**Catatan:** Perlu akun IPOT untuk auth. Market data (mi service) mungkin tersedia tanpa auth penuh — perlu test.

### 6.2 Opsi B: REST Polling (CURRENT — Good Enough)

**Pro:** Tidak perlu auth, sudah berjalan, stabil
**Con:** Latensi 10-60 detik, rate limit

Ini yang sudah kita implementasikan di `price_poller.py`.

### 6.3 Opsi C: Hybrid (RECOMMENDED)

1. **REST polling** untuk bulk data (semua 913 saham setiap 60 detik)
2. **SocketCluster** untuk watchlist saham (10-20 saham, true realtime)
3. **REST** untuk IHSG composite (setiap 10 detik)

---

## 7. NEXT STEPS

Jika ingin implementasi SocketCluster:

1. **Test koneksi tanpa auth** — cek apakah market data (SS2, LP, IDX) bisa diakses tanpa login
2. **Install socketcluster-client Python** — `pip install socketcluster-client`
3. **Buat `scripts/ipot_websocket_client.py`** — SocketCluster client yang subscribe ke SS2 + IDX
4. **Integrasikan ke daemon** — tambah thread `_websocket_loop` yang maintain koneksi WSS
5. **Fallback ke REST** — jika WSS disconnect, otomatis fallback ke REST polling

---

*Dokumen ini dihasilkan dari reverse engineering langsung terhadap source code JavaScript IndoPremier.*
*Files analyzed: socketcluster.js, svc.js, index.js, constant.js*
