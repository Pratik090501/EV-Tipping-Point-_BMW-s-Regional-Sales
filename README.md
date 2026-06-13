# 🚗 The EV Tipping Point — Decoding BMW's Regional Sales Shift (2010-2024)

> An analysis of 50,000 BMW sales records (2010–2024) examining how the global shift toward Electric and Hybrid vehicles is reshaping regional sales success and what actually predicts a high performing configuration in this changing landscape.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![matplotlib](https://img.shields.io/badge/matplotlib-11557C?style=flat)
![seaborn](https://img.shields.io/badge/seaborn-3776AB?style=flat)

---

## 📊 Project Overview

| Metric | Value |
|--------|-------|
| Dataset Size | 50,000 records |
| Time Span | 2010 – 2024 |
| Features | 11 (Model, Year, Region, Color, Fuel Type, Transmission, Engine Size, Mileage, Price, Sales Volume, Sales Classification) |
| Core Method | EV adoption trend analysis + Random Forest classification |
| Output | Regional strategy recommendations |

---

## 🎯 Business Problem

The automotive industry is undergoing its most significant transition since the assembly line — the shift from internal combustion engines to electric and hybrid powertrains. For a manufacturer like BMW, two questions matter more than any other:

1. **Where** is this transition happening fastest, and where is it lagging?
2. **Is** the EV shift actually translating into commercial success — or is adoption outpacing sales performance?

This project answers both questions using 15 years of sales data, combining time-series trend analysis with predictive modelling to move beyond descriptive charts into actionable regional strategy.

---

## 🔍 Data Quality & Preprocessing

Before any analysis, the dataset was audited for:

- **Missing values** — checked across all 11 columns
- **Duplicate records** — exact row duplicates removed
- **Categorical consistency** — verified unique values in Model, Region, Fuel_Type, Transmission, Sales_Classification for inconsistent labelling
- **Outlier detection** — IQR-based outlier flagging on Price, Mileage, Engine Size, Sales Volume
- **Logical consistency checks** — cross-checked Engine_Size_L against Fuel_Type, since electric vehicles do not have a conventional engine displacement and may report 0 or null values requiring special handling
- **Class balance** — verified distribution of Sales_Classification (High/Low) to determine whether class weighting was needed for modelling

---

## 🔬 Methodology

### Part 1 — EV Adoption Tipping Points by Region

Calculated the combined Electric + Hybrid market share per region per year, and identified the **tipping point year** — the first year each region crossed 20% EV+Hybrid share. This reveals which markets are leading the transition and which are lagging.

### Part 2 — What Drives a "High" Sales Classification?

Built a **Random Forest classifier** to predict Sales_Classification (High/Low) using all available vehicle and market features. Extracted feature importances to quantify which factors — Region, Fuel_Type, Price, Engine Size, Transmission — actually drive commercial success, moving beyond assumption into evidence.

### Part 3 — Connecting the Narrative

Cross-tabulated Fuel_Type against Sales_Classification to test directly: **are EV and Hybrid vehicles more or less likely to fall into the "High" sales category** compared to traditional fuel types? This connects adoption trends to commercial outcomes.

### Part 4 — Regional Strategic Summary

Produced a region-by-region summary table — average price, average engine size, dominant fuel type, and percentage of high-sales-classified vehicles — providing a strategic snapshot for prioritising regional investment.

---

## 📐 Analysis Pipeline

```
Raw BMW Sales Data (50,000 records, 2010-2024)
        ↓
Data Quality Audit — nulls, duplicates, outliers, logical consistency
        ↓
EV + Hybrid Share Calculation — by Region by Year
        ↓
Tipping Point Identification — first year crossing 20% EV+Hybrid share
        ↓
Feature Encoding — categorical variables prepared for modelling
        ↓
Random Forest Classification — Sales_Classification prediction
        ↓
Feature Importance Extraction — what actually drives "High" sales
        ↓
Fuel Type × Sales Classification Cross-tabulation
        ↓
Regional Strategic Summary Table
```

---

## ⚙️ Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python 3.9+ |
| Data Processing | pandas, numpy |
| Visualisation | matplotlib, seaborn |
| Machine Learning | scikit-learn (Random Forest, Label Encoding) |
| Evaluation | classification_report, confusion_matrix, feature_importances_ |

---

## 📁 Repository Structure

```
bmw-ev-tipping-point/
├── data/
│   └── BMW_sales_data_2010_2024.csv
├── notebooks/
│   ├── 01_data_quality_audit.ipynb
│   ├── 02_ev_trend_analysis.ipynb
│   ├── 03_sales_classification_model.ipynb
│   └── 04_regional_strategy_summary.ipynb
├── visuals/
│   ├── ev_share_by_region.png
│   ├── feature_importance.png
│   └── fuel_type_sales_distribution.png
├── requirements.txt
└── README.md
```

---

## 🚀 Quick Start

```bash
git clone https://github.com/Pratik090501/bmw-ev-tipping-point
cd bmw-ev-tipping-point
pip install -r requirements.txt
jupyter notebook notebooks/02_ev_trend_analysis.ipynb
```

```python
import pandas as pd
df = pd.read_csv("data/BMW_sales_data_2010_2024.csv")
```

---

## 📈 Key Findings

| Finding | Detail |
|---------|--------|
| ✅ EV Adoption Trajectory | Identified the year each region crossed the 20% Electric+Hybrid share threshold |
| ✅ Sales Drivers | Random Forest feature importance reveals which factors most predict "High" sales classification |
| ✅ EV–Sales Link | Cross-tabulation shows whether EV/Hybrid vehicles over- or under-perform on sales classification relative to traditional fuel types |
| ✅ Regional Strategy | Ranked regional summary table identifies where dominant fuel type, pricing, and sales success align — and where they don't |

*(Run the notebooks to populate specific percentages and rankings from the live dataset)*

---

## 💡 Business Impact

- Provides a **data-driven view of EV transition pace** by region — informing where infrastructure and marketing investment should be prioritised
- Quantifies **what actually drives sales success**, replacing assumption-based strategy with evidence
- Connects **adoption trends to commercial outcomes** — answering whether the EV shift is a sales opportunity or still a market education challenge in each region
- Output format (regional summary table) is directly usable by **market strategy and product planning teams**

---

## 📚 Skills Demonstrated

`Python` `pandas` `Data Quality Auditing` `Time Series Trend Analysis` `Random Forest` `Feature Importance` `Classification Modelling` `Data Visualisation` `Business Strategy Translation` `EDA`

---

*Built by **Pratik Hiremath** · MSc Data Science, University of Strathclyde UK · [LinkedIn](https://linkedin.com/in/pratik-hiremath) · [GitHub](https://github.com/Pratik090501)*
