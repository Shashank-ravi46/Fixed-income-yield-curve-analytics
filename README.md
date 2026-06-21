Fixed Income Yield Curve Analytics

Python-based yield curve construction and fixed income risk engine
covering both the US Treasury and UK Gilt markets.

Built as part of an MSc Economics & Finance portfolio at King's College London.

---

## What This Project Does

Constructs zero-coupon spot curves, instantaneous forward curves,
and par yield curves from live market data. Computes duration, convexity,
DV01, and scenario P&L for a multi-bond portfolio under parallel and
non-parallel yield curve shocks.

---

## Markets Covered

| Feature                  | US Treasury              | UK Gilt                        |
|--------------------------|--------------------------|--------------------------------|
| Data Source              | FRED API                 | Bank of England Stats DB       |
| Compounding Convention   | Semi-annual              | Continuously compounded (BoE)  |
| Risk-Free Reference      | SOFR                     | SONIA                          |
| Curve Methodology        | Bootstrapping (par → ZC) | BoE Anderson-Sleath + Bootstrap|
| Maturities               | 1M → 30Y                 | 1Y → 30Y                       |
| Scenario Events          | Fed hiking cycle         | Mini-Budget Sep 2022 replay    |

---

## Key Outputs

- Par yield, zero-coupon spot, and instantaneous forward curves
- Duration ladder and DV01 by bond (matplotlib)
- Scenario P&L heatmap across 10 rate shock scenarios (Plotly)
- Animated historical yield curve 2000–2026 (Plotly)
- Excel risk tearsheet with conditional formatting

---

## Skills Demonstrated

Python · pandas · scipy · Plotly · FRED API · BoE data ·
Fixed income mathematics · Duration/Convexity · DV01 ·
Yield curve bootstrapping · Scenario analysis · openpyxl

---

## How to Run

Open either notebook in Google Colab.
US notebook: requires a free FRED API key (fred.stlouisfed.org).
UK notebook: runs fully on synthetic data if BoE is unavailable.
