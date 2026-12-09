# 📊 Equity Research & Valuation: Hindustan Unilever Limited (NSE: HINDUNILVR)

> **Executive Summary:** An institutional-grade financial analysis and intrinsic/relative valuation of **Hindustan Unilever Limited (HUL)**—India's largest FMCG company. Built dynamically from raw historical statements to evaluate whether HUL's market price of **₹1,845** is justified by its cash-generating fundamentals or driven by sector quality premiums.

---

## 🎯 Investment Thesis & Valuation Football Field

| Valuation Methodology | Key Metric / Assumption | Implied Share Price | Upside / (Downside) vs. CMP (₹1,845) | Valuation Verdict |
| :--- | :--- | :---: | :---: | :--- |
| **DCF (Normal Year)** | WACC: `9.16%` \| Terminal Growth: `6.00%` | **₹1,443** | `-21.8%` | 🔴 **Trades at a Premium** |
| **DCF (Mid-Year Conv.)** | WACC: `9.16%` \| Terminal Growth: `6.00%` | **₹1,464** | `-20.7%` | 🔴 **Trades at a Premium** |
| **Trading Comps (EV/EBIT)** | Peer Median: `35.47x` | **₹1,869** | `+1.3%` | 🟢 **Undervalued vs. Peers** |
| **Trading Comps (EV/EBITDA)** | Peer Median: `35.05x` | **₹1,958** | `+6.1%` | 🟢 **Undervalued vs. Peers** |
| **Trading Comps (EV/Rev)** | Peer Median: `7.81x` | **₹1,997** | `+8.2%` | 🟢 **Undervalued vs. Peers** |
| **Trading Comps (P/E)** | Peer Median: `47.23x` | **₹2,894** | `+56.9%` | 🟢 **Undervalued vs. Peers** |

### 💡 Key Analytical Takeaway
* **Intrinsic vs. Relative Divergence:** While HUL trades at a **~21% premium** to its intrinsic DCF value (reflecting conservative terminal growth assumptions against high-certainty cash flows), it trades at a **discount to Indian FMCG peers** (Nestlé India, Varun Beverages, Britannia) across all major EV and Earnings multiples.

---

## 🛠️ Financial Modeling Architecture & Skills Demonstrated

This repository contains a **10-tab dynamic Excel workbook** (`Hindustan Unilever Limited.xlsx`) structured to institutional modeling standards:

1. **Discounted Cash Flow (DCF) Modeling (`DCF Model`):**
   * 10-year explicit Unlevered Free Cash Flow (FCFF) projection incorporating working capital dynamics ($\Delta \text{NWC}$), CapEx schedules, and fade-down growth rates.
   * **Both Normal-Year & Mid-Year Discounting Conventions** to accurately capture intra-year cash flow timing.
   * **Two-Way Sensitivity Matrices:** Dynamic data tables stress-testing share price sensitivity across WACC (`9.10% – 11.50%`) and Terminal Growth (`6.00% – 9.00%`).
2. **Cost of Capital & Regression Beta (`BETA Calculation`):**
   * Bottom-up WACC computation (`9.16%`) utilizing bottom-up regression Beta (`0.68`), 10-Year Indian Sovereign Bond Yield (`7.29%`), and Equity Risk Premium (`9.91%` expected market return).
3. **Comparable Company Analysis (`COMP Analysis`):**
   * Benchmarking HUL against top-tier Indian FMCG peers (*ITC, Nestlé India, Varun Beverages, Britannia Industries*) using Quartile, Median, and Mean statistical spreads.
4. **Financial Statement & DuPont Analysis (`Ratio Analysis`, `DuPont Model`, `Common Size Statement`):**
   * Multi-year historical normalization, vertical/horizontal common-size decomposition, liquidity/solvency ratios, and 3-step/5-step **DuPont ROE decomposition** to isolate margin, asset turnover, and leverage drivers.
   ---

## ⚠️ Disclaimer
*This financial model and analysis were built strictly for educational, equity research demonstration, and portfolio purposes. All figures are based on historical filings and market consensus estimates at the time of modeling and do not constitute investment advice.*
