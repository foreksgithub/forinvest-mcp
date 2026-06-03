---
name: "ForInvest"
displayName: "ForInvest Financial Data"
description: "Real-time and historical financial data for Turkish BIST and US markets - market data, technical analysis, financials, news, and broker insights"
keywords: ["forinvest","bist","borsa","turkish stocks","financial data","market data","technical analysis","stock screener","economic calendar","VIOP","THYAO","GARAN","ASELS"]
author: "ForInvest"
---

# ForInvest Financial Data Power

## Overview

Access real-time and historical financial data for Turkish BIST (Borsa İstanbul), VIOP derivatives, and US equity markets (CBOE/EDGX) through the ForInvest MCP Server. This power connects AI agents directly to ForInvest's professional-grade financial data infrastructure.

Whether you're analyzing a single stock, screening the entire BIST universe, or running technical studies across multiple timeframes, this power gives you structured, AI-ready market data.

**Key capabilities:**

- **Real-Time Market Data**: Live snapshots, order book depth, supply/demand, intraday ticks
- **Historical Data**: OHLCV candles, intraday bars, tick history with flexible date ranges
- **Financial Statements**: Balance sheets, income statements, cash flows, quarterly ratios
- **Technical Analysis**: 50+ indicators, correlation heatmaps, price analysis, interactive charts
- **Company & Corporate Events**: Stock splits, dividends, public offerings, KAP disclosures, company info
- **Broker & Investor Data**: Settlement data, short sales, investor distribution, portfolio changes
- **Analyst Forecasts**: Forecast averages, broker-level forecasts, forecast history
- **News & Economic Calendar**: Market news, economic events, special transactions
- **Symbol Discovery**: Full-text search across BIST, VIOP, FX, Crypto, CBOE exchanges
- **Stock Screener**: Multi-criteria filtering across the entire BIST universe

**Authentication**: Requires a ForInvest account with an active subscription. Users authenticate via OAuth 2.0 (Authorization Code + PKCE) — credentials are exchanged through the ForInvest login flow, not stored by Kiro.

## Available MCP Servers

### forinvest

**Connection:** Streamable HTTP at `https://mcp.forinvest.com/mcp`  
**Authorization:** OAuth 2.0 with PKCE — users log in with their ForInvest (Foreks Pass) credentials

## Best Practices

### Symbol Codes

Always use the canonical symbol code (e.g., `GARAN`, `THYAO`, `ASELS`) when calling tools. Use `searchSymbol` or `symbolSearchFlex` first if you're unsure of the exact code.

```
// Find the right code first
searchSymbol({ key: "Garanti" })
// → [{ code: "GARAN", name: "Garanti Bankası", securityType: "Stock" }]

// Then use it in data tools
marketData({ codes: ["GARAN"], fields: ["l", "C", "v"] })
```

### Field Codes

Many tools accept field arrays using short codes. The most common ones:

| Short Code | Meaning |
|---|---|
| `l` | Last price |
| `C` | Daily change % |
| `v` | Volume |
| `h` | High |
| `o` | Open |
| `c` | Close |
| `tV` | Total volume |
| `E` | Symbol code |

### Historical Data

Use `historicalLast` for quick recent-period analysis, `historicalFromTo` for specific date ranges. Period values: `1m`, `5m`, `15m`, `30m`, `1h`, `1d`, `1w`, `1M`.

```
// Last 30 daily candles
historicalLast({ code: "THYAO", period: "1d", count: 30 })

// Date range
historicalFromTo({ code: "THYAO", period: "1d", from: "2024-01-01", to: "2024-12-31" })
```

### Technical Indicators

Use `indicatorLast` or `indicatorFromTo` for computed indicators. Use `technicalChart` to get a rendered chart image. Common indicator names: `RSI`, `MACD`, `BollingerBands`, `SMA`, `EMA`.

### Financial Statements

Always check `financialStatementDates` first to know which reporting periods are available before calling `balanceSheets`, `incomeStatements`, or `cashFlows`.

### Stock Screener

`stockScreener` is powerful but can return large result sets — use `limit` and `sort` parameters to constrain output. Combine with `marketData` for enriched results.

## Common Workflows

### Workflow 1: Quick Stock Overview

```
// 1. Get real-time snapshot
marketData({ codes: ["GARAN", "THYAO", "ASELS"], fields: ["l", "C", "v", "h", "o"] })

// 2. Get company info
companyInfos({ codes: ["GARAN"] })

// 3. Get latest news
news({ codes: ["GARAN"], limit: 5 })
```

### Workflow 2: Technical Analysis Deep Dive

