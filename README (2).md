# 🏙️ Egypt Residential Real Estate Market Analysis

> **Where are the opportunities, how to price, and who are the players?**
> An end-to-end data analysis project on ~39.7K PropertyFinder listings (scraped 4–5 March 2026): data cleaning in Python, exploratory analysis, and an interactive Power BI dashboard.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Phase%201%20%26%202%20Complete-brightgreen)

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Business Questions](#-business-questions)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Methodology](#-methodology)
- [Key Findings](#-key-findings)
- [Dashboard & Report](#-dashboard--report)
- [How to Run](#-how-to-run)
- [Limitations](#-limitations)
- [Roadmap](#-roadmap)
- [Author](#-author)

---

## 🎯 Project Overview

The Egyptian residential market is fragmented, location-driven, and hard to benchmark. This project turns raw PropertyFinder listings into clear answers for four audiences:

| Audience | What they get |
|---|---|
| **Investors** | Which towns and unit types give the best gross rental yield |
| **Developers** | Which price brackets and unit sizes are underserved |
| **Brokers** | How the market is concentrated and how competitors price |
| **Buyers / Tenants** | Fair price benchmarks per town, compound, and property type |

---

## ❓ Business Questions

1. Which areas are the most / least expensive per sqm?
2. Which areas give the best gross rental yield?
3. What drives price: size, rooms, amenities, furnishing, delivery status?
4. Do payment method and delivery status change the price?
5. Who are the biggest brokers, and how do they price?

---

## 🗂️ Dataset

| Item | Detail |
|---|---|
| **Source** | PropertyFinder Egypt (web-scraped) |
| **Scrape date** | 4–5 March 2026 |
| **Raw size** | 39,713 rows × 53 columns |
| **After cleaning** | 19,121 sale listings + 18,766 rent listings |
| **Key fields** | price, area, bedrooms, bathrooms, location (city → town → district), lat/lon, furnishing, payment method, completion status, amenities, broker, listing date |

> 🔒 **Privacy:** all personal contact data (emails, phone numbers, WhatsApp) was dropped during cleaning, so the project is safe to publish.

---

## 📁 Project Structure

```
Final Project NTI/
│
├── Python/
│   ├── propertyfinder.csv            # Raw scraped data
│   ├── Phase1_Data_Cleaning.ipynb    # Cleaning pipeline
│   ├── Phase2_EDA.ipynb              # Exploratory data analysis
│   ├── clean_buy.xlsx                # Cleaned sale listings
│   ├── clean_rent.xlsx               # Cleaned rental listings
│   ├── text_fields.xlsx              # Listing titles & descriptions
│   ├── outliers_removed.xlsx         # Audit file of removed outliers
│   ├── cleaning_log.xlsx             # Row count + reason for every step
│   └── eda_summary_tables.xlsx       # Summary tables feeding Power BI
│
├── Dashboard/
│   └── pr.pbix                       # Power BI dashboard
│
├── Report/
│   └── Report.pdf                    # 13-page business report
│
└── README.md
```

---

## 🔧 Methodology

### Phase 1: Data Cleaning

**Principles:** buy and rent are different markets and are cleaned separately; every removal is logged with a reason; outliers are flagged and audited before removal, never silently dropped.

| Step | Rows before | Rows after | Removed |
|---|---:|---:|---:|
| Remove non-property rows | 39,713 | 39,712 | 1 |
| Remove duplicate `listing_id` | 39,712 | 39,712 | 0 |
| Remove non-unit types (land, whole building, bulk, full/half floor) | 39,712 | 39,635 | 77 |
| Drop rows missing bedrooms / bathrooms | 39,635 | 39,633 | 2 |
| Remove duplicate units (same unit posted multiple times) | 39,633 | 38,106 | 1,527 |
| Remove outliers (hard rules + 3×IQR on log price/sqm) | 38,106 | **37,887** | 219 |

**Other cleaning and feature work**
- Standardised types (`Studio` → 0 bedrooms, `7+` flagged), dates, and text fields.
- Explicit labels for missing values (`Unknown`, `N/A`) instead of blanks.
- Engineered features: `price_per_sqm`, `days_on_market`, `area_band`, `listing_age_band`, `amenities_count`, and one-hot amenity flags (amenities present in ≥ 3% of listings).
- Automated validation checks (unique IDs, no nulls in core fields, valid Egypt coordinates).

### Phase 2: Exploratory Data Analysis

- **Gross rental yield** = `median monthly rent per sqm × 12 ÷ median sale price per sqm`, restricted to **Cairo & Giza** (98.6% of rent listings), because coastal rents are seasonal and not comparable.
- **Location-controlled price index:** each listing's price/sqm divided by the median of its own *town × property type*. This isolates the real effect of a feature (furnishing, amenities, payment plan) from the effect of location.
- Spearman correlations, premium analysis, broker concentration, and geographic price maps.

### Phase 3: Power BI Dashboard

A dark-themed dashboard with DAX measures for sale vs. rent comparison, median price per sqm, price gap between towns, villa vs. apartment premium, and Cairo & Giza rent share.

---

## 💡 Key Findings

### 🏘️ Market structure
- **New Cairo dominates**: ~51% of sale supply and 65% of rent listings.
- Apartments are the core product (~64% of sale listings).
- 98.6% of rent listings are in Cairo and Giza.

### 💰 Pricing
- Price per sqm varies **~3.5×** across towns: from ~34.5K (Hay El Maadi) to ~118.9K EGP/sqm (Sidi Abdel Rahman).
- The three big Greater Cairo hubs are nearly identical: **Sheikh Zayed 66.5K, 6 October 66.2K, New Cairo 65.1K** EGP/sqm.
- **Villas cost ~78% more per sqm** than apartments (92.1K vs 51.7K).
- Size is **U-shaped**: units under 75 sqm cost 97.5K/sqm, 125–175 sqm only 51.3K, and 400+ sqm rises again to 78.7K.
- Pricing differs sharply *within* the same city: the compound is the real price driver.

### 📈 Rental yield (Cairo & Giza, asking prices)

| Town | Gross yield (all types) | Note |
|---|---:|---|
| New Cairo | 7.1% | Most reliable sample (6,503 sale / 12,139 rent) |
| Madinaty | 6.1% | |
| Sheikh Zayed | 5.3% | |
| 6 October | 4.5% | |
| New Capital & Shorouk | 3.0% | |
| Hay El Maadi / Nasr City | 11.1% / 9.2% | ⚠️ Low confidence (small samples) |

- **Apartments out-yield villas** (New Cairo 8.2% vs 5.3%).
- **Studios and 1-bedrooms yield the most** (about 9–10% in New Cairo apartments), driven by higher rent per sqm.

### 🔍 What drives price (same town & property type)
- **Furnished rentals earn +81%** over unfurnished.
- Central A/C: **+14.5%** on sale price and **+21.6%** on rent. Security +13.6%, shared gym +12.5%.
- Off-plan vs. completed differs by only ~4%.
- Listings offering installments sit **+8% to +15%** above cash-only listings.
- Featured / premium listings are priced **8–12% *below*** standard ones: paid promotion is used on cheaper deals, not luxury units.

### 🧑‍💼 Brokers
- Fragmented market: **648 sale brokers** (top 10 = 29.8% of listings) and **501 rent brokers** (top 10 = 22.7%).
- Largest sale broker holds only 7.3% of listings.

> ⚠️ Amenity premiums overlap (amenities come bundled in compounds) and show **association, not causation**.

---

## 📊 Dashboard & Report

| Deliverable | Location | Description |
|---|---|---|
| 📄 Business report | [`Report/Report.pdf`](Report/Report.pdf) | 13 slides: executive summary, market structure, pricing, yield, payment plans, furnishing, brokers, strategic opportunities |
| 📊 Power BI dashboard | [`Dashboard/pr.pbix`](Dashboard/pr.pbix) | Interactive dashboard (open with Power BI Desktop) |

<!-- Add screenshots here once exported, for example:
![Dashboard](assets/dashboard.png)
-->

---

## 🚀 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd "<repo-name>/Final Project NTI/Python"
```

### 2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

### 3. Run the notebooks in order
```bash
jupyter notebook
```
1. `Phase1_Data_Cleaning.ipynb`: reads `propertyfinder.csv`, writes the cleaned Excel files and the cleaning log.
2. `Phase2_EDA.ipynb`: reads `clean_buy.xlsx` / `clean_rent.xlsx`, creates the `charts/` folder and `eda_summary_tables.xlsx`.

### 4. Open the dashboard
Open `Dashboard/pr.pbix` in **Power BI Desktop**.

---

## ⚠️ Limitations

- **Asking prices**, not closed transaction prices.
- **Single snapshot**: 95.3% of sale listings were posted in Feb–Mar 2026, so price trends over time cannot be measured.
- Yield is **gross** (before maintenance, vacancies, and taxes).
- Some towns have small samples; treat their yields with caution.
- Amenity and furnishing effects are correlations, not causal effects.

---

## 🗺️ Roadmap

- [x] Phase 1: Data cleaning
- [x] Phase 2: Exploratory data analysis
- [x] Power BI dashboard and business report
- [ ] Phase 3: Feature engineering and **price prediction models**

---

## 👤 Author

**Samy Alnajy**
Aspiring Data Engineer (Python → Big Data → Data Engineering)

- GitHub: [@your-username](https://github.com/your-username)
- LinkedIn: [your-profile](https://www.linkedin.com/in/your-profile)

---

<p align="center">⭐ If you found this project useful, consider giving it a star!</p>
