# Commercial Credit Risk and Loan Portfolio Health Analysis

An end-to-end exploratory data analysis (EDA) and visualization project in Python examining commercial loan approvals, charge-off behavior, disbursement timelines, and borrower/industry segments across **403,248** deduplicated records.

---

## Project Overview
This project explores commercial credit risk and loan portfolio health using `Commercial Credit Risk and Loan Portfolio Health Analysis.ipynb`. It focuses on careful data cleaning, preserving an untouched raw dataset (`df`) alongside a traceable cleaned dataset (`df_clean`), capping extreme upper-tail values at the 99th percentile (`p99`), and combining statistical summaries with static and interactive charts.

---

## Dataset Source & Note
* **Dataset File & Source:** `FOIA_7a_FY2020_Present_asof_260930.csv` from the U.S. Small Business Administration (SBA) 7(a) Freedom of Information Act (FOIA) open data (`data.sba.gov`, covering commercial loan approvals from FY2020 through September 30, 2026).
* **Full Dataset Omitted:** The complete commercial loan dataset (**403,248** deduplicated records out of **403,644** raw rows) is not included in this repository because it exceeds GitHub's file-size upload limits.
* **Saved Outputs Included:** `Commercial Credit Risk and Loan Portfolio Health Analysis.ipynb` is saved with its executed tables, summaries, and visualizations intact so reviewers can inspect the results directly on GitHub.

---

## Key Features & Workflow
1. **Data Ingestion & Deduplication:** Loaded `FOIA_7a_FY2020_Present_asof_260930.csv`, removed exact duplicate rows to arrive at **403,248** records, and audited missingness and data types.
2. **Data Hygiene & Auditability (`df_clean`):** Kept `df` intact while storing cleaned values, `NegativeDisbFlag`, `DaysToDisbursement_Clean`, and `p99`-capped numeric columns in `df_clean`.
3. **Outlier & Anomaly Treatment:** Flagged negative disbursement day entries (`NegativeDisbFlag`) and applied `p99` capping to heavily skewed financial and operational variables so central tendencies and charts are not distorted by extreme highs.
4. **Exploratory & Segment Analysis:** Reviewed summary statistics, correlation matrices, and grouped/cross-tabulated breakdowns across `BusinessType`, `BusinessAge`, loan term (`Term (Months)`), SBA guarantee share, jobs supported, loan status, and `NaicsSectorCode`.
5. **Visualizations (10+ Charts):** Built static (Matplotlib/Seaborn) and interactive (Plotly) visuals covering loan distributions, correlation heatmaps, charge-off rates by business age and business type, loan term trends, disbursement timing, guarantee percentages, jobs supported, and loan status breakdown.
6. **Insight Generation & Reporting:** Summarized methodology, key portfolio observations, and next steps in the closing section of the notebook.

---

## Key Takeaways
* **Skew & Extreme Values:** Loan amounts, disbursement days, and jobs supported show strong right-skew and wide spread, alongside negative disbursement day entries. `p99` capping and cleaned disbursement lags make typical loan patterns easier to compare.
* **Segment & Structural Risk Differences:** Charge-off rates and loan sizes vary across borrower types (`INDIVIDUAL`, `CORPORATION`, `PARTNERSHIP`), business age categories, loan terms, and SBA guarantee levels rather than staying uniform across the portfolio.
* **Pairing Risk with Volume:** Comparing charge-off rates alongside loan counts/volumes helps separate high-rate niche segments from larger volume drivers.

---

## Tools & Libraries
* **Environment:** Jupyter Notebook (Python 3)
* **Data & Analysis:** `pandas`, `numpy`
* **Visualization:** `matplotlib`, `seaborn`, `plotly`

---

## Repository Structure
* `Commercial Credit Risk and Loan Portfolio Health Analysis.ipynb` — Main end-to-end analysis and visualization notebook (with saved outputs)
* `SRS.md` — Software Requirements Specification for the project
* `README.md` — Project overview, dataset source & note, and documentation

---

## How to Run
1. Clone or download the repository and place your local copy of `FOIA_7a_FY2020_Present_asof_260930.csv` in the expected local path.
2. Open `Commercial Credit Risk and Loan Portfolio Health Analysis.ipynb` in Jupyter Notebook.
3. Run all cells sequentially from top to bottom (**Kernel → Restart & Run All**) to reproduce all tables and charts.

---

## Future Improvements
* Map 2-digit `NaicsSectorCode` values to human-readable industry sector names in summary tables and charts.
* Investigate negative disbursement day records further using domain context or data-dictionary definitions.
* Condense top findings and visuals into a short presentation or summary note.


  
