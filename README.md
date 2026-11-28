# Healthcare Data Governance and Cleaning

Cleaning and governance of a synthetic, de-identified patient sample (10 records, 10 columns).

## Files

| File | What it is |
|---|---|
| Healthcare_Data_Governance.xlsx | Main workbook: README, Raw_Data, Field_Classification, Validation_Rules (live formula checks), Clean_Data, Exception_Log, Data_Dictionary |
| raw_patients.csv | Untouched original data |
| clean_patients.csv | Clean dataset (original columns + SystolicBP, DiastolicBP) |
| data_dictionary.csv | One row per column: meaning, type, allowed values, privacy group |
| exception_log.csv | Every issue, observation and action taken |

## Result

- 15 validation rules (types, ranges, missing values, duplicate IDs, format): all passed.
- 0 values changed, 0 rows removed, 0 values imputed.
- One mechanical change: BloodPressure ("138/88") split into two numeric columns; original kept.
- Flagged for review, not changed: PAT-210 dose 0.05 mg (plausible for levothyroxine), cholesterol unit not stated.

## Principles

No clinical value is invented. Raw data is never overwritten. Every decision is logged.
