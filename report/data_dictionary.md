# Data Dictionary

## Project: Vaccination Data Analysis and Visualization

This document describes the datasets used in the Vaccination Data Analysis project.

---

# Dataset 1: Coverage Data

**File:** `coverage-data.xlsx`

**Description:**
Contains vaccination coverage information for different countries, years, and vaccine types.

| Column | Description |
|--------|-------------|
| group | Country grouping |
| code | ISO Alpha-3 country code |
| name | Country name |
| year | Reporting year |
| antigen | Vaccine code |
| antigen_description | Vaccine name/description |
| coverage_category | Coverage reporting category |
| coverage_category_description | Description of coverage category |
| target_number | Target population for vaccination |
| doses | Number of vaccine doses administered |
| coverage | Vaccination coverage (%) |

---

# Dataset 2: Incidence Rate Data

**File:** `incidence-rate-data.xlsx`

**Description:**
Contains disease incidence rates across countries and years.

| Column | Description |
|--------|-------------|
| group | Country grouping |
| code | ISO Alpha-3 country code |
| name | Country name |
| year | Reporting year |
| disease | Disease code |
| disease_description | Disease name |
| denominator | Population denominator used for incidence calculation |
| incidence_rate | Disease incidence rate |

---

# Dataset 3: Reported Cases

**File:** `reported-cases-data.xlsx`

**Description:**
Contains reported disease cases by country and year.

| Column | Description |
|--------|-------------|
| group | Country grouping |
| code | ISO Alpha-3 country code |
| name | Country name |
| year | Reporting year |
| disease | Disease code |
| disease_description | Disease name |
| cases | Number of reported cases |

---

# Dataset 4: Vaccine Introduction

**File:** `vaccine-introduction-data.xlsx`

**Description:**
Contains information about vaccine introduction across countries.

| Column | Description |
|--------|-------------|
| iso_3_code | ISO Alpha-3 country code |
| country_name | Country name |
| who_region | WHO region |
| year | Reporting year |
| description | Vaccine description |
| intro | Indicates whether the vaccine was introduced |

---

# Dataset 5: Vaccine Schedule

**File:** `vaccine-schedule-data.xlsx`

**Description:**
Contains vaccine schedules, target populations, and administration details.

| Column | Description |
|--------|-------------|
| iso_3_code | ISO Alpha-3 country code |
| country_name | Country name |
| who_region | WHO region |
| year | Reporting year |
| vaccine_code | Vaccine code |
| vaccine_description | Vaccine description |
| schedule_rounds | Vaccine dose number |
| target_pop | Target population |
| target_pop_description | Description of the target population |
| geoarea | Geographic area |
| age_administered | Age at administration |
| source_comment | Additional comments |

---

# Data Cleaning Summary

The following cleaning steps were applied to the datasets:

- Renamed column names to lowercase.
- Replaced spaces with underscores.
- Converted year columns to integer format.
- Removed rows with missing essential fields.
- Preserved valid rows even when optional fields contained missing values.
- Saved cleaned datasets into the `cleaned_data/` directory.

---

# Project Workflow

```text
Raw Excel Files
       ↓
Data Cleaning (Python)
       ↓
Exploratory Data Analysis (EDA)
       ↓
Cleaned CSV Files
       ↓
MySQL Database
       ↓
SQL Analysis
       ↓
Power BI Dashboard
       ↓
GitHub Repository
```