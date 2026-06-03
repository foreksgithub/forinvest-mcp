---
inclusion: manual
---

# Broker & Investor Data Workflows

Detailed guidance for analyzing broker activity, settlement data, short sales, and investor distribution using ForInvest tools.

## Settlement Data

Settlement data shows how shares are being transferred between brokers, indicating institutional activity.

```
// Latest settlement summary for a stock
settlementLast({ code: "THYAO" })

// Settlement data at a specific date
settlementAt({ code: "THYAO", date: "2024-12-15" })

// Top/bottom brokers by settlement ratio
settlementRatioTopBottom({ code: "THYAO", top: 5 })
```

---

## Short Sales Surveillance

```
// Aggregate short sales volume over a period
shortSalesAggregateVolume({ code: "THYAO", from: "2024-01-01", to: "2024-12-31" })

// Short sales bulletin at a specific date
shortSalesBulletinAt({ code: "THYAO", date: "2024-12-15" })
```

**Interpretation tips:**
- Rising aggregate short volume → increasing bearish bets
- Compare short volume to total traded volume (`marketData` with `tV`) to get short ratio

---

## Investor Distribution (AKD)

Shows the breakdown of retail vs institutional vs foreign investor holdings.

```
// Investor distribution at a specific date
akdAt({ code: "THYAO", date: "2024-12-31" })
```

---

## Portfolio & Broker Activity

```
// Portfolio positions for a specific broker
portfolioListByBrokerOrSymbol({ broker: "YATIRIM" })

// Portfolio positions for a specific symbol
portfolioListByBrokerOrSymbol({ code: "THYAO" })

// Recent portfolio change events (buy/sell activity)
portfolioUpdates({ broker: "GARANTI" })

// Average cost levels across brokers
portfolioAverages({ code: "THYAO" })
```

---

## Broker Reference Data

```
// Full broker definitions (names, codes, types)
brokerDefinitions({})
```

---

## Liquidity Analysis

```
// Liquidity metrics for a symbol
liquidity({ code: "THYAO" })
```

---

## Typical Broker Activity Analysis Workflow

```
// 1. Who is buying/selling?
settlementLast({ code: "THYAO" })

// 2. Is there short pressure?
shortSalesAggregateVolume({ code: "THYAO", from: "2024-11-01", to: "2024-12-31" })

// 3. Who holds the stock?
akdAt({ code: "THYAO", date: "2024-12-31" })

// 4. What are portfolios doing?
portfolioUpdates({ code: "THYAO" })

// 5. Cross-reference with price action
historicalLast({ code: "THYAO", period: "1d", count: 30 })
```

---

## Tips

1. **Date format**: Always use `YYYY-MM-DD` for date parameters
2. **Broker codes**: Use `brokerDefinitions` to look up valid broker codes before filtering
3. **Combining data**: Pair settlement data with price action to identify distribution/accumulation phases
4. **Short interest**: High short volume relative to float can signal squeeze potential or continued weakness
