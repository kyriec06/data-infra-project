# Lab 3 · Reflection and project dataset choice

**Name: Bin Cheng
**Due:** Sunday, November 15 at 11:59 PM

Answer in a few sentences each. Specific beats long.

**1. Your checks.** Which of your five checks would you be most worried to see fail, and what would go wrong downstream if it did? The check I would be most concerned about is the unique country-year key check. If the same country appeared multiple times for the same year, it could lead to double counting and incorrect comparisons. I initially found duplicate keys because some World Bank regional and income-group records had blank country codes. After checking the data, I used country and year to verify uniqueness, and the final check returned no duplicates.

**2. Local vs. cloud.** Your data now lives in two places: `lab3.duckdb` in your Codespace and a table on MotherDuck. When would you want each one? I would use the local lab3.duckdb database when cleaning data, testing SQL queries, and checking for errors. It is easier to experiment locally before publishing anything. MotherDuck is more useful for storing validated data that I want to access from other applications or share across my project. I would test my data locally first, then publish it once the checks pass.

**3. The reading.** *Fundamentals of Data Engineering* Chapter 7 describes ingestion as more than "download the file": how often data arrives, whether you take a full copy or only what changed, and what happens when the source changes its format. Pick one of those and say how it applies to your API. One important ingestion decision is whether to download the full dataset each time or only retrieve new records. For my World Bank electricity access dataset, I would use a full refresh because the dataset is relatively small and historical values may be revised. This approach also makes it easier to keep the pipeline consistent, although I would still check whether the source changed its structure.

---

## Project dataset choice

**API name and link to its documentation:** World Bank Indicators API, Access to electricity (% of population), Indicator EG.ELC.ACCS.ZS.

Documentation: https://datahelpdesk.worldbank.org/knowledgebase/articles/889392

**The request URL you used** (no keys or tokens in it): https://api.worldbank.org/v2/country/all/indicator/EG.ELC.ACCS.ZS?format=json&date=2015:2023&per_page=500

**Sample response** (paste 1–2 records, or a short excerpt):

```
A shortened excerpt from one API record:

{
  "country": {
    "id": "ZH",
    "value": "Africa Eastern and Southern"
  },
  "countryiso3code": "AFE",
  "date": "2023",
  "value": 50.6675157944854
}
```

**What one row means (the grain):** One row represents the percentage of the population with access to electricity for one country or regional aggregate in one year. The analysis pipeline removes regional and income-group aggregates, leaving country-level observations.

**Why it fits your project idea** (2–3 sentences): I am interested in how electricity infrastructure affects regional development and economic activity. This dataset helps me understand differences in electricity access across countries and how those differences have changed over time. Although it does not measure data center electricity demand directly, it provides useful background for studying infrastructure availability and development.

---

## Set up your MotherDuck token (do this once)

Your token is a password. It goes in a Codespaces secret, **never** in a notebook, a file, or an AI chat.

1. Go to **app.motherduck.com** → click your name (bottom left) → **Settings** → **Access Tokens** → **Create token**. Name it `codespaces`, then copy it.
2. Go to **github.com** → your profile picture → **Settings** → **Codespaces** (left menu) → **New secret**.
3. Name: `MOTHERDUCK_TOKEN` (GitHub shows secret names in capitals). Value: paste the token. Under **Repository access**, pick your course repo. Click **Add secret**.
4. Back in your Codespace, a banner may offer to reload. If not: **Cmd+Shift+P** → type **Rebuild** → choose **Codespaces: Rebuild Container**, or stop and restart the Codespace.
5. Rerun cell A7. It should print `rows_in_cloud`.

---

**Checklist before you submit**

- [Done] `notebooks/lab3_live_data.ipynb`: Part A run in class; Part B completed with your own API (two or more pages, five checks with a why for each, written to MotherDuck)
- [Done] This file answered, including the project dataset choice
- [Done] No token anywhere in your files: tokens start with `eyJ`, so search your repo (Cmd+Shift+F) for `eyJ`
- [Done] Notebook saved (Cmd+S), then committed and pushed
- [ ] Repo URL submitted on CourseWorks
