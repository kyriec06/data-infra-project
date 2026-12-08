
# Data Dictionary: Global Electricity Access

## Part 1 · About the project

**Project:** Electricity Access in Sub-Saharan Africa, 2015 to the latest available year. Global data is retained for regional comparisons.

**Source:** World Bank, World Development Indicators.

**Indicator:** EG.ELC.ACCS.ZS — Access to electricity (% of population).

**Source URL:** https://data.worldbank.org/indicator/EG.ELC.ACCS.ZS

**Time coverage:** 2015 to the latest available reporting year. The latest year with non-null electricity access observations is currently 2024, based on the verified pipeline run in December 2026.

**Refresh:** The data is retrieved directly from the World Bank API. The pipeline is scheduled to run weekly through GitHub Actions because the World Bank generally publishes electricity access data annually.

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
| year | integer | Observation year | 2015 onward |
| access_pct | number | Population with electricity access | Percent, 0–100; may be null |

The latest available reporting year must be calculated using non-null access_pct observations. A record with a missing value does not indicate that electricity access data is available for that year.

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

The earliest and latest available observations may not correspond exactly to 2015 and the latest reporting year when data is missing.

For comparisons between specific years or rankings using a common observation period, use electricity_access and require non-null observations in both years.

### Table 3: electricity_by_region

**What it is:** Average annual electricity access by region.

**One row is:** One region in one year.

**Built from:** electricity_access

| Column | Type | Meaning | Units |
|---|---|---|---|
| region | text | Geographic region | Text |
| year | integer | Observation year | 2015 onward |
| avg_access_pct | number | Arithmetic mean of available country access values | Percent |
| countries | integer | Number of countries with non-null observations | Count |

Regional averages are country-weighted, not population-weighted. Each included country contributes equally to the average.

Regional comparisons should use the same reporting year. Changes in country coverage may affect comparisons over time.

### Table 4: electricity_fastest_improving

**What it is:** The top 20 countries globally ranked by improvement in electricity access.

**One row is:** One country and region combination.

**Built from:** electricity_change

| Column | Type | Meaning | Units |
|---|---|---|---|
| country | text | Country name | Text |
| region | text | Geographic region | Text |
| pct_first | number | Earliest available electricity access | Percent |
| pct_latest | number | Latest available electricity access | Percent |
| change | number | Increase or decrease in electricity access | Percentage points |

This table contains a global ranking over each country's available observation period. For rankings within Sub-Saharan Africa, use electricity_access and calculate changes over the requested years.

## Part 3 · What this data cannot tell you

1. Electricity access does not measure electricity reliability, outage frequency, or service quality.
2. The dataset does not contain electricity prices, generation capacity, or energy consumption.
3. Regional averages are not population-weighted.
4. Missing observations may affect comparisons across countries and years.
5. Observed changes do not establish causal relationships between policies, investments, and electricity access.
6. The dataset cannot directly measure conditions after the latest available reporting year.
7. Weekly pipeline execution does not mean that new electricity access observations are published every week.

## Part 4 · Example questions

1. What is the latest available reporting year for electricity access data in Sub-Saharan Africa?
2. Which five countries in Sub-Saharan Africa had the largest improvements since 2015?
3. How did average electricity access compare across regions in the latest available year?
4. Which regions experienced the greatest improvement since 2015?
5. How did electricity access in Sub-Saharan Africa change over time?