```
// 1. Get historical candles
historicalLast({ code: "THYAO", period: "1d", count: 90 })

// 2. Get RSI + MACD indicators
indicatorLast({ code: "THYAO", period: "1d", indicators: ["RSI", "MACD"], count: 30 })

// 3. Render technical chart
technicalChart({ code: "THYAO", period: "1d", indicators: ["RSI", "MACD"] })

// 4. Get price analysis summary
priceAnalysis({ code: "THYAO" })
```

### Workflow 3: Fundamental Analysis

```
// 1. Check available reporting periods
financialStatementDates({ code: "GARAN" })

// 2. Pull financial statements
balanceSheets({ code: "GARAN", period: "2024Q3" })
incomeStatements({ code: "GARAN", period: "2024Q3" })
cashFlows({ code: "GARAN", period: "2024Q3" })

// 3. Get quarterly ratios
lastQuarterRatios({ code: "GARAN" })

// 4. Get analyst forecasts
forecastAverages({ code: "GARAN" })
```

### Workflow 4: Market Screening

```
// 1. Screen for high-volume gainers
stockScreener({
  filters: { changePercent: { min: 3 }, volume: { min: 1000000 } },
  sort: "C",
  sortDir: "DESC",
  limit: 20
})

// 2. Get full snapshot for results
marketData({ codes: ["GARAN", "THYAO", ...], fields: ["l", "C", "v", "tV"] })

// 3. View heatmap
heatMap({ index: "BIST100" })
```

### Workflow 5: Broker & Investor Analysis

```
// 1. Latest settlement data
settlementLast({ code: "THYAO" })

// 2. Investor distribution
akdAt({ code: "THYAO", date: "2024-12-31" })

// 3. Short sales volume
shortSalesAggregateVolume({ code: "THYAO", from: "2024-01-01", to: "2024-12-31" })

// 4. Portfolio changes by broker
portfolioUpdates({ broker: "YATIRIM" })
```

### Workflow 6: IPO & Corporate Events

```
// 1. Upcoming public offerings
publicOfferingCalendar({})

// 2. All offerings list
publicOfferingAll({})

// 3. Specific offering details
publicOfferingDetail({ code: "NEWSTOCK" })

// 4. Future stock splits
futureSplit({})

// 5. Dividend champions
dividendChamps({})
```

## Tool Reference

| Tool | Description |
|---|---|
| `searchSymbol` | Search symbol codes by company name or ticker |
| `symbolSearchFlex` | Advanced multi-filter symbol search |
| `symbolsByIndex` | List all symbols in an index (e.g., BIST100) |
| `marketData` | Real-time snapshot with custom fields |
| `depths` | Order book depth (bid/ask levels) |
| `tickLast` | Latest N tick records |
| `tickAtLast` | Tick data from a specific timestamp |
| `supplyDemandLastMinutes` | Supply/demand balance last N minutes |
| `intradayFromTo` | Intraday OHLCV bars for date range |
| `historicalLast` | Last N OHLCV candles |
| `historicalFromTo` | OHLCV candles for date range |
| `indicatorLast` | Last N values of technical indicators |
| `indicatorFromTo` | Technical indicator values for date range |
| `priceAnalysis` | Comprehensive price level analysis |
| `heatMap` | Visual heatmap of index performance |
| `chart` | Rendered OHLCV price chart image |
| `technicalChart` | Chart with overlaid technical indicators |
| `statistic` | Market statistics and aggregates |
| `changeStatisticsMulti` | Change stats for multiple symbols |
| `stockChangeDistribution` | Distribution of gainers/losers |
| `stockScreener` | Multi-criteria stock screening |
| `stockAnalysis` | AI-driven stock analysis summary |
| `companyInfos` | Company profile and sector info |
| `balanceSheets` | Balance sheet data by period |
| `incomeStatements` | Income statement data by period |
| `cashFlows` | Cash flow statement by period |
| `financialStatementDates` | Available reporting periods |
| `lastQuarterRatios` | Latest quarterly financial ratios |
| `quarterRatioMulti` | Quarterly ratios for multiple symbols |
| `fundamentalAnalysisLast` | Latest fundamental analysis |
| `forecastAverages` | Consensus analyst forecasts |
| `forecastByBrokerOrSymbol` | Broker-level forecast breakdown |
| `forecastHistory` | Historical forecast tracking |
| `news` | Market and company news |
| `economicCalendar` | Economic events and data releases |
| `holidays` | Market holiday calendar |
| `splitByCode` | Stock split history for a symbol |
| `splitFromTo` | Stock splits in a date range |
| `futureSplit` | Announced upcoming stock splits |
| `dividendChamps` | High dividend yield stocks |
| `kapFundDetails` | KAP fund disclosure details |
| `publicOfferingAll` | All public offerings list |
| `publicOfferingCalendar` | Upcoming IPO/offering calendar |
| `publicOfferingDetail` | Detailed offering information |
| `specialTransaction` | Special block/cross transactions |
| `newBusinessRelation` | New business relationship announcements |
| `nonCurrentAssetPurchase` | Fixed asset purchase disclosures |
| `nonCurrentAssetSale` | Fixed asset sale disclosures |
| `brokerDefinitions` | Broker reference data |
| `settlementAt` | Settlement data at specific date |
| `settlementLast` | Latest settlement summary |
| `settlementRatioTopBottom` | Top/bottom brokers by settlement ratio |
| `shortSalesAggregateVolume` | Aggregate short sales volume |
| `shortSalesBulletinAt` | Short sales bulletin at date |
| `akdAt` | Investor distribution at date |
| `portfolioAverages` | Average portfolio cost levels |
| `portfolioListByBrokerOrSymbol` | Portfolio positions by broker or symbol |
| `portfolioUpdates` | Recent portfolio change events |
| `liquidity` | Liquidity metrics |
| `transaction` | Transaction/trade data |

