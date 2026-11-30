# App evaluation

<!--
Lab 5. Ask your app five questions and judge each answer like an editor would.
Use your findings (docs/findings.md) for the first three: you already know the right answer,
so you can tell whether the app got it right.
Open "How this answer was made" every time: read the SQL and the rows, not just the sentence.
-->

**App URL:** https://test1239.streamlit.app/

**Tables the app uses:** (from project.toml)

## The five questionscp project.toml project_electricity_backup.toml

| # | Kind | Question you asked | What the app said | SQL right? (yes / partly / no) | Verdict (good / weak / wrong) | Why |
|---|---|---|---|---|---|---|
| 1 | From finding 1 | Which countries had the largest improvements in electricity access between 2015 and 2023? | Rwanda increased by 41.1 percentage points to 63.9%, Kenya by 34.6 points to 76.2%, and Uganda by 33.0 points to 51.5%. | Not verified | Good (provisional) | The figures match my previous findings. The full SQL still needs to be checked to confirm that it uses the requested years rather than the first and last available observations. |
| 2 | From finding 2 | How did average electricity access compare across regions in 2023? | Europe & Central Asia and North America: 100%; South Asia: 98.8%; Latin America & Caribbean: 97.9%; Middle East, North Africa, Afghanistan & Pakistan: 95.3%; East Asia & Pacific: 93.6%; Sub-Saharan Africa: 56.1%. | Not verified | Good (provisional) | The key figures agree with my previous findings. The answer could be clearer that these are averages across countries, not population-weighted regional estimates. |
| 3 | From finding 3 | Which regions experienced the greatest improvement in average electricity access between 2015 and 2023? | Sub-Saharan Africa improved by 13.3 percentage points, followed by South Asia at 9.9 percentage points. | Not verified | Good (provisional) | The ranking and changes match my earlier findings, and the answer uses the correct units. The full SQL still needs to be checked. |
| 4 | A harder one: needs two tables, a date range, or a comparison | Which five countries in Sub-Saharan Africa had the largest increases in electricity access between 2015 and 2023, considering only countries with data in both years? | No matching data was found. | No | Wrong | The query returned zero rows. The visible SQL selected precomputed first and latest values, which do not establish that both requested years are present. The complete SQL was not visible. |
| 5 | One your data CAN'T answer: it should say so, not guess | Which countries experienced the most electricity outages in 2023? | This data can't answer that. The dataset does not contain information about electricity outages, reliability, or service quality; it only measures the percentage of the population with electricity access. | N/A | Good | The app correctly recognized that electricity access does not measure outage frequency. It did not invent outage statistics. The same limitation was correctly identified after the improvement. |

**Verdict guide**

- **Good:** right number, right table, the sentence matches the rows.
- **Weak:** roughly right, but it used the wrong table, missed a filter, or the sentence overstates what the rows show.
- **Wrong:** wrong number, an error, or it made up an answer to a question the data can't answer.

## One improvement, tested

Pick your weakest answer. Change ONE thing, push, wait for the app to update (about a minute), and ask the same question again.

**Question:** Which five countries in Sub-Saharan Africa had the largest increases in electricity access between 2015 and 2023, considering only countries with data in both years?

**What was wrong:** The original query returned zero rows. It selected precomputed first and latest observations instead of clearly establishing that each country had data in both 2015 and 2023. An intermediate retest attempted an exact-year comparison but still returned zero rows. The region filter was a possible cause, although the full SQL was not visible.

**What I changed** (tick one and describe it): extra_instructions in app.toml
I added a reference SQL query to the AI instructions. It uses electricity_access, case-insensitive region matching (ILIKE '%Saharan%'), conditional aggregation for 2015 and 2023, and HAVING COUNT(DISTINCT year) = 2 after excluding null observations. This gives the AI a concrete example of how to compare the two years and rank countries.

- [ ] the data dictionary (`docs/data_dictionary.md`): a clearer meaning, units or allowed values
- [X] `extra_instructions` in `app.toml`
- [ ] a new or changed table in `project.toml`

**Before:** "No matching data was found." The query returned zero rows.

**After:** "Between 2015 and 2023, the five countries in Sub-Saharan Africa with the largest increases in electricity access were Rwanda with a 41.1% increase, Kenya with a 34.6% increase, Uganda with a 33.0% increase, Zimbabwe with a 28.3% increase, and Benin with a 27.4% increase."

The app now reports five countries rather than an empty result. I rate the revised answer as weak: the first three values match my previous findings, but the changes should be expressed in percentage points, not relative percentage increases. The successful retest's full SQL and rows still need to be checked to confirm the ranking and the requirement for observations in both years. During troubleshooting I also restored the electricity configuration in project.toml; after that repair, the question still returned zero rows until I added the more specific SQL example to extra_instructions.

## What leaves your control

Every question sends your question, your table descriptions and some result rows to Google's free Gemini tier. In 2–3 sentences: is that acceptable for your data? What would you change before using this app with non-public data?

Using Google's free Gemini tier is acceptable for this project because the electricity statistics are publicly available from the World Bank and do not contain personal or confidential records. Questions, table descriptions and some query results are sent outside the application, so before using non-public data I would restrict access, remove sensitive information from prompts and result rows, and use an AI service with appropriate privacy and data retention controls.
