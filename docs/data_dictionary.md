# Data Dictionary — SpaceX Reliability Study

## Dataset Overview
- **File**: `data/processed/processed_dataset_v1.csv`
- **Format**: 192 rows × 9 columns
- **Structure**: 1 row per booster-mission observation (multi-booster launches like Falcon Heavy generate 3 rows per launch)
- **Date Range**: 2006–2022
- **Overall Success Rate**: 97.40% (187 successful booster-mission records out of 192 executed)
- **Data Quality**: 100% complete (0 null values, 0 duplicates)

---

## Column Definitions

### `launch_year` (Integer)
- **Type**: `int64`
- **Nullable**: No
- **Description**: Calendar year in which the launch occurred
- **Range**: 2006–2022
- **Source**: Derived from `launch_date` (`date_utc`) field in SpaceX API v4
- **Usage**: Temporal grouping, year-over-year trend analysis

### `launch_name` (String)
- **Type**: `object` (string)
- **Nullable**: No
- **Description**: Official mission name assigned by SpaceX or customer
- **Examples**: `"FalconSat"`, `"CRS-8"`, `"SES-10"`, `"Transporter-1"`
- **Source**: SpaceX API `/v4/launches` endpoint (`name` field)
- **Usage**: Mission identification

### `flight_number` (Integer)
- **Type**: `int64`
- **Nullable**: No
- **Description**: Sequential mission number in SpaceX's flight history
- **Range**: 1–187
- **Source**: SpaceX API `/v4/launches` endpoint
- **Usage**: Chronological ordering, mission sequencing analysis
- **Note**: In multi-booster missions (Falcon Heavy), all 3 boosters from the same launch share the same `flight_number`

### `success` (Boolean)
- **Type**: `bool`
- **Nullable**: No
- **Description**: Mission outcome — whether the primary orbital objective was achieved
- **Values**: `True` (successful) or `False` (failure)
- **Source**: SpaceX API `/v4/launches` endpoint (`success` field)
- **Usage**: Primary dependent variable for reliability analysis

### `rocket_name` (String)
- **Type**: `object` (string)
- **Nullable**: No
- **Description**: Name of the rocket family used for this launch
- **Values**: `"Falcon 1"`, `"Falcon 9"`, `"Falcon Heavy"`
- **Source**: SpaceX API `/v4/rockets` endpoint (joined on `rocket` ID)
- **Distribution in `processed_dataset_v1.csv`**:
  - **Falcon 1**: 5 rows (5 launches, 40.00% success)
  - **Falcon 9**: 178 rows (178 launches, 98.88% success)
  - **Falcon Heavy**: 9 rows (3 executed launches × 3 boosters each, 100.00% success)

### `core_id` (String)
- **Type**: `object` (string)
- **Nullable**: No
- **Description**: Unique identifier for the physical booster core used in the launch
- **Format**: 24-character hexadecimal string
- **Source**: SpaceX API `/v4/launches` → `cores[].core` field → matched to `/v4/cores` endpoint
- **Usage**: Individual booster tracking and reusability analysis

### `reuse_count` (Integer)
- **Type**: `int64`
- **Nullable**: No
- **Description**: Cumulative reuse count of the physical booster core from the `/v4/cores` dimension snapshot
- **Range**: 0–13 (Mean: 5.12)
- **Source**: SpaceX API `/v4/cores` endpoint (`reuse_count` field)
- **Usage**: Booster experience measure and dose-response variable
- **Architectural Note**: Extracted from the `/v4/cores` dimension table (`core_data.get('reuse_count')`), representing the cumulative reuse count of the core in the API snapshot (`0` = never reused; `1+` = reused core).

### `is_reused` (Boolean)
- **Type**: `bool`
- **Nullable**: No
- **Description**: Binary indicator of whether the booster belongs to the reused cohort (`reuse_count > 0`)
- **Values**: `True` (reused, $n=149$, 77.6%) or `False` (virgin/single-flight, $n=43$, 22.4%)
- **Source**: Derived from `reuse_count` (`is_reused = reuse_count > 0`)
- **Usage**: Primary independent variable comparing new vs. reused boosters

### `launch_date` (String)
- **Type**: `object` (string)
- **Nullable**: No
- **Description**: ISO 8601 formatted timestamp of launch time (UTC)
- **Format**: `"YYYY-MM-DDTHH:MM:SS.000Z"`
- **Examples**: `"2006-03-24T22:30:00.000Z"`, `"2016-04-08T20:43:00.000Z"`
- **Source**: SpaceX API `/v4/launches` endpoint (`date_utc` field)

---

## Loading the Data
```python
import pandas as pd

df = pd.read_csv('data/processed/processed_dataset_v1.csv')
```
