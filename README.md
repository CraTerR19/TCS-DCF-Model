# TCS DCF Valuation

I'm a student of FCC VJTI, learning financial modelling, and this is my attempt at valuing Tata Consultancy Services (TCS) with a discounted cash flow (DCF) model in Excel.

Since I'm still learning, there may be mistakes in the numbers, formulas or assumptions. If you spot one, please open an issue or let me know. I'd be glad to learn from it.

Valuation date: 31 March 2026. Figures are in ₹ crore, except per-share data.

I welcome constructive feedback and use missteps to refine my approach and grow.

## Result

| Metric | Value |
|---|---|
| Intrinsic value per share | ₹1,581 |
| Market price (30 March 2026) | ₹2,358.90 |
| Implied downside | 32.98% |
| WACC | 14.51% |
| Terminal growth | 4% |

On my assumptions, the market price is well above what the model estimates. This doesn't mean the market is wrong. A different WACC or growth rate gives a different answer.

## How I built it

1. Collected TCS financials for FY2022 to FY2026.
2. Worked out past ratios such as revenue growth, EBIT margin, tax rate, capex and working capital.
3. Used those ratios as a guide to forecast FY2027 to FY2031.
4. Calculated free cash flow to the firm: EBIT × (1 − tax rate) + D&A − capex − change in working capital.
5. Estimated WACC, using CAPM for the cost of equity.
6. Discounted the cash flows and added a terminal value using the Gordon Growth method.
7. Adjusted for cash, investments, bank deposits, debt and non-controlling interest, then divided by the number of shares.

## What's in the file

| Sheet | Contents |
|---|---|
| Cover | Summary and key assumptions |
| Historical | Past financials and historical free cash flow |
| Assumptions | Past ratios and forecast inputs |
| Forecast | Five-year projections |
| WACC | Cost of equity, cost of debt and capital structure |
| DCF | Discounting, terminal value and value per share |
| Sensitivity | Value per share at different WACC and growth rates |

## Key assumptions

| Item | Assumption |
|---|---|
| Revenue growth | 6% to 7% |
| EBIT margin | 24.8% to 25% |
| Tax rate | 25% |
| D&A | 2.1% of revenue |
| Capex | 1.5% of revenue |
| Core operating working capital | 16.5% of revenue |
| Risk-free rate | 7% |
| Beta | 1.09 |
| Equity risk premium | 7% |

## Limitations

- The result changes a lot with WACC and terminal growth.
- Terminal value is about 63% of enterprise value, so long-term assumptions matter a lot.
- The forecast is based on my own judgement of past trends.
- Some inputs are entered by hand, so please check them against TCS annual reports before relying on them.
- It is a single valuation method, with no comparison to peer companies.

## Disclaimer

This project is only for learning. It is not investment advice, and I am not a financial advisor. I'm not connected with TCS.
