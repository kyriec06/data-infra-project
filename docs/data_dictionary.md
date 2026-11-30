
# Data Dictionary: Global Electricity Access

## Part 1 · About the project

**Project:** Global Electricity Access, 2015–2023.

**Source:** World Bank, World Development Indicators.

**Indicator:** EG.ELC.ACCS.ZS — Access to electricity (% of population).

**Source URL:** https://data.worldbank.org/indicator/EG.ELC.ACCS.ZS

**Time coverage:** 2015–2023.

**Refresh:** The data is retrieved from the World Bank API whenever the pipeline runs.

**Removed on purpose:** Regional and income group aggregate records are excluded from the source data. Analytical summaries exclude missing electricity access values.

## Part 2 · The tables

### Table 1: electricity_access

**What it is:** Country-level annual electricity access data.

**One row is:** One country in one year.

**Built from:** raw

| Column | Type | Meaning | Units |
|---|---|---|---|
| country_code | text | Country identifier | Country code |
| country | text | Country name | Text |
| region | text | World Bank geographic region | Text |
| income_level | text | World Bank income classification | Text |
| year | integer | Observation year | 2015–2023 |
| access_pct | number | Population with electricity access | Percent, 0–100; may be null |

### Table 2: electricity_change

**What it is:** Change in electricity access over the available observation period.

**One row is:** One country and region combination.

**Built from:** electricity_access

| Column | Type | Meaning | Units |
|---|---|---|---|
| country | text | Country name | Text |
| region | text | Geographic region | Text |
| pct_first | number | Earliest available electricity access value | Percent |
| pct_latest | number | Latest available electricity access value | Percent |
| change | number | Latest value minus earliest value | Percentage points |

The earliest and latest available observations may not correspond exactly to 2015 and 2023 when data is missing.

### Table 3: electricity_by_region

**What it is:** Average annual electricity access by region.

**One row is:** One region in one year.

**Built from:** electricity_access

| Column | Type | Meaning | Units |
|---|---|---|---|
| region | text | Geographic region | Text |
| year | integer | Observation year | 2015–2023 |
| avg_access_pct | number | Arithmetic mean of available country access values | Percent |
| countries | integer | Number of countries with non-null observations | Count |

Regional averages are country-weighted, not population-weighted. Each included country contributes equally to the average.

### Table 4: electricity_fastest_improving

**What it is:** The top 20 countries ranked by improvement in electricity access.

**One row is:** One country and region combination.

**Built from:** electricity_change

| Column | Type | Meaning | Units |
|---|---|---|---|
| country | text | Country name | Text |
| region | text | Geographic region | Text |
| pct_first | number | Earliest available electricity access | Percent |
| pct_latest | number | Latest available electricity access | Percent |
| change | number | Increase or decrease in electricity access | Percentage points |

## Part 3 · What this data cannot tell you

1. Electricity access does not measure electricity reliability, outage frequency, or service quality.
2. The dataset does not contain electricity prices, generation capacity, or energy consumption.
3. Regional averages are not population-weighted.
4. Missing observations may affect comparisons across countries and years.
5. Observed changes do not establish causal relationships between policies, investments, and electricity access.
6. The dataset cannot directly measure conditions after 2023.

## Part 4 · Example questions

1. Which countries had the largest improvements in electricity access?
2. How did average electricity access compare across regions in 2023?
3. Which regions experienced the greatest improvement between 2015 and 2023?
4. How did electricity access in Sub-Saharan Africa change over time?
