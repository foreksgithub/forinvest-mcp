---
inclusion: manual
---

# Market Analysis Workflows

Detailed workflows for analyzing Turkish BIST and US equity markets with ForInvest tools.

## Single Stock Analysis

### Step-by-step approach for a full stock analysis:

**1. Identify the symbol**
```
searchSymbol({ key: "Garanti" })
// Result: [{ code: "GARAN", name: "Garanti Bankası A.Ş.", securityType: "Stock" }]
```

**2. Get real-time data**
```
marketData({ codes: ["GARAN"], fields: ["l", "C", "v", "tV", "h", "o", "c"] })
```

**3. Get company profile**
```
companyInfos({ codes: ["GARAN"] })
```

**4. Pull recent history**
```
historicalLast({ code: "GARAN", period: "1d", count: 90 })
```

**5. Run technical indicators**
```
indicatorLast({ code: "GARAN", period: "1d", indicators: ["RSI", "MACD", "BollingerBands"], count: 30 })
```

**6. Get analyst consensus**
```
forecastAverages({ code: "GARAN" })
```

**7. Check latest news**
```
news({ codes: ["GARAN"], limit: 10 })
```

---

## Sector / Index Analysis

### Compare all stocks in an index:

```
// 1. Get all symbols in the index
symbolsByIndex({ index: "BIST30" })

// 2. Get snapshot for all symbols at once
marketData({ codes: ["GARAN", "THYAO", "ASELS", ...], fields: ["l", "C", "v"] })

// 3. Visualize with heatmap
heatMap({ index: "BIST30" })

// 4. Get aggregate change statistics
changeStatisticsMulti({ codes: ["GARAN", "THYAO", ...] })
```

---

## Intraday Trading Analysis

### For short-term intraday view:

```
// 1. Get 5-minute bars for today
intradayFromTo({ code: "THYAO", period: "5m", from: "2024-01-15T10:00:00", to: "2024-01-15T18:00:00" })

// 2. Get latest ticks
tickLast({ code: "THYAO", count: 50 })

// 3. Check order book
depths({ code: "THYAO", levels: 5 })

// 4. Supply/demand balance
supplyDemandLastMinutes({ code: "THYAO", minutes: 30 })
```

---

## Market Screener Patterns

### Find top gainers in BIST:
```
stockScreener({
  filters: { changePercent: { min: 2 } },
  sort: "C",
  sortDir: "DESC",
  limit: 20
})
```

### Find high-volume stocks:
```
stockScreener({
  filters: { volume: { min: 5000000 } },
  sort: "tV",
  sortDir: "DESC",
  limit: 20
})
```

### Find oversold (RSI < 30):
```
stockScreener({
  filters: { rsi14: { max: 30 } },
  sort: "rsi14",
  sortDir: "ASC",
  limit: 20
})
```

---

## Correlation Analysis

Use `heatMap` with correlation mode to find related instruments, or compare `historicalFromTo` data across multiple symbols manually for correlation analysis.

---

## Market Context Before Analysis

Always get broader context before deep-diving:

```
// 1. Is market open today?
holidays({ year: 2024 })

// 2. Any major economic events?
economicCalendar({ from: "2024-01-15", to: "2024-01-20" })

// 3. Overall market stats
statistic({})
```
