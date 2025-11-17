# WFP Somali Region – Process Monitoring Cleaner & KPI Summary (Streamlit v4)

This Streamlit app is designed for **WFP Jijiga Area Office – M&E / RAM Unit** to:
- Upload raw **MoDA / Excel / CSV** process monitoring exports.
- Clean and standardize the data, and convert it into a **Tableau-ready long-format dataset**.
- Quickly explore **basic KPI summaries** on a second tab (page) for QA and rapid insight.

## Features

**Page 1 – Cleaning & Tableau Prep**
- Deduplicate column names (append `_1`, `_2` as needed).
- Drop Kobo/system columns (`_id`, `_uuid`, `_submission_time`, `starttime`, `endtime`, etc.).
- Standardize location & admin fields:
  - `region`, `sub_office`, `zone`, `woreda`, `kebele`, `village`
  - `fdp_name`, `tsfp_center`, `market_name`
  - `partner_name`, `visit_date`, `monitoring_year`, `monitoring_month`, `enumerator`
- Detect metadata vs indicator fields.
- Generate:
  - **Cleaned wide-format Excel file**.
  - **Long-format CSV** with `indicator_name` and `indicator_value` for Tableau / Power BI.

**Page 2 – Basic KPI Summaries**
- Uses the long-format dataset created on Page 1.
- Gives basic counts (rows, number of KPIs, metadata fields).
- Lets you:
  - Filter by sub office, woreda, FDP/TSFP/market, and partner (if available).
  - Pick any `indicator_name` (KPI) and see:
    - N, non-null values, and mean (if numeric).
    - Distribution plot (numeric or categorical).

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

Then open the URL shown in your terminal (usually http://localhost:8501).

## Recommended workflow

1. Export raw MoDA/ODK/Excel/CSV from the field monitoring system.
2. On **Page 1**, upload the file, choose sheet (if Excel), and keep defaults:
   - ✅ Drop Kobo/system fields
   - ✅ Standardize key metadata fields
   - ✅ Generate long-format dataset
3. Download:
   - `PM_Cleaned_Wide*.xlsx` → archive, QA, Excel pivots.
   - `PM_LongFormat_Tableau*.csv` → connect to Tableau / Power BI (and join to your indicator metadata table).
4. Move to **Page 2 – Basic KPI Summaries** to sanity-check key indicators before loading into dashboards.
