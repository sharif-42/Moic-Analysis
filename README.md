# Cohort-Based MOIC Curve Analysis

> A production-grade Python data pipeline that builds cohort-based **Multiple on Invested Capital (MOIC)** vintage curves from raw installment payment data, measuring how efficiently each monthly origination cohort recovers its initial advance over time.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Repository Structure](#2-repository-structure)
3. [Dataset Description](#3-dataset-description)
4. [Tech Stack & Requirements](#4-tech-stack--requirements)
5. [Installation & Setup](#5-installation--setup)
6. [How to Run](#6-how-to-run)
7. [Metric Definitions](#7-metric-definitions)
8. [Analysis Pipeline](#8-analysis-pipeline)
9. [Data Cleaning Audit](#9-data-cleaning-audit)
10. [Cohort Performance Summary](#10-cohort-performance-summary)
11. [Key Visual & Business Insights](#11-key-visual--business-insights)
12. [Output Files](#12-output-files)

---

## 1. Project Overview

**SahajMobile** is an EMI (Easy Monthly Installment) phone financing company where users take out a loan to purchase a phone and repay it in weekly or monthly installments.

This project analyses historical installment payment data to answer:
- How quickly does each origination cohort recover its initial advance?
- Which cohorts have crossed the financial breakeven threshold (1.0x MOIC)?
- How do collection curves evolve month-by-month across vintages?

**Key Takeaways:**
1. **Breakeven Achieved** — All 2024 cohorts have crossed the **1.00x Cumulative MOIC** threshold.
2. **Strong Capital Recovery** — Mature cohorts sit between **1.04x and 1.39x**, demonstrating healthy premium collections above the initial advance.
3. **Rapid Maturation** — Vintage curves generally plateau between **MOB 10–12**, indicating full recovery within the first year.
4. **Data Integrity** — 46.5% of raw rows were scheduled-but-unpaid placeholders or date anomalies; the cleaning pipeline removes them transparently with a full audit trail.

---

## 2. Repository Structure

```
Moic-Analysis/
├── moic_analysis.ipynb          # Main analysis notebook (full pipeline)
├── Installment_shorter_sampled.xlsx  # Raw source data
├── requirements.txt             # Python dependencies
├── README.md                    # This file
└── output/
    ├── cleaned_dataset.csv      # Cleaned & validated transaction data
    ├── cohort_summary.csv       # Per-cohort aggregated metrics
    └── moic_curve.png           # Vintage MOIC curve chart (300 DPI)
```

---

## 3. Dataset Description

**File:** `Installment_shorter_sampled.xlsx`  
**Shape:** 11,894 rows × 6 columns

| Column | Type | Description |
| :--- | :--- | :--- |
| `Asset ID` | int | Unique identifier for each financed phone loan |
| `Origination Date` | date | Date the loan was issued |
| `Total Advance` | int | Loan principal disbursed to the customer (MOIC denominator) |
| `Total EMI` | int | Total scheduled repayment amount including interest/fees |
| `Payment Date` | date | Date a payment record was created |
| `Payment Amount` | object | Amount collected; `"-"` denotes a scheduled but unpaid installment |

**Key characteristics:**
- **351 unique assets** — each asset appears ~33.9 times (weekly installment records)
- **638 exact duplicates** (~5.4%) — likely system re-export artefacts
- **4,979 dash (`-`) values** in `Payment Amount` — unpaid installment slots with no cash flow
- **`Total Advance` ≠ `Total EMI`** — `Total Advance` is the net loan principal (used as the MOIC denominator); `Total EMI` is the contractual total repayment
- **Date anomalies** — 1 epoch date (`1970-01-01`), 4 payments before origination, and far-future scheduled dates (up to 2027)

---

## 4. Tech Stack & Requirements

| Library | Version | Purpose |
| :--- | :--- | :--- |
| Python | 3.12+ | Runtime |
| `pandas` | ≥ 2.0 | Data manipulation & aggregation |
| `numpy` | ≥ 1.24 | Numerical calculations (MOB floor division) |
| `matplotlib` | ≥ 3.7 | Base plotting |
| `seaborn` | ≥ 0.12 | Chart styling & color palettes |
| `openpyxl` | ≥ 3.1 | Reading `.xlsx` source file |
| `jupyter` | ≥ 1.0 | Interactive notebook environment |
| `ipykernel` | ≥ 6.0 | Notebook kernel |

---

## 5. Installation & Setup

### Prerequisites
- Python 3.12 or higher
- `pip` package manager

### Steps

```bash
# 1. Clone the repository
git clone <repo-url>
cd Moic-Analysis

# 2. (Recommended) Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows

# 3. Install all dependencies
pip install -r requirements.txt
```

---

## 6. How to Run

```bash
# Launch Jupyter and open the notebook
jupyter notebook moic_analysis.ipynb
```

Then run all cells top-to-bottom (`Kernel → Restart & Run All`).  
All outputs are written to the `output/` folder automatically.

---

## 7. Metric Definitions

| Metric | Formula | Description |
| :--- | :--- | :--- |
| **Payment MOIC** | `Payment collected in period ÷ Total Advance of cohort` | Collection performance for a single period only |
| **Cumulative MOIC** | `Cumulative payment collected to date ÷ Total Advance of cohort` | Total collection performance up to a given point in time |

**Example:** A cohort with Total Advance = 100,000 BDT that collects 10,000 in Month 1 and 15,000 in Month 2:
- Month 1 → Payment MOIC = **0.10x**, Cumulative MOIC = **0.10x**
- Month 2 → Payment MOIC = **0.15x**, Cumulative MOIC = **0.25x**

> Breakeven is reached when Cumulative MOIC = **1.0x** (total collections equal the original advance).

---

## 8. Analysis Pipeline

The notebook is structured in 6 sequential steps:

| Step | Description |
| :--- | :--- |
| **Step 1** | Data loading & inspection — shape, dtypes, null check, duplicate check, date anomaly scan |
| **Step 2** | Data cleaning — deduplication, `Payment Amount` coercion, zero-payment filter, invalid date removal, CSV export |
| **Step 3** | Cohort assignment — `Cohort` (YYYY-MM from Origination Date), `Months on Book` (floor of days ÷ 30) |
| **Step 4** | Cohort summary table — assets, advances, total collected, Payment MOIC, Cumulative MOIC per cohort |
| **Step 5** | MOIC curve computation — period collection, cumulative collection, pivot table (MOB × Cohort), forward-fill for gap periods |
| **Step 6** | Visualization — vintage curve chart, single-asset cohorts styled as muted slate-grey dashed lines, 300 DPI export |

---

## 9. Data Cleaning Audit

| Step | Description | Rows In | Rows Out | Removed |
| :--- | :--- | :---: | :---: | :---: |
| Raw Dataset | Loaded `Installment_shorter_sampled.xlsx` | 11,894 | 11,894 | — |
| 2.1 Deduplication | Drop exact duplicate records | 11,894 | 11,256 | **638** |
| 2.2 Conversion | Replace `"-"` → `0`, coerce `Payment Amount` to numeric | 11,256 | 11,256 | 0 |
| 2.3 Zero-Filter | Remove `Payment Amount == 0` (no actual collection) | 11,256 | 6,369 | **4,887** |
| 2.4 Date Cleanup | Remove epoch dates, pre-origination payments, far-future dates | 6,369 | 6,365 | **4** |
| **Final** | **Cleaned dataset exported** | — | **6,365** | **5,529** |

**Retention rate: 53.5%** — dropped rows are all non-cash-flow records (unpaid slots, corrupted timestamps). No actual collections were discarded.

---

## 10. Cohort Performance Summary

*`Total Advance` and `Total EMI` are deduplicated per `Asset ID` before summing to prevent double-counting.*

| Cohort | Assets | Total Advance (BDT) | Total EMI (BDT) | Total Collected (BDT) | Cumulative MOIC | Status |
| :---: | :---: | ---: | ---: | ---: | :---: | :--- |
| 2024-01 | 6 | 102,945 | 122,950 | 119,150 | **1.16x** | Fully Matured |
| 2024-02 | 11 | 136,095 | 180,965 | 181,074 | **1.33x** | Fully Matured |
| 2024-03 | 64 | 795,665 | 1,097,949 | 1,030,222 | **1.29x** | Fully Matured |
| 2024-04 | 32 | 368,935 | 506,227 | 506,270 | **1.37x** | Fully Matured |
| 2024-05 | 16 | 224,805 | 315,573 | 293,500 | **1.31x** | Fully Matured |
| 2024-06 | 32 | 447,855 | 643,750 | 583,578 | **1.30x** | Fully Matured |
| 2024-07 | 20 | 286,900 | 401,525 | 381,188 | **1.33x** | Fully Matured |
| 2024-08 | 28 | 325,990 | 467,535 | 445,617 | **1.37x** | Fully Matured |
| 2024-09 | 37 | 408,306 | 611,424 | 567,657 | **1.39x** | Fully Matured |
| 2024-10 | 37 | 461,204 | 743,487 | 614,090 | **1.33x** | Fully Matured |
| 2024-11 | 44 | 616,648 | 1,007,849 | 661,951 | **1.07x** | Matured |
| 2024-12 | 19 | 249,448 | 437,306 | 259,220 | **1.04x** | Matured |
| 2025-09 | 1 | 9,749 | 14,420 | 11,600 | *1.19x* | Single-Asset Outlier |
| 2025-10 | 1 | 8,249 | 11,600 | 5,390 | *0.65x* | Single-Asset Outlier |
| 2026-01 | 1 | 16,499 | 24,359 | 2,913 | *0.18x* | Single-Asset Outlier |

---

## 11. Key Visual & Business Insights

![SahajMobile MOIC Vintage Curves](output/moic_curve.png)

### A. Exceptional Collection Performance
Every 2024 cohort sits comfortably above the **1.0x breakeven line**. The **2024-09 cohort leads at 1.39x**, followed by **2024-04 and 2024-08 at 1.37x**, indicating strong and consistent over-recovery of the original advance.

### B. Consistent Recovery Trajectory
Curves follow a predictable recovery arc across all cohorts:
- **MOB 0–4 (Fast Growth):** Collections ramp sharply in the first 4 months, crossing ~0.50x MOIC.
- **MOB 5–9 (Steady Climb):** Curves advance toward and through the 1.0x breakeven.
- **MOB 10+ (Plateau):** Curves flatten after month 10, confirming full recovery within approximately one year.

### C. Forward-Fill Applied to Gap Periods
Some cohorts have months with zero collections (no payment activity). The cumulative MOIC curve is **forward-filled** across those gaps so the chart correctly shows a flat line during silent periods — rather than a misleading diagonal implying gradual growth.

### D. Outlier Management
Cohorts **2025-09**, **2025-10**, and **2026-01** each contain only 1 asset. To ensure comprehensive portfolio visibility while maintaining visual hierarchy, they are plotted as **thin, muted slate-grey dashed lines (`--`)** and labeled as outliers in the legend. This presents a complete view of the entire timeline without letting their statistically sparse, high-noise curves distract from the primary historical vintages.

---

## 12. Output Files

| File | Description |
| :--- | :--- |
| `output/cleaned_dataset.csv` | Fully cleaned transaction-level data (6,365 rows) |
| `output/cohort_summary.csv` | Aggregated cohort metrics including MOIC values |
| `output/moic_curve.png` | 300 DPI vintage MOIC curve chart |
