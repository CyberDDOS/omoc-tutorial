# LuckyCat Final Fixed Notification Template

## A) POST-CLOSE SUMMARY (WAJIB)

```text
🐱 LuckyCat Daily Summary
🕒 {timestamp_wib}

📈 Market Context
- Regime/Profile: {regime} / {profile}
- Risk Score: {risk_score}
- Breadth: {advancers}/{decliners} (adv_ratio {adv_ratio})
- Foreign Net: {foreign_net}

📊 Scanner Output
- Alerts: total={total_alerts} | HIGH={high} MEDIUM={medium} LOW={low}
- Type Mix: VOL_BO={vol_bo} | PRC_BO={prc_bo} | RES_TEST={res_test}

🔥 Top Picks (with TP/SL)
1) {sym1} {type1} prob={prob1} action={action1} entry={entry1} TP={tp1} SL={sl1} R/R={rr1}
2) {sym2} {type2} prob={prob2} action={action2} entry={entry2} TP={tp2} SL={sl2} R/R={rr2}
3) {sym3} {type3} prob={prob3} action={action3} entry={entry3} TP={tp3} SL={sl3} R/R={rr3}
4) {sym4} {type4} prob={prob4} action={action4} entry={entry4} TP={tp4} SL={sl4} R/R={rr4}
5) {sym5} {type5} prob={prob5} action={action5} entry={entry5} TP={tp5} SL={sl5} R/R={rr5}

📉 Performance (Net)
- TP ratio: {tp_ratio}% | SL ratio: {sl_ratio}% | WinRate: {win_rate}%
- ExpectancyR: {expectancy_r} | Profit Factor: {profit_factor}
- Closed/Open: {closed_count}/{open_count}

🩺 System Health
- Collector: {collector_status} ({collector_reason})
- Regression: {regression_status}
- Monitor: {monitor_status}
- Drift: {drift_status}
```

---

## B) REALTIME EVENT (OPSIONAL, JIKA ADA)

```text
⚡ Realtime Event
- Symbol: {symbol}
- Event: {event}  (TP_HIT / SL_HIT)
- Touch Price: {touch_price}
- Net Return: {net_return}%
- R Multiple: {r_multiple}
- Time: {event_time_wib}
- Source: {source}
```

---

## C) MONITOR ALERT (OPSIONAL, JIKA WARNING)

```text
🚨 LuckyCat Monitor Alert
- Status: {status}
- Issues:
  {issue_1}
  {issue_2}
  {issue_3}
- Action:
  1) refresh IDX
  2) run intraday pipeline
  3) re-check monitor
```

---

## D) WEEKLY KPI (SETIAP AKHIR PEKAN)

```text
📘 Weekly KPI Dashboard
- Signals: {signals} | Closed: {closed}
- TP/SL/Expired: {tp}/{sl}/{expired}
- TP ratio: {tp_ratio}% | WinRate: {win_rate}%
- Avg Net Return: {avg_net}%
- ExpectancyR: {expectancy_r}
- Profit Factor: {profit_factor}
- Best Regime: {best_regime}
- Worst Regime: {worst_regime}
```

---

## Rules (Final)
1. Intraday -> tidak kirim summary ke chat (hanya log/file).
2. Post-close -> kirim template A (wajib).
3. Jika ada TP/SL realtime event -> kirim template B.
4. Jika monitor WARNING/FAIL -> kirim template C.
5. Weekly (Jumat/Sabtu) -> kirim template D.
