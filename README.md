# Trade Performance & Risk Analytics Dashboard (Excel)

A trade-level analytics model that turns a simple record of trades, exits and daily account values into performance, risk and benchmark-relative metrics.

I built it from my own discretionary trading record to answer one question with data instead of memory: **what is actually working, and what is it costing me in risk?**

![Dashboard](images/dashboard.png)

> **Sample data only.** The workbook in this repo contains 300 imaginary trades on a $100,000 starting account. No real trades, prices or account values are included.

---

## What it does

- **Trade-level analysis:** R-multiples, win rate, average win vs. average loss, payoff ratio, profit factor and expectancy, calculated per trade and in aggregate.
- **Risk measurement:** risk per trade as a share of the portfolio, position size, open risk, account usage, and max drawdown (net liquidity, realized capital and trade P/L).
- **Risk-adjusted performance:** Sharpe ratio from daily returns with an adjustable risk-free rate, annualized return and volatility.
- **Benchmark comparison:** monthly and cumulative returns vs. SPY and QQQ, pulled automatically with Excel's `STOCKHISTORY` function.
- **Time views:** monthly stats (trades closed, win rate, expectancy, hold periods) and month-end capital built from daily account values.
- **Distribution and bucket analysis:** R-multiple histogram and expectancy by risk bucket.
- **Single-trade drill-down:** pick a trade ID and see its full timeline, partial exits, and per-leg P/L and R contribution.
- **Position-size calculator:** shares to buy from entry, stop, max risk and max position size.
- **Built-in data checks:** a `Checks` sheet flags duplicate IDs, exits dated before entry, exits larger than the position, missing capital rows, and realized capital that does not reconcile to the trade log.

## Screenshots

**Portfolio statistics:** risk metrics, Sharpe ratio and profit factor, each with a plain-language note beside it.

![Portfolio Stats](images/portfolio-stats.png)

**Expectancy by risk bucket:** a conviction-sizing check, not a "risk more, make more" claim.

![Risk Buckets](images/risk-buckets.png)

**Trade Analyzer:** pick any trade ID to see its full timeline, partial exits, and P/L and R per leg.

![Trade Analyzer](images/trade-analyzer.png)

## Workbook structure

| Sheet | Purpose |
|---|---|
| `README`, `Methodology` | How to use the file and how each metric is defined |
| `Trade Log`, `Exits`, `Daily Capital` | The three input sheets (one row per trade, per exit, per day) |
| `Portfolio Stats` | Headline statistics, drawdown, Sharpe ratio, profit factor, fees |
| `Dashboard` | Capital curves and per-trade charts |
| `Monthly Stats`, `Monthly Capital`, `Monthly Benchmark` | Month-by-month results and benchmark comparison |
| `Risk Buckets`, `R Histogram` | Expectancy by risk level and R-multiple distribution |
| `Trade Analyzer` | Drill-down on a single trade |
| `Share Calculator` | Position sizing from entry, stop and risk limits |
| `Benchmark Data` | SPY / QQQ daily data (`STOCKHISTORY`) |
| `Checks` | Data validation and reconciliation |

## Why the monthly and risk-bucket views exist

Expectancy is shown by month and by risk bucket as a **diagnostic, not a rule**.

- **By month:** market environments change, and a given strategy tends to perform better in some environments than others. Viewing results by month shows which conditions an approach suits.
- **By risk bucket:** this is **not** a "risk more, make more" table. Position risk is a deliberate sizing choice, typically larger on higher-conviction setups where an experienced trader has identified discretionary factors that improve the odds of winning and the expected R. The table tests that conviction: do the higher-risk buckets actually pay more per unit of risk, or is size running ahead of edge? Small buckets are noisy, and sizing up without a demonstrated edge only increases losses.

## Files

| File | Description |
|---|---|
| [`files/trade-journal-dashboard-SAMPLE.xlsx`](files/trade-journal-dashboard-SAMPLE.xlsx) | Fully populated with imaginary data, so every chart and metric is visible |
| [`files/trade-journal-dashboard-BLANK.xlsx`](files/trade-journal-dashboard-BLANK.xlsx) | Empty template for your own data |

## How to use the blank template

1. Download the BLANK file and open it in **Microsoft Excel 365** (Windows or Mac). Click **Enable Editing**.
2. Set **Starting Capital** on the `Portfolio Stats` sheet. It is pre-set to $100,000 so the formulas have a base.
3. Enter one row per trade in `Trade Log` (columns A to I: ID, ticker, type, direction, entry date, last exit date, shares, stop, entry price).
4. Enter one row per exit in `Exits` (trade ID, date, price, shares). Partial exits get one row each.
5. Enter one row per market day in `Daily Capital` (date, net liquidity, realized capital, and any deposit or withdrawal).
6. Check the `Checks` sheet. Everything else updates automatically.

## Requirements and limitations

- The SPY/QQQ benchmark uses `STOCKHISTORY`, which needs **Microsoft 365**. Other spreadsheet apps will show the benchmark columns as blank, but everything else still calculates.
- Daily Capital needs one row per market day for the benchmark rows to line up. The `Checks` sheet reports any mismatch.
- Inputs are entered by hand. There is no broker import.
- Statistics from a small number of trades are noisy. Treat the outputs as a measurement tool, not a forecast.

## Skills demonstrated

Excel (structured inputs, lookups, dynamic arrays, charts, data validation), financial performance measurement (R-multiples, expectancy, drawdown, Sharpe ratio, benchmark-relative returns), data-quality controls and reconciliation, and documentation.

## How this was built

This started as my own trading journal, built without AI, to track my live trades. The metrics, definitions and structure come from what I wanted to measure about my own trading.

I later used Claude (Anthropic's AI assistant) to make it more robust. It mainly helped me write the more complex formulas for metrics I had already specified but did not yet know how to build. It also gave a few suggestions on what to add or reframe, and on organizing the data more cleanly, for example moving exits to their own tab keyed by Trade ID instead of spreading them across the same row as the trade entry. I reviewed every formula in the workbook, and the `Checks` sheet reconciles the results back to the trade log.

## Planned extensions

Excel is the right tool at this data size. The extensions below add things a spreadsheet does not do well:

- Automated import from broker statements, instead of manual entry
- Independent validation of the Excel metrics in Python
- Statistical testing of expectancy (confidence intervals, simulation) to show how noisy small samples are
- A Power BI report for browser-based, interactive viewing and filtering without opening the workbook

## Disclaimer

For analysis and education only. Nothing here is investment advice. Sample figures are fictional.
