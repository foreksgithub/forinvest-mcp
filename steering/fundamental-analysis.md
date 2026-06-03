---
inclusion: manual
---

# Fundamental Analysis Workflows

Detailed guidance for analyzing financial statements, ratios, and analyst forecasts with ForInvest tools.

## Financial Statement Workflow

### Always check available periods first

```
// Step 1: Find what periods are available
financialStatementDates({ code: "GARAN" })
// Returns: ["2024Q3", "2024Q2", "2024Q1", "2023Q4", ...]

// Step 2: Pull the statements you need
balanceSheets({ code: "GARAN", period: "2024Q3" })
incomeStatements({ code: "GARAN", period: "2024Q3" })
cashFlows({ code: "GARAN", period: "2024Q3" })
```

### Multi-period comparison

To compare across periods, call each separately:
```
incomeStatements({ code: "GARAN", period: "2024Q3" })
incomeStatements({ code: "GARAN", period: "2023Q3" })
// Then compare revenue, operating profit, net income YoY
```

---

## Ratio Analysis

### Current quarter ratios:
```
lastQuarterRatios({ code: "GARAN" })
// Returns: P/E, P/B, ROE, ROA, debt/equity, current ratio, etc.
```

### Multi-symbol comparison (sector peer analysis):
```
quarterRatioMulti({ codes: ["GARAN", "YKBNK", "AKBNK", "ISCTR"] })
// Great for comparing banking sector peers
```

### Fundamental summary:
```
fundamentalAnalysisLast({ code: "GARAN" })
// AI-generated fundamental summary
```

---

## Analyst Forecast Workflow

```
// 1. Consensus target price and recommendations
forecastAverages({ code: "THYAO" })

// 2. Individual broker forecasts
forecastByBrokerOrSymbol({ code: "THYAO" })

// 3. Track how forecasts have evolved
forecastHistory({ code: "THYAO" })
```

---

## Corporate Actions

### Dividends:
```
// Find stocks with strong dividend history
dividendChamps({})
```

### Stock splits:
```
// Splits for a specific stock
splitByCode({ code: "THYAO" })

// Splits in a date range (market-wide)
splitFromTo({ from: "2024-01-01", to: "2024-12-31" })

// Announced upcoming splits
futureSplit({})
```

### Public offerings (IPOs):
```
// What's coming up
publicOfferingCalendar({})

// All offerings including past
publicOfferingAll({})

// Details on a specific offering
publicOfferingDetail({ code: "NEWCO" })
```

---

## KAP Disclosures (Turkish Regulatory Filings)

```
// Fund composition and details from KAP
kapFundDetails({ code: "FUND001" })
```

---

## Company Events & Announcements

```
// Special block transactions
specialTransaction({ code: "THYAO", from: "2024-01-01", to: "2024-12-31" })

// New business partnerships / JVs
newBusinessRelation({ code: "THYAO" })

// Fixed asset transactions
nonCurrentAssetPurchase({ code: "THYAO" })
nonCurrentAssetSale({ code: "THYAO" })
```

---

## Tips for Financial Analysis

1. **Period format**: Use `YYYYQN` format for quarterly (e.g., `2024Q3`), `YYYY` for annual
2. **Banking stocks**: For banks (GARAN, YKBNK, AKBNK, ISCTR), focus on ROE, NIM, NPL ratios in `lastQuarterRatios`
3. **Industrial stocks**: Focus on revenue growth, EBITDA margin, and debt levels
4. **Always cross-reference**: Pair `forecastAverages` with current price from `marketData` to calculate upside/downside
5. **Seasonal patterns**: Use `financialStatementDates` to understand the company's reporting calendar
