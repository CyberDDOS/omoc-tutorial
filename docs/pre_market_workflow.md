# Pre-Market IHSG Insight Workflow

**Target Time:** 08:00 - 08:45 WIB (sebelum market open 09:00)  
**Frequency:** Daily (Senin-Jumat)  
**Output:** Pre-open insight report dengan sentiment, key drivers, dan scenario outlook

---

## 📋 Workflow Steps

### **Phase 1: Data Collection (08:00-08:15)**

#### 1.1 Automated Data Collection
```bash
python3 /root/.openclaw/workspace/scripts/pre_market_data_collector.py
```

**Collects:**
- US markets overnight (S&P500, Nasdaq, Dow Jones)
- Asian markets sentiment (Nikkei, Hang Seng, KOSPI, STI)
- Commodity prices (Oil WTI/Brent, Gold, Nickel, Coal)
- USD/IDR exchange rate
- Previous session analysis (foreign flow, top gainers/losers)

**Output:** `performance/pre_market_data.json`

#### 1.2 Check Todo List
```bash
# Via OpenClaw
omoc_todo_list --status pending
```

**Expected Todos (todo-7 to todo-16):**
- Monitor US markets ✓ (automated)
- Check Asian markets ✓ (automated)
- Monitor commodities ✓ (automated)
- Check USD/IDR ✓ (automated)
- Scan breaking news (manual/AI)
- Check economic calendar (manual/AI)
- Review corporate actions (manual)
- Analyze foreign flow ✓ (automated)
- Review top gainers/losers ✓ (automated)
- Compile insight report (AI synthesis)

---

### **Phase 2: News & Calendar Analysis (08:15-08:25)**

#### 2.1 Breaking News Scan
**Sources:**
- Kontan, CNBC Indonesia, Bisnis.com
- Reuters, Bloomberg (international)
- Brave Search API (web_search tool)

**Focus:**
- Geopolitical events (US-Iran, Middle East, China-US)
- Fed policy updates (rate decision, minutes, speeches)
- China economy (PMI, GDP, policy changes)
- Domestic policy (BI rate, fiscal policy, regulations)

**Tool:**
```python
# Via OpenClaw
web_search(query="breaking news IHSG Indonesia market today")
web_search(query="Fed policy latest news")
web_search(query="China economy news today")
```

#### 2.2 Economic Calendar Check
**Key Events:**
- BI rate decision
- Inflation data (CPI, core inflation)
- GDP growth
- PMI (manufacturing, services)
- Trade balance
- Foreign reserves

**Tool:**
```python
web_search(query="Indonesia economic calendar today")
web_search(query="BI Bank Indonesia announcement today")
```

---

### **Phase 3: Supporting Analysis (08:25-08:35)**

#### 3.1 Corporate Actions Review
**Check:**
- Dividend ex-date today
- Stock split effective date
- Rights issue subscription period
- IPO listing

**Source:** IDX announcements, emiten news

#### 3.2 Previous Session Deep Dive
**Analyze from `pre_market_data.json`:**
- Foreign flow trend (inflow/outflow magnitude)
- Top gainers: continuation potential?
- Top losers: oversold bounce or further decline?
- Sectoral rotation patterns

---

### **Phase 4: Insight Compilation (08:35-08:45)**

#### 4.1 Synthesis (AI-powered)
**Delegate to Oracle or Prometheus:**
```python
omoc_delegate(
  agent_id="omoc_oracle",
  category="ultrabrain",
  task_description="""
  Compile pre-open IHSG insight report based on:
  1. pre_market_data.json (markets, commodities, forex, previous session)
  2. Breaking news scan results
  3. Economic calendar events
  
  Output format:
  - Overall sentiment (BULLISH/NEUTRAL/BEARISH)
  - Key drivers (top 3-5 factors)
  - Scenario outlook (base/bull/bear with probabilities)
  - Sectoral focus (which sectors to watch)
  - Action plan (entry/hold/reduce risk)
  """
)
```

#### 4.2 Report Structure
```markdown
# Pre-Open IHSG Insight - [Date]

## 📊 Market Sentiment: [BULLISH/NEUTRAL/BEARISH]

## 🔑 Key Drivers:
1. [Driver 1 with impact assessment]
2. [Driver 2 with impact assessment]
3. [Driver 3 with impact assessment]

## 🎯 Scenario Outlook (1-2 sessions):
- **Base Case (60%):** [Description + IHSG range]
- **Bull Case (25%):** [Description + IHSG range]
- **Bear Case (15%):** [Description + IHSG range]

## 📈 Sectoral Focus:
- **Leaders:** [Sectors expected to outperform]
- **Laggards:** [Sectors expected to underperform]

## 💡 Action Plan:
- **Entry:** [Opportunities if any]
- **Hold:** [Positions to maintain]
- **Reduce Risk:** [Positions to trim/exit]

## ⚠️ Risk Factors:
- [Key risks to monitor]

## 📅 Today's Events:
- [Economic calendar, corporate actions]
```

#### 4.3 Delivery
- Send to user via Telegram
- Save to `performance/pre_open_insight_[date].md`
- Mark todos as completed

---

## 🤖 Automation Level

### **Fully Automated:**
- ✅ US markets data
- ✅ Asian markets data
- ✅ Commodities data
- ✅ Forex data
- ✅ Previous session analysis

### **Semi-Automated (AI-assisted):**
- 🔄 Breaking news scan (web_search + AI summary)
- 🔄 Economic calendar check (web_search + AI filter)
- 🔄 Insight compilation (AI synthesis via Oracle/Prometheus)

### **Manual (if needed):**
- 📝 Corporate actions review (low priority)
- 📝 Qualitative judgment calls

---

## 📊 Success Metrics

**Report Quality:**
- ✅ Delivered before 08:45 WIB
- ✅ Sentiment aligns with actual market open
- ✅ Key drivers are relevant and actionable
- ✅ Scenario probabilities are reasonable

**Operational:**
- ✅ All todos completed
- ✅ No data collection failures
- ✅ Report format consistent

---

## 🔧 Troubleshooting

### Data Collection Fails
```bash
# Check if script exists
ls -la /root/.openclaw/workspace/scripts/pre_market_data_collector.py

# Run manually with debug
python3 /root/.openclaw/workspace/scripts/pre_market_data_collector.py

# Check output
cat /root/.openclaw/workspace/performance/pre_market_data.json
```

### Web Search Fails
- Fallback to manual news check (Kontan, CNBC Indonesia)
- Use alternative search (Google via Gemini CLI)

### AI Synthesis Fails
- Use template-based report
- Fill in data manually from `pre_market_data.json`

---

## 📝 Notes

- **API Integration:** Current script uses placeholders. Integrate with:
  - Yahoo Finance API (US/Asian markets)
  - Alpha Vantage (forex, commodities)
  - IDX API (previous session data)
  
- **Cron Setup (optional):**
  ```bash
  # Run data collector at 08:00 WIB daily
  0 8 * * 1-5 python3 /root/.openclaw/workspace/scripts/pre_market_data_collector.py
  ```

- **Todo Persistence:** Todos are stored in OMOC database, persist across sessions

---

**Last Updated:** 2026-05-13  
**Maintained by:** LuckyCat Trading Assistant
