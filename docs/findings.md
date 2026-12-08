# Findings report

Three things your data shows, each backed by one of your published tables.
Next you'll ask your AI app these questions and check whether it gets the same answers.

These findings are based on the December 2026 pipeline run, for which the latest available reporting year was 2024.

## Finding 1

**What I found** (one or two sentences, with a number): Rwanda had the biggest improvement in electricity access among the countries in my dataset over their available observation periods. It went from 22.8% to 72.0%, an increase of 49.2 percentage points. Uganda and Cambodia were next, with increases of 36.8 and 36.5 points. I was interested to see that four of the five countries with the largest improvements were in Sub-Saharan Africa.

**From table:** `course.main.electricity_fastest_improving`

**The query or row that shows it:**

```sql
SELECT country, region, pct_first, pct_latest, change
FROM course.main.electricity_fastest_improving
ORDER BY change DESC, country
LIMIT 5;
```

**A question a user could ask the app to discover this:**

Which countries had the largest improvements in electricity access over their available observation periods?

## Finding 2

**What I found:** There is still a pretty large difference in electricity access between regions. In 2024, Sub-Saharan Africa had the lowest average at 58.2%, based on 48 countries with available data. Meanwhile, Europe & Central Asia and North America both averaged 100.0% when rounded to one decimal place. Even with the latest data, the gap between Sub-Saharan Africa and the other regions remains considerable.

**From table:** `course.main.electricity_by_region`

**The query or row that shows it:**

```sql
SELECT region, year, avg_access_pct, countries
FROM course.main.electricity_by_region
WHERE year = (
    SELECT MAX(year)
    FROM course.main.electricity_by_region
)
ORDER BY avg_access_pct DESC;
```

**A question a user could ask the app to discover this:**

How did average electricity access compare across regions in the latest available year?

## Finding 3

**What I found:** Even though Sub-Saharan Africa had the lowest average electricity access in 2024, it also made the most progress between 2015 and 2024. Its average increased from 42.8% to 58.2%, a gain of 15.4 percentage points. South Asia had the second-largest increase at 10.7 points.

What stood out to me is that the region with the lowest access was also improving the fastest. However, there is still a considerable gap between Sub-Saharan Africa and most other regions.

**From table:** `course.main.electricity_by_region`

**The query or row that shows it:**

```sql
WITH latest AS (
    SELECT MAX(year) AS latest_year
    FROM course.main.electricity_by_region
)
SELECT region,
       latest_year,
       MAX(CASE WHEN year = 2015 THEN avg_access_pct END) AS access_2015,
       MAX(CASE WHEN year = latest_year THEN avg_access_pct END) AS access_latest,
       ROUND(
           MAX(CASE WHEN year = latest_year THEN avg_access_pct END) -
           MAX(CASE WHEN year = 2015 THEN avg_access_pct END),
           1
       ) AS change_pp
FROM course.main.electricity_by_region
CROSS JOIN latest
WHERE year IN (2015, latest_year)
GROUP BY region, latest_year
HAVING COUNT(DISTINCT year) = 2
ORDER BY change_pp DESC;
```

**A question a user could ask the app to discover this:**

Which regions had the largest improvement in average electricity access between 2015 and the latest available year?

---

## What this data can't tell you

One limit a reader should know before trusting these findings (missing places, short time span, how values are collected):

One limitation is that electricity access does not tell us whether electricity is reliable or affordable. A country might have a high access rate but still experience frequent power outages. Also, the regional averages give each country equal weight regardless of its population, so they do not represent the percentage of people with electricity across an entire region. Some countries also have missing observations, which could affect comparisons over time.

Another limitation is the delay between the observation year and the publication date. Although the pipeline runs weekly and retrieves the latest available data from the World Bank API, the World Bank generally publishes electricity access data annually. Therefore, the application cannot directly measure current conditions beyond the latest available reporting year.
