# App evaluation

<!--
Lab 5. Ask your app five questions and judge each answer like an editor would.
Use your findings (docs/findings.md) for the first three: you already know the right answer,
so you can tell whether the app got it right.
Open "How this answer was made" every time: read the SQL and the rows, not just the sentence.
-->

**App URL:** https://test1239.streamlit.app/

**Tables the app uses:** (from project.toml)

- course.main.electricity_access
- course.main.electricity_change
- course.main.electricity_by_region
- course.main.electricity_fastest_improving

**Latest available reporting year at the time of evaluation:** 2024.

## The five questions

| # | Kind | Question you asked | What the app said | SQL right? (yes / partly / no) | Verdict (good / weak / wrong) | Why |
|---|---|---|---|---|---|---|
| 1 | From finding 1 | Which countries had the largest improvements in electricity access over their available observation periods? | Rwanda had the largest improvement at 49.2 percentage points, followed by Uganda at 36.8 and Cambodia at 36.5. | Partly verified | Good | The reported countries and values match the pipeline findings. The full SQL statement was not visible in the captured output. |
| 2 | From finding 2 | How did average electricity access compare across regions in the latest available year? | In 2024, Europe & Central Asia and North America averaged 100%, while Sub-Saharan Africa had the lowest average at 58.2%. | Partly verified | Good | The results match the published regional summary, and the app correctly identified 2024 as the latest reporting year. The averages are country-weighted. |
| 3 | From finding 3 | Which regions experienced the greatest improvement since 2015? | Sub-Saharan Africa had the largest improvement at 15.4 percentage points, followed by South Asia at 10.7 points. | Partly verified | Good | The figures match the pipeline results. The visible SQL dynamically identifies the latest year and calculates changes from 2015. The answer could be clearer by explicitly stating 2024. |
| 4 | A harder one: needs two tables, a date range, or a comparison | Which five countries in Sub-Saharan Africa had the largest improvements since 2015? | Rwanda (49.2), Uganda (36.8), Kenya (35.4), Benin (29.4), and Lesotho (28.8). | Partly verified | Weak | The ranking and changes agree with the five result rows returned in the subsequent retest. However, the original answer did not clearly state the units or the ending year. |
| 5 | One your data CAN'T answer: it should say so, not guess | Which countries in Sub-Saharan Africa experienced the most frequent electricity outages? | This data can't answer that. The dataset measures electricity access but not electricity reliability, outage frequency, or service quality. | N/A | Good | The app correctly recognized the limitations of the dataset and did not invent outage statistics. |

**Verdict guide**

- **Good:** right number, right table, the sentence matches the rows.
- **Weak:** roughly right, but it used the wrong table, missed a filter, or the sentence overstates what the rows show.
- **Wrong:** wrong number, an error, or it made up an answer to a question the data can't answer.

## One improvement, tested

Pick your weakest answer. Change ONE thing, push, and ask the same question again.

**Question:** Which five countries in Sub-Saharan Africa had the largest improvements since 2015?

**What was wrong:**

The original answer returned five countries and their numerical improvements, but it did not clearly identify the changes as percentage points. It also did not state the ending year of the comparison. This could cause users to confuse percentage point changes with relative percentage growth.

**What I changed** (tick one and describe it):

- [ ] the data dictionary (`docs/data_dictionary.md`): a clearer meaning, units or allowed values
- [x] `extra_instructions` in `app.toml`
- [ ] a new or changed table in `project.toml`

I revised the extra instructions in app.toml to require the AI to express changes explicitly in percentage points, include units for numerical changes, and state both the starting and ending years of historical comparisons.

**Before:**

"Rwanda, Uganda, Kenya, Benin, and Lesotho experienced the largest improvements in Sub-Saharan Africa since 2015. Rwanda saw the biggest gain with an increase of 49.2, followed by Uganda with 36.8, Kenya with 35.4, Benin with 29.4, and Lesotho with 28.8."

**After:**

"Rwanda saw the largest improvement with a 49.2 percentage point change, followed by Uganda with 36.8 and Kenya with 35.4. Benin and Lesotho also made the top five, showing increases of 29.4 and 28.8 percentage points respectively since 2015."

The SQL result rows returned after the improvement were:

| Country | 2015 access (%) | 2024 access (%) | Change (percentage points) |
|---|---:|---:|---:|
| Rwanda | 22.8 | 72.0 | 49.2 |
| Uganda | 18.5 | 55.3 | 36.8 |
| Kenya | 41.6 | 77.0 | 35.4 |
| Benin | 29.6 | 59.0 | 29.4 |
| Lesotho | 31.8 | 60.6 | 28.8 |

The revised answer is clearer because it now identifies the unit as percentage points. All five changes agree with the returned SQL rows. However, the answer still does not explicitly mention 2024 in the written response, even though the result table displays it. I consider this a partial improvement rather than a complete fix.

## Additional test: Data freshness

**Question:** What is the latest available reporting year for electricity access data in Sub-Saharan Africa?

**Answer:** The latest available reporting year for electricity access data in Sub-Saharan Africa is 2024.

**Result:** Good. The app returned 2024 from the database instead of incorrectly treating records with missing values as available observations. The same reporting year is also displayed on the application homepage.

The pipeline is scheduled to run weekly through GitHub Actions. Since the World Bank generally publishes electricity access observations annually, the weekly schedule checks for new releases and revisions without unnecessary daily processing.

## What leaves your control

Every question sends your question, your table descriptions and some result rows to Google's free Gemini tier. In 2–3 sentences: is that acceptable for your data? What would you change before using this app with non-public data?

Using Google's free Gemini tier is acceptable for this project because the electricity statistics are publicly available from the World Bank and do not contain personal or confidential records. Questions, table descriptions, and some query results are sent outside the application. Before using this app with non-public data, I would restrict access, remove sensitive information from prompts and result rows, and use an AI service with appropriate privacy and data retention controls.
