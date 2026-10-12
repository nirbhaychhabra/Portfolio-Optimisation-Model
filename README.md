# Markowitz Mean-Variance Portfolio Optimization & Efficient Frontier Model

[![Excel Quantitative Modeling](https://img.shields.io/badge/Excel-Quantitative%20Finance-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)](https://github.com/nirbhaychhabra/Portfolio-Optimisation-Model)
[![Modern Portfolio Theory](https://img.shields.io/badge/Framework-Modern%20Portfolio%20Theory-blue?style=for-the-badge)](https://github.com/nirbhaychhabra/Portfolio-Optimisation-Model)
[![Solver](https://img.shields.io/badge/Optimization-Excel%20Solver-0284C7?style=for-the-badge)](https://github.com/nirbhaychhabra/Portfolio-Optimisation-Model)

**Author:** Nirbhay Chhabra  
*Luther College — Accounting & Data Science (150-Credit CPA Track | Class of 2028)*  
[LinkedIn Profile](https://www.linkedin.com/in/nirbhay-chhabra232) • [GitHub Profile](https://github.com/nirbhaychhabra)

---

## 📌 Project Overview

This project implements **Harry Markowitz’s Nobel Prize–winning Modern Portfolio Theory (MPT)** framework in Microsoft Excel. Utilizing **5 years of historical monthly price data (60 observations)** across 7 multi-asset exchange-traded funds (ETFs), the model constructs an empirical variance-covariance matrix, calculates annualized asset returns, and solves for optimal asset allocations across target risk-return parameters.

The engine generates the **Efficient Frontier**, isolating the **Minimum Variance Portfolio (MVP)** and the **Maximum Sharpe Ratio (Tangency Portfolio)** subject to realistic constraints (long-only, no shorting, full capital deployment $\sum w_i = 1$).

---

## 📈 Asset Universe & Diversification Profile

The portfolio spans **7 core asset classes** to capture global diversification, inflation hedging, equity growth, and fixed-income duration:

| Ticker | ETF Name | Asset Class | Investment Thesis |
| :---: | :--- | :--- | :--- |
| **SPY** | SPDR S&P 500 ETF Trust | US Large Cap Equity | Core domestic equity exposure |
| **QQQ** | Invesco QQQ Trust | US Tech Equity (Nasdaq-100) | High-growth, innovation-driven capital appreciation |
| **VTI** | Vanguard Total Stock Market | US Total Market Equity | Broad-market equity diversification |
| **EFA** | iShares MSCI EAFE ETF | International Developed | Geographic diversification (Europe, Australasia, Far East) |
| **AGG** | iShares Core U.S. Aggregate Bond | Investment-Grade Fixed Income | Capital preservation & interest rate duration |
| **GLD** | SPDR Gold Shares | Precious Metals / Commodities | Non-correlated safe-haven & inflation hedge |
| **VNQ** | Vanguard Real Estate ETF | Real Estate Investment Trusts (REITs) | Yield generation & tangible asset exposure |

---

## 🔬 Mathematical & Quantitative Framework

### 1. Portfolio Return & Risk Formulations
- **Expected Portfolio Return:**
  $$\mathbb{E}[R_p] = \sum_{i=1}^{n} w_i \cdot \mathbb{E}[R_i] = \mathbf{w}^T \boldsymbol{\mu}$$
- **Portfolio Variance & Volatility:**
  $$\sigma_p^2 = \sum_{i=1}^{n} \sum_{j=1}^{n} w_i w_j \sigma_{ij} = \mathbf{w}^T \boldsymbol{\Sigma} \mathbf{w}$$
  $$\sigma_p = \sqrt{\mathbf{w}^T \boldsymbol{\Sigma} \mathbf{w}}$$
- **Sharpe Ratio (Risk-Adjusted Performance):**
  $$S_p = \frac{\mathbb{E}[R_p] - R_f}{\sigma_p}$$

### 2. Empirical $7 \times 7$ Variance-Covariance Matrix ($\boldsymbol{\Sigma}$)
Computed across all 60 monthly periods using Excel matrix functions (`COVARIANCE.S`, `MMULT`, `TRANSPOSE`) to model cross-asset correlations, highlighting gold's (GLD) and aggregate bonds' (AGG) low correlation with equities.

### 3. Optimization Algorithms via Excel Solver
- **Minimum Variance Portfolio (MVP):**
  $$\min_{\mathbf{w}} \mathbf{w}^T \boldsymbol{\Sigma} \mathbf{w} \quad \text{s.t.} \quad \sum w_i = 1, \; w_i \ge 0$$
- **Maximum Sharpe Ratio Portfolio:**
  $$\max_{\mathbf{w}} \frac{\mathbf{w}^T \boldsymbol{\mu} - R_f}{\sqrt{\mathbf{w}^T \boldsymbol{\Sigma} \mathbf{w}}} \quad \text{s.t.} \quad \sum w_i = 1, \; w_i \ge 0$$
- **Frontier Curve Generation:**
  Iteratively solving for minimum standard deviation at stepped target monthly return thresholds (from 0.3% to 1.6% monthly).

---

## 📊 Efficient Frontier Visualization

The scatter plot below visualizes the parabolic Efficient Frontier boundary, demonstrating how strategic cross-asset weights produce higher returns with significantly lower risk than single-asset holdings.

![Efficient Frontier Graph](Frontier%20efficiency%20graph.png)

---

## 📁 Repository Structure

```text
├── Portfolio-Optimization-Model.xlsx   # Complete Excel model with Solver equations, covariance matrix, & tabs
├── Frontier efficiency graph.png       # High-resolution Efficient Frontier plot
├── Portfolio-Optimization-Model .pdf   # Technical documentation and executive summary
└── README.md                           # Methodology, mathematical formulations, and project overview
```

---

## 🛠️ Tools & Skills Demonstrated
- **Quantitative Modeling:** Modern Portfolio Theory (MPT), Sharpe Ratio Optimization, Covariance Matrix Decomposition.
- **Excel Engineering:** Excel Solver (GRG Nonlinear), Dynamic Matrix Operations (`MMULT`, `TRANSPOSE`), Statistical Return Series (`AVERAGE`, `STDEV.S`).
- **Data Acquisition:** Multi-year adjusted close financial time series via `GOOGLEFINANCE` data integration.

---

## 📬 Contact & Inquiries
- **Email:** nirbhaychhabra1@gmail.com
- **LinkedIn:** [linkedin.com/in/nirbhay-chhabra232](https://www.linkedin.com/in/nirbhay-chhabra232)
- **GitHub:** [github.com/nirbhaychhabra](https://github.com/nirbhaychhabra)
