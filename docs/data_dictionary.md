# Data dictionary

This document describes the four tables I created using World Bank electricity access data from 2015 to 2023. The tables show electricity access by country, changes over time, and differences between regions.

## 1. Electricity Access

**Table name on MotherDuck:** `course.main.electricity_access`

**One row is:** One country in one year.

**Source:** World Bank, Access to electricity (% of population).

https://data.worldbank.org/indicator/EG.ELC.ACCS.ZS

**Refreshed:** The GitHub Actions pipeline runs daily and retrieves the full dataset for 2015–2023.

**Removed on purpose:** The pipeline removed 441 regional and income-group aggregate records from the original 2,394 API records, leaving 1,953 country-level observations. I wanted to compare individual countries without mixing them with regional totals.

### Columns

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| country_code | VARCHAR | Three-letter country identifier | ISO3-style code | AFG |
| country | VARCHAR | Country name | Text | Afghanistan |
| region | VARCHAR | Geographic region | Text | South Asia |
| income_level | VARCHAR | World Bank income classification | Text | Low income |
| year | BIGINT | Observation year | 2015–2023 | 2023 |
| access_pct | DOUBLE | Population with access to electricity | Percentage, 0–100 | 85.3 |

## 2. Electricity Change

**Table name on MotherDuck:** `course.main.electricity_change`

**One row is:** One country, showing how its electricity access changed between its earliest and latest available observations in the selected period.

**Source:** Calculated from `course.main.electricity_access`.

**Refreshed:** Rebuilt whenever the daily pipeline runs.

**Removed on purpose:** Countries without any available electricity access measurements are excluded from this table.

### Columns

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| country | VARCHAR | Country name | Text | Rwanda |
| region | VARCHAR | Geographic region | Text | Sub-Saharan Africa |
| pct_first | DOUBLE | Electricity access in the earliest available year | Percentage | 22.8 |
| pct_latest | DOUBLE | Electricity access in the latest available year | Percentage | 63.9 |
| change | DOUBLE | Difference between latest and earliest access | Percentage points | 41.1 |

This table contains 215 countries with available measurements.

## 3. Electricity by Region

**Table name on MotherDuck:** `course.main.electricity_by_region`

**One row is:** One region in one year.

**Source:** Calculated from `course.main.electricity_access`.

**Refreshed:** Rebuilt whenever the daily pipeline runs.

**Removed on purpose:** Records with missing electricity access values are excluded from the average. Regional and income-group aggregates were already removed from the source table.

### Columns

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| region | VARCHAR | Geographic region | Text | Sub-Saharan Africa |
| year | BIGINT | Observation year | 2015–2023 | 2023 |
| avg_access_pct | DOUBLE | Average electricity access across countries with data in that region | Percentage | 56.1 |
| countries | BIGINT | Number of countries included in the regional average | Count | 48 |

This table contains 63 region-year records.

The average gives each country equal weight, regardless of population size.

## 4. Electricity Fastest Improving

**Table name on MotherDuck:** `course.main.electricity_fastest_improving`

**One row is:** One country ranked among the 20 largest increases in electricity access.

**Source:** Calculated from `course.main.electricity_change`.

**Refreshed:** Rebuilt whenever the daily pipeline runs.

**Removed on purpose:** Only the 20 countries with the largest positive changes are retained. Other countries remain available in the `electricity_change` table.

### Columns

| Column | Type | What it means | Units or allowed values | Example |
|---|---|---|---|---|
| country | VARCHAR | Country name | Text | Rwanda |
| region | VARCHAR | Geographic region | Text | Sub-Saharan Africa |
| pct_first | DOUBLE | Earliest available electricity access percentage | Percentage | 22.8 |
| pct_latest | DOUBLE | Latest available electricity access percentage | Percentage | 63.9 |
| change | DOUBLE | Increase or decrease in electricity access | Percentage points | 41.1 |

This table contains 20 countries.

---

## What this data can't tell you

First, electricity access does not tell us whether electricity is reliable or affordable. A country can have a high access rate but still experience frequent outages.

Second, the data only covers 2015 to 2023. It cannot tell us what happened after that period, and some countries have missing measurements.

Third, the regional averages give every country equal weight. They are useful for comparing countries within regions, but they do not represent the actual percentage of the region's total population with electricity access.

## Example questions it can answer

1. Which countries had the largest improvements in electricity access between 2015 and 2023?
2. How did average electricity access compare across regions in 2023?
3. Which regions experienced the largest increases in average electricity access between 2015 and 2023?