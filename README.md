# Mean-Variance Portfolio Optimization (NSE Banking Equities)

## Project Overview
This project implements a **mean-variance portfolio optimization model** in Microsoft Excel to evaluate risk-return trade-offs across **5 NSE-listed Indian banking equities**: Axis Bank (`AXIS`), HDFC Bank (`HDFC`), ICICI Bank (`ICICI`), Kotak Mahindra Bank (`Kotak`), and State Bank of India (`SBIN`).

## Methodology & Workbook Structure
* **Daily & Annualized Return Modeling (`Sheet1`):** Computed historical daily return series and annualized expected return vectors (`E(re)`) starting from March 2018, establishing an equal-weighted baseline (**20% per stock**).
* **Risk & Covariance Matrix:** Constructed a **5×5 variance-covariance matrix** to capture individual asset variances and pairwise correlations.
* **Constrained & Unconstrained Optimization (`Min.Var.Port`, `Target.return` – `Sheet5`):** Used **Excel Solver** to minimize portfolio variance across six risk-return configurations, including a Global Minimum Variance portfolio and target return hurdles from **15.00% to 18.00%** (with Solver sensitivity documented in `Limits Report 1`).

## Key Results Summary

| Portfolio Configuration | Annualized Expected Return | Annualized Volatility (Std. Dev.) | Key Allocation Highlights |
| :--- | :---: | :---: | :--- |
| **Equal-Weighted Baseline** | 13.28% | 27.11% | 20% equal allocation across all 5 banks |
| **Global Minimum Variance** | 11.44% | 24.87% | 53% HDFC, 28% Kotak, 17% SBIN, 2% ICICI, 1% AXIS |
| **Target Return (15.00%)** | 15.00% | 28.34% | 31% SBIN, 30% ICICI, 15% HDFC, 12% AXIS, 12% Kotak |
| **Target Return (16.00%)** | 16.00% | 29.35% | 38% SBIN, 36% ICICI, 12% HDFC, 8% AXIS, 7% Kotak |
| **Target Return (17.00%)** | 17.00% | 30.56% | 44% SBIN, 42% ICICI, 9% HDFC, 4% AXIS, 2% Kotak |
| **Target Return (18.00%)** | 18.00% | 31.94% | 50% SBIN, 48% ICICI, 6% HDFC, -1% AXIS, -3% Kotak |

## Tools Used
* **Microsoft Excel:** Matrix multiplication (`MMULT`, `TRANSPOSE`), statistical functions (`COVARIANCE.S`, `STDEV.S`), and **Excel Solver** (nonlinear optimization).
