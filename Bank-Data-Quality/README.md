# Bank Customer Data Quality Dashboard

A Power BI dashboard that finds data quality problems in bank customer records. All data is synthetic, created for practice. It contains no real customer information.

## Dashboard

### What it checks

| Check |	Rule |
|---|---|
| CNIC | Missing, or written without dashes
| Phone | Missing, or wrong length
| City | Not exactly Karachi, Lahore or Islamabad (case or spacing issues)
| Opening date | Date in the future
| Duplicates | Repeated CustomerID (counted separately)

### Results

- Total records: 1,000
- Duplicate records: 30
- Records failing at least one field check: 236
- Quality score: 76.40% (field checks only, duplicates not included)
- F-10 has the most error records, but Clifton has the lowest quality percentage.
