# Findings report

Three things your data shows, each backed by one of your published tables.
Next week you'll ask your AI app these questions and check whether it gets the same answers.

## Finding 1

**What I found** (one or two sentences, with a number): Rwanda had the biggest improvement in electricity access among the countries in my dataset. It went from 22.8% to 63.9%, an increase of 41.1 percentage points. Kenya and Uganda were next, with increases of 34.6 and 33.0 points. I was interested to see that several of the countries with the largest improvements were in Sub-Saharan Africa.

**From table:** `course.main.electricity_fastest_improving`

**The query or row that shows it:** 

```
SELECT country, region, pct_first, pct_latest, change
FROM course.main.electricity_fastest_improving
ORDER BY change DESC
LIMIT 5;
```

**A question a user could ask the app to discover this:** 
Which countries had the largest increases in electricity access from 2015 to 2023?

## Finding 2

**What I found:** There is still a pretty large difference in electricity access between regions. In 2023, Sub-Saharan Africa had the lowest average at 56.1%, based on 48 countries with available data. Meanwhile, Europe & Central Asia and North America both averaged 100%. I expected some differences, but the gap between Sub-Saharan Africa and the other regions was larger than I thought.

**From table:** `course.main.electricity_by_region`

**The query or row that shows it:**

```
SELECT region, avg_access_pct, countries
FROM course.main.electricity_by_region
WHERE year = 2023
ORDER BY avg_access_pct DESC;

```

**A question a user could ask the app to discover this:** How did average electricity access compare across regions in 2023?

## Finding 3

**What I found:** Even though Sub-Saharan Africa had the lowest average electricity access in 2023, it also made the most progress between 2015 and 2023. Its average increased from 42.8% to 56.1%, a gain of 13.3 percentage points. South Asia had the second-largest increase at 9.9 points.

What stood out to me is that the region with the lowest access was also improving the fastest. However, there is still a considerable gap between Sub-Saharan Africa and most other regions.

**From table:** `course.main.electricity_by_region`

**The query or row that shows it:**

```
SELECT region,
       max(CASE WHEN year = 2015 THEN avg_access_pct END) AS access_2015,
       max(CASE WHEN year = 2023 THEN avg_access_pct END) AS access_2023,
       round(
           max(CASE WHEN year = 2023 THEN avg_access_pct END) -
           max(CASE WHEN year = 2015 THEN avg_access_pct END),
           1
       ) AS change_pp
FROM course.main.electricity_by_region
GROUP BY region
ORDER BY change_pp DESC;
```

**A question a user could ask the app to discover this:**
Which regions had the largest improvement in average electricity access between 2015 and 2023?

---

## What this data can't tell you

One limit a reader should know before trusting these findings (missing places, short time span, how values are collected):

One limitation is that electricity access does not tell us whether electricity is reliable or affordable. A country might have a high access rate but still experience frequent power outages. Also, the regional averages give each country equal weight regardless of its population, so they don't represent the percentage of people with electricity across an entire region. Some countries also have missing observations, which could affect comparisons over time.
