# Labs 3 + 4 · Pipeline submission

**Name:** Bin Cheng
**Due:** Sunday, November 22 at 11:59 PM

## Links

**A successful run of your pipeline** (Actions tab → the green run → copy the address):https://github.com/kyriec06/data-infra-project/actions/runs/45117348560

**A deliberately failed run** (Run workflow with "Break the data on purpose" ticked → the red run → copy the address): https://github.com/kyriec06/data-infra-project/actions/runs/45117788913

**Your table on MotherDuck:** `course.main.electricity_access`

## Reflections

Answer in a few sentences each. Specific beats long.

**1. Your checks.** Which of your checks would you be most worried to see fail, and what would go wrong for a user of your app if bad data got through?
The check I would be most concerned about is the unique country-year key check. If the same country appeared more than once for a year, it could lead to double counting and inaccurate regional averages. Since the AI app will use these tables to answer questions, duplicate records could produce results that look reasonable but are actually incorrect.

**2. Run it twice.** What happens to your MotherDuck table if your pipeline runs twice in one day? How do you know?
If the pipeline runs twice in one day, it replaces the existing MotherDuck tables with newly generated versions rather than adding another copy of the same records. I can see this from the CREATE OR REPLACE TABLE approach in the pipeline and the row counts after publishing. The electricity_access table still contains 1,953 records after the successful run, rather than doubling to 3,906.

**3. Your schedule.** How often does your source actually update? Is daily the right schedule for it, and would you take a full copy or only what's new?
The World Bank electricity access indicator is updated periodically rather than daily. Running the pipeline every day is probably unnecessary for this dataset. A monthly schedule would be more reasonable for checking updates. I would use a full refresh because the dataset is relatively small and historical values may be revised.

**4. What leaves your control.** Next week an AI model will see your table's description and users' questions. Is there anything in your data, or anything a user might type, that shouldn't be sent to a free AI service? Why or why not?
The electricity-access dataset contains publicly available country-level statistics, so it does not include private personal information. However, users could still enter sensitive information into the AI app, such as personal details or private project information. I would avoid sending that information to a free AI service. I would also make sure the AI only accesses the published data tables and never receives database credentials or API tokens.

---

## Set up your secrets (once)

Your MotherDuck token is a password. It goes in two secret stores, **never** in a file, a notebook, or an AI chat.

**Get a token:** app.motherduck.com → your name (bottom left) → **Settings** → **Access Tokens** → **Create token**. Name it `codespaces`. Copy it.

**A. For your Codespace** (so `python pipeline.py` can publish):
github.com → your profile picture → **Settings** → **Codespaces** → **New secret**. Name `MOTHERDUCK_TOKEN`, paste the token, choose your course repo under **Repository access**, **Add secret**. Then restart your Codespace.

**B. For GitHub Actions** (so the daily run can publish):
your course repo on github.com → **Settings** (repo tab, not your profile) → **Secrets and variables** → **Actions** → **New repository secret**. Name `MOTHERDUCK_TOKEN`, paste the same token, **Add secret**.

If a token ever leaks, delete it in MotherDuck right away and make a new one (then update both secrets).

---

**Checklist before you submit**

- [done] `project.toml` points to **your** API, with at least five checks of your own (each with a why) and at least three tables: one clean table and at least two analysis tables (trend, key metrics or ranking)
- [done] `docs/findings.md`: three findings, each backed by one of your tables
- [done] A green run and a red run on the Actions tab, both linked above
- [done] `docs/data_dictionary.md` filled in for every table you publish
- [done] This file answered
- [dibe] No token anywhere in your files (tokens start with `eyJ`: search your repo with Cmd+Shift+F)
- [ ] Committed and pushed; repo URL submitted on CourseWorks
