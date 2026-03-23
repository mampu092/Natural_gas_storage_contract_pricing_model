# ⛽ Natural Gas Storage Contract Pricing Model
> ML-powered pricing engine for natural gas storage contracts — inspired by the **JPMorgan Chase Quantitative Research** virtual experience.

---

## 📊 Dataset
| Field | Detail |
|---|---|
| Source | `Nat_Gas.csv` — monthly spot prices |
| Period | Oct 2020 → Sep 2024 (48 data points) |
| Price Range | **$9.84 – $12.80 / MMBtu** |
| Frequency | Month-end |

---

## ⚙️ Pipeline

**1. 📥 Data Ingestion** — load & parse monthly natural gas prices, zero nulls

**2. 📐 Contract Valuation Engine**
```
Contract Value = (Sell Price − Buy Price) × Tradeable Volume − Storage Cost
```
- Injection / Withdrawal Rate: `1,000,000 MMBtu/day`
- Max Storage Volume: `50,000,000 MMBtu`
- Daily Storage Cost: `$10,000`
- Generated **1,128 contracts** → **824 profitable**

**3. 🤖 ML Models** — predict contract value from price/date features:
- Linear Regression
- Random Forest
- Gradient Boosting ✅ *(best)*

**4. 📏 Evaluation** — R², MAE, RMSE via K-Fold cross-validation

**5. 📈 Dashboard** — 6-panel dark-theme visualisation saved as `full_pricing_dashboard.png`

---

## 📉 Key Results

| Metric | Value |
|--------|-------|
| Total Contracts | 1,128 |
| Profitable Contracts | 824 (73%) |
| Max Contract Value | **$138.56M** |
| Mean Contract Value | **$33.42M** |
| Best Model | Gradient Boosting |

---

## 📊 Dashboard Panels
- 🔵 Gas price time series (Oct 2020 – Sep 2024)
- 🟢 Contract value vs hold period (scatter, coloured by spread)
- 📦 Price distribution histogram
- 🎯 Predicted vs Actual (R² plot)
- 🔮 Residuals vs Predicted

---

## 🛠️ Tech Stack
`Python 3.12` · `pandas` · `numpy` · `scikit-learn` · `matplotlib`

---

## 🚀 Quickstart
```bash
pip install pandas numpy scikit-learn matplotlib
jupyter notebook pricing_model.ipynb
```

> 📁 Update the CSV path in cell 1 to point to your local `Nat_Gas.csv`
