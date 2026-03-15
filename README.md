# Dubai Residential Investment Intelligence

**BALA302 — Business Analytics Industry Project**
University of Wollongong Dubai · 2026

---

## Overview

This project presents an interactive web-based map that classifies 78 Dubai residential master project communities into four investment tiers — High Yield, Moderate, Emerging, and Low Yield — based on publicly available transaction data from the Dubai Land Department and Ejari (2020–2025).

The research question driving this project was: *can a data-driven risk-return framework guide residential real estate investment decisions across Dubai communities?*

---

## Features

- Interactive map with 78 classified residential communities
- Four investment tiers with colour-coded markers
- Community-level metrics: gross yield, YoY price growth, avg sale price, avg annual rent, transaction count, and model confidence score
- Filter by tier, search by community name, and switch between map styles (Light / Dark / Street)
- Methodology, ethics, and help documentation built into the platform

---

## Methodology

Two machine learning models were used in a sequential pipeline:

1. **K-Means Clustering (K=4)** — unsupervised grouping of communities based on four investment variables
2. **Random Forest Classification (100 trees)** — supervised validation of cluster labels and generation of confidence scores per community

**Input variables:** Gross Yield %, YoY Price Growth, Price Volatility, Transaction Volume

**Model performance:** 87.5% test accuracy · 84.7% cross-validation · 96.2% K-Means/RF agreement

---

## Data Sources

| Dataset | Source | Records Used |
|---|---|---|
| Residential Sales Transactions | Dubai Land Department (DLD) | 326,550 |
| Rental Contracts | Ejari / RERA | 1,401 |
| Study Period | 2020–2025 | — |

All data sourced from publicly available government portals. No proprietary or private data was used.

---

## Investment Tiers

| Tier | Avg Yield | Profile |
|---|---|---|
| 🟢 High Yield | 6.84% | Buy-to-let, income-focused |
| 🟡 Moderate | 5.57% | Balanced growth and income |
| 🟠 Emerging | 5.26% | Growth-oriented, early entry |
| 🔴 Low Yield | 3.95% | Capital preservation / luxury |

---

## Disclaimer

This platform was developed for academic research purposes as part of the BALA302 capstone at the University of Wollongong Dubai. It does not constitute financial, investment, or legal advice. All yields shown are gross figures. Past performance does not guarantee future returns.

---

## Author

**Raniya Rafeeq**
BALA302 — Business Analytics Industry Project
University of Wollongong Dubai · 2026
rr493@uowmail.edu.au

---

© 2026 Raniya Rafeeq. All rights reserved.