## Configuration

**Authentication Required**: ForInvest (Foreks Pass) account credentials

**Setup Steps:**

1. Visit [https://forinvest.com](https://forinvest.com) to create or log in to your account
2. Ensure your subscription includes MCP/API data access
3. Install this power in Kiro — it will prompt you to authenticate via OAuth
4. You will be redirected to the ForInvest login page to authorize the connection
5. Once authorized, Kiro will receive a bearer token valid for your session

**MCP Configuration:**

```json
{
  "mcpServers": {
    "forinvest": {
      "url": "https://mcp.forinvest.com/mcp",
      "authorizationUrl": "https://mcp.forinvest.com/authorize",
      "tokenUrl": "https://mcp.forinvest.com/oauth/token",
      "registrationUrl": "https://mcp.forinvest.com/oauth/register"
    }
  }
}
```

## Troubleshooting

### Error: "Unauthorized" / 401

**Cause:** Missing or expired bearer token  
**Solution:**
1. Re-authenticate through the Kiro Powers UI
2. Ensure your ForInvest subscription is active at [https://forinvest.com](https://forinvest.com)
3. Check that you're not using a development/test token in production

### Error: "No data found"

**Cause:** Symbol code incorrect, market closed, or data not available for the period  
**Solution:**
1. Use `searchSymbol` to verify the exact symbol code
2. Check market hours (BIST: 10:00–18:00 Istanbul time)
3. For historical data, verify the date range with `financialStatementDates`

### Error: "Symbol not found"

**Cause:** Symbol code typo or delisted instrument  
**Solution:**
1. Run `searchSymbol({ key: "company name" })` to find the correct code
2. Try `symbolSearchFlex` for more advanced filtering
3. Check if the instrument is still actively traded

### Tool returns empty results for screener

**Cause:** Filter criteria too restrictive  
**Solution:**
1. Relax numeric filters (reduce min thresholds)
2. Remove optional filters one at a time
3. Check that the market has sufficient volume on the query date

### Chart not rendering

**Cause:** Insufficient historical data for the requested period  
**Solution:**
1. Reduce the number of candles requested
2. Switch to a longer timeframe (e.g., `1d` instead of `1m`)
3. Verify the symbol has data for the selected period using `historicalLast`

## Tips

1. **Always search first** — use `searchSymbol` before any data tool if unsure of the exact code
2. **Batch market data** — `marketData` accepts multiple codes in one call, minimizing round trips
3. **Use period shortcuts** — `historicalLast` is faster for recent data than `historicalFromTo`
4. **Heatmap for context** — run `heatMap` to quickly visualize sector performance before deep-diving
5. **Combine screener + snapshot** — use `stockScreener` to find candidates, then `marketData` for enrichment
6. **Check holidays** — call `holidays` before scheduling any time-sensitive market queries
7. **Forecasts need context** — always pair `forecastAverages` with `forecastHistory` for trend context

## Resources

- [ForInvest Website](https://forinvest.com)
- [MCP Server Documentation](https://mcp.forinvest.com/docs.html)
- [Foreks Pass (Authentication)](https://pass.foreks.com)
- [BIST (Borsa İstanbul)](https://www.borsaistanbul.com)
- [MCP Endpoint](https://mcp.forinvest.com/mcp)

## License and Support

This power integrates with the ForInvest MCP Server (Proprietary).

- [Privacy Policy](https://forinvest.com/privacy)
- [Support](mailto:support@forinvest.com)
- [Documentation](https://mcp.forinvest.com/docs.html)
