# Software Requirements Specification (SRS)
## Commercial Credit Risk and Loan Portfolio Health Analysis

| Field | Details |
| :--- | :--- |
| **Document Title** | Software Requirements Specification (SRS) |
| **Project Name** | Commercial Credit Risk and Loan Portfolio Health Analysis |
| **Notebook File** | `Commercial Credit Risk and Loan Portfolio Health Analysis.ipynb` |
| **Dataset Scope** | `403,248` deduplicated commercial loan records (`403,644` raw records) |
| **Dataset Source** | `FOIA_7a_FY2020_Present_asof_260930.csv` — U.S. Small Business Administration (SBA) 7(a) FOIA Open Data (`data.sba.gov`, FY2020 through September 30, 2026) |

---

## 1. Introduction

### 1.1 Purpose
This Software Requirements Specification (SRS) defines the functional, analytical, visualization, and non-functional requirements for the **Commercial Credit Risk and Loan Portfolio Health Analysis** project (`Commercial Credit Risk and Loan Portfolio Health Analysis.ipynb`). It documents how the workflow cleans commercial loan data, evaluates credit risk patterns and outliers, builds visual summaries, and presents findings.

### 1.2 Scope
The project covers an end-to-end exploratory data analysis (EDA), data-hygiene, outlier-treatment, and visualization workflow in Python using Jupyter Notebook on the SBA 7(a) FOIA commercial loan dataset (`FOIA_7a_FY2020_Present_asof_260930.csv`, covering FY2020 through September 30, 2026; `403,248` records after deduplication). It includes:
* Data loading and exact-duplicate removal
* Missing-value inspection and handling
* Anomaly flagging (`NegativeDisbFlag`) and 99th-percentile (`p99`) capping
* Summary statistics, correlations, and cross-tabulations across key loan and borrower segments
* Static (Matplotlib/Seaborn) and interactive (Plotly) visualizations
* A structured final insight and reporting section

It does not cover live production loan origination, automated credit underwriting decisions, or real-time database deployment.

### 1.3 Definitions, Acronyms, and Abbreviations
* **EDA:** Exploratory Data Analysis
* **SBA / FOIA:** U.S. Small Business Administration commercial loan context and Freedom of Information Act open data (`FOIA_7a_FY2020_Present_asof_260930.csv`, `data.sba.gov`)
* **p99:** 99th-percentile upper cap applied to skewed numeric fields
* **NegativeDisbFlag:** Flag identifying records with negative disbursement day values
* **NAICS:** North American Industry Classification System (`NaicsSectorCode`)
* **SRS:** Software Requirements Specification

### 1.4 References
* **Analysis Notebook:** `Commercial Credit Risk and Loan Portfolio Health Analysis.ipynb`
* **Dataset Source:** U.S. Small Business Administration (SBA) 7(a) FOIA dataset (`FOIA_7a_FY2020_Present_asof_260930.csv`, `data.sba.gov`, FY2020–Sep 30, 2026)
* **Python Stack:** `pandas`, `numpy`, `matplotlib`, `seaborn`, and `plotly` in Jupyter Notebook

---

## 2. Overall Description

### 2.1 Product Perspective
The project runs locally in Jupyter Notebook on a Windows workstation. It keeps the raw dataset (`df`) untouched for auditability, stores cleaned and derived fields in `df_clean`, and displays summary tables and charts inline for review.

### 2.2 Product Functions
* Deduplicate raw loan records and inspect data types and missing values
* Preserve raw data (`df`) while maintaining a traceable cleaned dataset (`df_clean`)
* Flag negative disbursement days and cap extreme `p99` values
* Compute summary statistics, correlations, and grouped/cross-tabulated segment breakdowns
* Generate static (Matplotlib/Seaborn) and interactive (Plotly) charts
* Present structured findings and next steps in Section 5: Insight Generation & Report

### 2.3 User Characteristics
* **Author / Analyst:** Entry-level finance and data analytics practitioner documenting methodology, data hygiene, and portfolio insights
* **Reviewers / Stakeholders:** Hiring managers, technical reviewers, or team members evaluating data cleaning rigor, segmentation, chart clarity, and takeaways

### 2.4 Operating Environment
* **Platform:** Windows PC running Jupyter Notebook (Python 3)
* **Key Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`

### 2.5 Constraints and Assumptions
* The local dataset (`FOIA_7a_FY2020_Present_asof_260930.csv`) matches the expected schema (`GrossApproval`, `SBAGuaranteedApproval`, `DaysToDisbursement`, `BusinessAge`, `BusinessType`, `NaicsSectorCode`, loan term, guarantee share, jobs supported, and loan status).
* `p99` capping reduces distortion from extreme upper-tail values without removing high-value records.
* Running cells sequentially from top to bottom (**Restart & Run All**) reproduces the notebook outputs cleanly.

---

## 3. Functional Requirements

### FR-1: Data Ingestion & Deduplication
* Load `FOIA_7a_FY2020_Present_asof_260930.csv` into `df` and remove exact duplicate rows (`396` duplicates removed) to retain `403,248` records.
* Check column data types, missing value counts, and initial distributions before transforming data.

### FR-2: Data Hygiene & Traceability (`df_clean`)
* Keep the raw `df` object unchanged so original values remain auditable.
* Build `df_clean` with handled missing values, `NegativeDisbFlag`, `DaysToDisbursement_Clean`, and `p99`-capped numeric columns.

### FR-3: Outlier & Anomaly Handling
* Flag negative disbursement day entries using `NegativeDisbFlag`.
* Apply `p99` upper-bound capping on skewed financial and operational metrics to prevent extreme values from distorting averages and charts.

### FR-4: Exploratory & Segment Analysis
* Calculate summary statistics and correlation metrics (including Pearson and Spearman correlations on numeric variables).
* Group and cross-tabulate portfolio metrics across `BusinessType`, `BusinessAge`, loan term (`Term (Months)`), SBA guarantee share, jobs supported, loan status, and `NaicsSectorCode`.

### FR-5: Data Visualization
* Create 10+ clear visual outputs using Matplotlib, Seaborn, and Plotly across distributions, correlations, borrower/age/sector segments, loan terms, guarantee rates, disbursement timing, and loan status.
* Keep titles, axis labels, legends, and subplot spacing clean and readable.

### FR-6: Insight Generation & Reporting
* Include Section 5: Insight Generation & Report covering *How I Approached It*, *What Stood Out*, and *Takeaways & Next Steps*.
* Ensure full top-to-bottom notebook execution without broken cell dependencies.

---

## 4. Non-Functional Requirements

### 4.1 Reproducibility
All notebook cells execute cleanly from top to bottom in a fresh kernel.

### 4.2 Usability & Readability
Clear section headings, structured tables, bullet points, and labeled charts make the analysis easy to follow.

### 4.3 Maintainability
Data cleaning, feature flags, and visualization steps are organized cleanly for future updates.

### 4.4 Performance
Data transformations and charts across `403,248` rows run smoothly on a standard Windows PC without excessive memory overhead.

---

## 5. Future Enhancements (Out of Current Scope)
* Map 2-digit `NaicsSectorCode` codes to readable industry sector names in tables and charts.
* Investigate negative disbursement day records further using data-dictionary or domain context.
* Summarize key findings and charts into a short presentation or executive overview alongside `README.md`.
