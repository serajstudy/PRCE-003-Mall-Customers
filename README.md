# PRCE-003: Mall Customers Spending Score Analysis

**Author:** Md Seraj Ali  
**Program:** DataMites – Data Engineer Project  
**Tech Stack:** Python, PySpark, Pandas, Matplotlib, Google Colab / VS Code  

---

## Problem Statement
1. **Task 1:** Load the Mall Customers dataset (`Mall_Customers.csv`) into PySpark, inspect its schema, verify data quality, and standardize column names.
2. **Task 2:** Perform an exploratory data analysis based on **Spending Score (1–100)** across spending tiers, gender, age groups, and annual income segments.
3. **Challenges Faced:** Document technical and environmental hurdles encountered during data ingestion, processing, and visualization.

---

## Dataset Overview
- **Records:** 200 customers | **Columns:** 5 (`CustomerID`, `Genre`, `Age`, `Annual Income (k$)`, `Spending Score (1-100)`)
- **Age Range:** 18 – 70 years (Mean: **38.85 years**)
- **Annual Income Range:** $15k – $137k (Mean: **$60.56k**)
- **Spending Score Range:** 1 – 99 (Mean: **50.20**)
- **Data Quality:** Zero missing or duplicate records.

---

## Key Analysis Findings (Based on Spending Score)

### 1. Spending Tier Breakdown

| Spending Tier | Customers | Avg Age | Avg Annual Income | Avg Spending Score |
| :--- | :---: | :---: | :---: | :---: |
| **Low (1–33)** | 49 | 42.9 yrs | $67.0k | 15.3 |
| **Medium (34–66)** | 94 | 42.0 yrs | $53.9k | 48.9 |
| **High (67–100)** | 57 | 30.2 yrs | $66.1k | 82.4 |

### 2. Demographic & Income Insights
- **Gender:** Female shoppers (112 customers) represent **56%** of the dataset with a slightly higher average spending score (**51.53**) than male shoppers (**48.51**, 88 customers).
- **Age Group:** Young adults aged **25–34** generate the highest average spending score (**63.17**) and hold the highest average annual income (**$71.15k**). Spending declines steadily after age 35.
- **Customer Clusters (Income vs. Spending):**
  - *High Income (>70k) + High Spending (67–100):* **36 VIP customers** (Avg Age: 32.6) — ideal for loyalty rewards.
  - *High Income (>70k) + Low Spending (1–33):* **31 untapped customers** (Avg Age: 41.0) — high purchasing power requiring targeted promotions.
  - *Low Income (<40k) + High Spending (67–100):* **19 trend shoppers** (Avg Age: 25.1) — respond well to seasonal discounts.
  - *Middle Income (40k–70k) + Medium Spending (34–66):* **77 core shoppers** (Avg Age: 43.3).

---

## Summary of Challenges & Solutions
- **Restricted Datasets:** Avoid restricted Google Drive links; instead, upload files directly to the Google Colab environment.
- **Session Resets:** When Colab disconnects, local files and active memory are wiped. To fix this, simply re-upload the dataset and re-run your cells from the top.
- **Incorrect File Paths:** Placing the dataset directly in `/content/` and verifying it with `os.listdir("/content")` resolves standard path issues.
- **Messy Column Names:** Raw column names containing special characters or spaces can cause PySpark syntax errors. Standardizing them using `.withColumnRenamed()` solves this.
- **Plotting Compatibility:** PySpark DataFrames cannot be plotted directly. Converting aggregated summaries to Pandas using `.toPandas()` allows seamless integration with Matplotlib.

---

## Repository Files
- `PRCE_003_Mall_Customers.ipynb` – Complete PySpark data loading, transformations, aggregations, and Matplotlib charts.
- `PRCE-003 Mall-Customers.pdf` – Formatted Spending Score Analysis Report and Challenges & Solutions document.
- `Mall_Customers.csv` – Raw dataset used for analysis.
