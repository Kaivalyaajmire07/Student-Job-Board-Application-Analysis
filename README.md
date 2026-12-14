# Student Job Board Application Analysis

## Files
- `analysis.ipynb`: reproducible Python analysis.
- `cleaned_applications.csv`: deduplicated and standardized dataset.
- `analysis_tables.xlsx`: summary tables, including source-by-role rates.
- `shortlisting_by_steps.png`: chart for question 2.
- `manager_note.txt`: approximately 200-word management note.

## Cleaning decisions
1. Removed 6 duplicate `application_id` records. The duplicate rows were exact duplicates.
2. Standardized `work_mode` and `source` casing/spacing.
3. Kept 15 missing `source` values as `unknown`; did not infer a source.
4. Preserved blank `days_to_first_reply` values as missing, interpreted per the task as no reply yet.
5. Parsed `applied_on` as a date. No rows were removed for missing reply dates.

## Metric definitions
- Hires per 100 applications = hires / applications * 100.
- Shortlisting rate = shortlisted yes / applications in group * 100.
- Average reply days = mean of non-missing `days_to_first_reply` values only.
- No-reply share = missing `days_to_first_reply` / all applications in group * 100.

## Re-run
Install: `pandas`, `numpy`, `matplotlib`, `openpyxl`, `scipy`.
Open `analysis.ipynb` in Jupyter and run all cells.
