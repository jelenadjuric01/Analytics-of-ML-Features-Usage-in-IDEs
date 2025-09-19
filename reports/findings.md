## Workflow Overview

1. **Environment & Repo Setup**
   - Install deps from `requirements.txt`.
   - Configure notebook display options for readability.

2. **Data Ingestion & Schema Validation**
   - Load CSV from `data/`.
   - Verify required columns: `uuid, day_id, license, model, feature, requests_cnt, spent_amount`.
   - Warn (not fail) on extra columns.

3. **Type Casting & Standardization**
   - Parse `day_id` → datetime.
   - Cast `requests_cnt` → nullable Int (`Int64`), `spent_amount` → `float64`.
   - Trim strings for `uuid`, `license`, `model`, `feature`.

4. **Data Quality Checks**
   - Flag invalids: negative `requests_cnt` / `spent_amount`, invalid dates.
   - Clip negatives to 0 **but keep flags** for reporting.
   - Null-rate overview per column.

5. **Derived Features**
   - Add `month` (YYYY-MM) and ISO `week`.
   - Compute `avg_spend_per_request = spent_amount / requests_cnt` with zero-division guard.

6. **Caching Clean Data**
   - Save cleaned dataset to Parque, with CSV fallback on failure.

7. **De-duplication Audit**
   - Check uniqueness of daily aggregates per key `(uuid, day_id, feature)`.

8. **Baseline EDA**
   - Shape, basic stats, smart `value_counts()` for low-cardinality fields.
   - Daily totals: line charts for `requests_cnt` and `spent_amount`.
   - Top-N mix tables by `model`, `feature`, `license`.

9. **Relationships & Trends**
   - Correlation (Pearson) between `requests_cnt` and `spent_amount`.
   - Scatter plot to spot outliers (high spend per modest requests).
   - Heatmaps: **model × feature** for requests/spend.
   - Weekly/monthly aggregations to track mix shifts over time.

10. **Reporting**
    - Summarize key findings with referenced charts/tables.
    - Provide actionable recommendations (efficiency, model/feature focus, license insights).
    - Note limitations (daily aggregation, observational analysis) and reproducibility notes.

**Artifacts:** one reproducible notebook (`notebooks/01_analysis.ipynb`) + cached clean file (`data/da_internship_task_dataset.parquet`).


## Analysis


