[README.md](https://github.com/user-attachments/files/28425511/README.md)
# Macro Scenario Simulator
### A Multi-Factor Sector Rotation & Market Direction Framework

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Framework: Heuristic](https://img.shields.io/badge/Framework-Heuristic%20Scenario%20Analysis-orange.svg)]()
[![Status: Research Tool](https://img.shields.io/badge/Status-Research%20Tool-green.svg)]()
[![Year: 2026](https://img.shields.io/badge/Regime-2026%20Market%20Framework-lightgrey.svg)]()

> **Disclaimer:** This is a qualitative scenario analysis and decision-support tool. It is not a predictive trading model, does not constitute financial advice, and makes no claims of statistical precision. It is designed to structure analytical thinking about macro regime shifts and sector rotation dynamics.

---

## Overview

The **Macro Scenario Simulator** is an interactive, browser-based analytical framework that synthesizes 30+ macroeconomic, geopolitical, commodity, and financial market variables into a composite market direction signal. It is designed for economists, strategists, and researchers who want to systematically explore "what-if" scenarios across complex, interconnected macro regimes.

The framework was developed in the context of the **2026 Great Sector Rotation** — a period characterized by a dramatic capital reallocation from legacy SaaS/software ("SaaSpocalypse") into energy, industrials, materials, and AI infrastructure, driven by a convergence of AI disruption, Middle East conflict, China economic uncertainty, and persistent inflation.

### Key question this tool addresses

> *Given current readings across macro, geopolitics, commodities, and sector flows — what is the probable directional bias of broad equity markets, and which sectors are gaining vs. losing institutional money?*

---

## Features

- **30+ adjustable input sliders** across 8 analytical modules
- **Weighted composite score** (0–100) with directional verdict
- **Per-module sub-scores** with color-coded signal strength
- **Live sector direction map** for 10 equity sectors
- **Asset signal dashboard** — Gold, Silver, Bitcoin risk sentiment indicators
- **Reversal risk engine** — auto-detects scenarios that could rapidly flip the market direction
- **Scenario history log** — compare multiple runs side by side
- **Signal weight transparency table** — full methodology visible in-app

---

## The 8 Analytical Modules

| Module | Weight | Variables |
|---|---|---|
| Macro | 20% | Oil (Brent), Fed funds rate, CPI, 10-yr Treasury yield, VIX |
| Sector flows | 18% | Energy/SaaS/Semis YTD, Value-Growth ratio, cyclical inflow share |
| China economy | 15% | GDP growth, PMI, USD/CNY, trade tension, stimulus confidence |
| Precious metals | 12% | Gold price & momentum, Silver price, Gold/Silver ratio |
| Russia / Ukraine | 12% | Conflict intensity, EU energy risk, NATO spending, sanctions, ceasefire probability |
| AI infrastructure | 10% | AI capex conviction, semiconductor trend |
| Crypto / Risk appetite | 8% | Bitcoin price, 30-day momentum |
| SaaS recovery | 5% | SaaS recovery signal, IGV ETF YTD |

> **Weight rationale:** Weights reflect the 2026 macro regime, where geopolitical premium (Iran + Russia) and commodity/energy dynamics have displaced software/growth as the primary market drivers. Weights are documented in `docs/METHODOLOGY.md` and are subject to regime-dependent revision.

---

## Scenario Library

The following pre-set scenarios demonstrate the tool's analytical use cases:

### Scenario A — Current baseline (May 2026)
Oil $105, Fed 3.5%, Iran 8/10, Russia 6/10, Gold $3,200, BTC $105K, China GDP 4.5%
→ **Result: Cautiously Bullish (score ~58)** — Cyclical rotation intact, SaaS structurally weak

### Scenario B — Iran ceasefire
Oil drops to $72, Iran 1/10, EU energy risk 3/10
→ **Result: Neutral/Mixed (score ~44)** — Energy collapses, consumer discretionary recovers, net neutral

### Scenario C — China hard landing
China GDP 2.8%, PMI 45, USD/CNY 7.9, trade tension 9/10
→ **Result: Bearish (score ~29)** — Global demand destruction, materials and industrials collapse

### Scenario D — Fed pivot (50bp surprise cut)
Fed rate drops to 2.5%, T10 drops to 3.2%
→ **Result: Strongly Bullish (score ~71)** — Growth multiples re-expand, SaaS bounces +15-20%

### Scenario E — AI efficiency breakthrough
AI capex confidence 2/10, semiconductors -20% YTD
→ **Result: Cautiously Bearish (score ~36)** — Entire AI infra thesis unwinds, utilities and materials lose catalyst

---

## Methodology Notes

### What this tool is

A **structured scenario analysis framework** that applies heuristic weights to macro indicators to produce a directional market bias signal. It is analogous to a weighted scoring model used in qualitative strategic analysis — similar in spirit to models used by macro strategists at institutions like State Street, Morgan Stanley, and Goldman Sachs for scenario planning, not algorithmic trading.

### What this tool is not

- A statistical forecasting model (no regression, no ML)
- A backtested trading signal generator
- A substitute for quantitative risk models (VAR, factor models)

### Scoring function design

Each module produces a score on a 0–100 scale where:
- **0–39** = Bearish / Risk-off
- **40–52** = Neutral / Mixed
- **53–69** = Bullish
- **70–100** = Strongly Bullish

Scoring functions are **linear approximations** within plausible variable ranges. Known limitation: real macro relationships are nonlinear and regime-dependent. This is a deliberate design choice to keep the model interpretable and auditable rather than opaque.

### Mixing ordinal and cardinal inputs

Some inputs are cardinal (e.g. oil price in USD/bbl, gold price in USD/oz) while others are ordinal (e.g. Iran conflict intensity 0–10). All are normalized to the 0–100 module score scale via linear transformation. The normalization parameters are documented in `docs/METHODOLOGY.md`.

---

## Repository Structure

```
macro-scenario-simulator/
├── README.md                    ← This file
├── LICENSE                      ← MIT License
├── index.html                   ← Standalone interactive app (no build required)
├── docs/
│   ├── METHODOLOGY.md           ← Full variable scoring logic and weight rationale
│   ├── SCENARIO_LIBRARY.md      ← Extended scenario documentation
│   └── DATA_SOURCES.md          ← Where to obtain real-time input data
└── assets/
    └── screenshots/             ← UI screenshots for documentation
```

---

## Usage

This tool runs entirely in the browser with no dependencies or build step required.

```bash
git clone https://github.com/YOUR_USERNAME/macro-scenario-simulator.git
cd macro-scenario-simulator
open index.html   # or serve with any static server
```

Or use directly via GitHub Pages at: `https://YOUR_USERNAME.github.io/macro-scenario-simulator`

---

## Data Sources for Real-Time Inputs

| Variable | Source |
|---|---|
| Brent crude oil | [EIA](https://www.eia.gov/) / [TradingEconomics](https://tradingeconomics.com/) |
| Fed funds rate | [Federal Reserve](https://www.federalreserve.gov/) |
| CPI / inflation | [BLS](https://www.bls.gov/) |
| Treasury yields | [US Treasury](https://home.treasury.gov/) |
| VIX | [CBOE](https://www.cboe.com/tradable_products/vix/) |
| Sector ETF YTD | [State Street SPDR](https://www.ssga.com/us/en/intermediary/etfs/funds/spdr-sp-500-etf-trust-spy) |
| Gold / Silver | [Kitco](https://www.kitco.com/) |
| Bitcoin | [CoinGecko](https://www.coingecko.com/) |
| China GDP / PMI | [NBS China](https://www.stats.gov.cn/english/) / [Caixin PMI](https://www.caixinglobal.com/pmi/) |
| USD/CNY | [PBOC](http://www.pbc.gov.cn/english/) |
| Russia conflict data | [ACLED](https://acleddata.com/) |

---

## Academic Context

This tool was developed in the context of analyzing the **2026 Great Sector Rotation**, a structural market shift documented by:

- State Street Investment Management — *"Markets send signals: ETF flows show where investors are headed"* (Feb 2026)
- Morgan Stanley Research — *"AI Market Trends 2026: Global Investment, Risks, and Buildout"* (Mar 2026)
- Morningstar — *"The Big 2026 Sector Rotation as AI Disrupts the Disruptors"* (Feb 2026)
- Nasdaq Equity Surveillance — *"Inside the Tech Pullback: Key Drivers and Market Reactions"* (Feb 2026)

The framework is particularly calibrated to analyze:

1. **The SaaSpocalypse** — collapse of per-seat SaaS pricing models under agentic AI pressure
2. **The Energy dual-catalyst** — AI power demand converging with Middle East geopolitical risk premium
3. **The China uncertainty premium** — structural slowdown vs. stimulus response interplay
4. **The Russia-Ukraine macro overhang** — EU energy security, NATO defense spending, ceasefire optionality

---

## Limitations & Future Work

### Known limitations

1. **No backtesting** — weights have not been validated against historical regime transitions
2. **Linear scoring** — real macro relationships are nonlinear; this is a deliberate interpretability trade-off
3. **Static weights** — regime-optimal weights would shift (e.g. 2020 Covid regime vs. 2022 inflation regime vs. 2026 rotation regime)
4. **No confidence intervals** — the composite score is a point estimate; uncertainty bands would improve rigor
5. **Lag-insensitive** — different variables lead/lag markets by different horizons (e.g. PMI leads 3–6 months, VIX is coincident)

### Potential extensions

- [ ] Historical backtesting module against S&P 500 sector ETF returns
- [ ] Regime-switching weight sets (inflation regime, deflation regime, geopolitical risk regime)
- [ ] Monte Carlo confidence bands on composite score
- [ ] API integration for live data feeds (Fed, EIA, Kitco, CoinGecko)
- [ ] Export to CSV / PDF report

---

## Author

**Shahrokh Babaei Omalie**
Senior Engineer & Independent Economic Researcher
Thornhill, Ontario, Canada

Background: 20+ years in Nokia carrier-grade 5G/EPC Packet Core engineering (Bell Mobility, TELUS, SaskTel, Freedom Mobile, AT&T). Independent research focus: macro-economic regime analysis, sector rotation frameworks, Canadian real estate market dynamics, and AI-driven disruption economics.

GitHub: [@shahrokh13531354](https://github.com/YOUR_USERNAME)
---

## License

MIT License — see [LICENSE](LICENSE) for details. Free to use, adapt, and build upon with attribution.

---

*"The market is not a prediction machine — it is a discounting machine. This tool helps you ask better questions about what is already being discounted."*
