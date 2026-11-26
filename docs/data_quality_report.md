# Data Quality Assessment Report

**Status**: ✅ APPROVED FOR RELEASE  
**Dataset Version**: `v1.0 Final` (`data/processed/processed_dataset_v1.csv`)  

---

## Executive Summary

The SpaceX reliability dataset has been extracted, cleaned, and validated through the ETL pipeline in `notebooks/lucas_data_extraction.ipynb`. All **192 rows** contain complete, verified data with **0 null values** and **0 duplicates**.

| Metric | Value |
| :--- | :--- |
| **Total Rows (Booster-Mission Records)** | 192 |
| **Unique Executed Launches** | 186 |
| **Total Columns** | 9 |
| **Null Values** | 0 |
| **Duplicate Rows** | 0 |
| **Overall Success Rate** | 97.40% (187 / 192) |
| **Date Range** | 2006–2022 |

---

## Quality Issues Identified & Resolved

### Issue 1: Null Values in `success` and `core_id` Columns (23 rows)
**Status**: ✅ RESOLVED
- **Problem**: 23 rows out of the initial 215 extracted booster records had null `success` values (and 19 of those also had null `core_id` values).
- **Root Cause**: Planned/upcoming launches from late 2022 that had not yet been executed when the SpaceX API v4 snapshot was taken.
- **Resolution**: Filtered out via `df[df['success'].notna() & df['core_id'].notna()]`, yielding 192 complete records.

### Issue 2: Multi-Booster Missions (Falcon Heavy)
**Status**: ✅ VALIDATED (By Design)
- **Observation**: Each executed Falcon Heavy launch (3 executed launches in the cleaned dataset) generates 3 rows (9 rows total) — one for each booster core.
- **Rationale**: The unit of observation is the **booster per mission** (`1 row = 1 booster`), because `core_id`, `reuse_count`, and `is_reused` are physical booster attributes.

---

## Final Dataset v1.0 Composition

### 1. Rocket Family Distribution
| Rocket Family | Booster Rows ($n$) | Unique Launches | Successes | Success Rate |Period |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Falcon 1** | 5 | 5 | 2 | 40.00% | 2006–2009 |
| **Falcon 9** | 178 | 178 | 176 | 98.88% | 2010–2022 |
| **Falcon Heavy** | 9 | 3 | 9 | 100.00% | 2018–2022 |
| **Total** | **192** | **186** | **187** | **97.40%** | **2006–2022** |

### 2. Reusability Distribution
| Cohort | Booster Rows ($n$) | Share of Dataset | Successes | Failures | Success Rate |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Virgin (`is_reused = False`)** | 43 | 22.40% | 38 | 5 | 88.37% |
| **Reused (`is_reused = True`)** | 149 | 77.60% | 149 | 0 | 100.00% |
| **Difference** | — | — | — | — | **+11.63 pp** |

### 3. Booster Experience (`reuse_count`) Summary
- **Min**: 0 flights
- **Max**: 13 flights
- **Mean**: 5.12 flights
- **Median**: 4.00 flights
- **Std. Dev.**: 4.73 flights

---

## QA Validation Checklist
- ✅ All 23 unexecuted mission records removed (0 nulls across all 9 columns)
- ✅ 0 duplicate records
- ✅ Schema and data types verified (`int64`, `bool`, `string`)
- ✅ Multi-booster representation validated (Falcon Heavy = 3 cores/launch)
- ✅ Frozen as `data/processed/processed_dataset_v1.csv`
