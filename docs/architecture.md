
# Architecture Note

## Electricity Access in Sub-Saharan Africa

**Research question:** How has electricity access changed across Sub-Saharan Africa since 2015, and which countries have made the most progress?

**Intended users:** Urban planners, development researchers, and students interested in electricity access and progress toward SDG 7.

## 1. System diagram

```mermaid
flowchart TD
    A[World Bank API] --> C[Data extraction]
    B[GitHub Actions: Weekly] --> C
    C --> D[Data validation]
    D -->|Pass| E[Clean and analysis tables]
    D -->|Fail| F[Stop without publishing]
    E --> G[MotherDuck]
    G --> H[Streamlit application]
    H --> I[Gemini AI: SQL generation]
    I --> J[SQL guardrails]
    J --> G
    G --> K[Query results]
    K --> L[AI explanation and user interface]
```

The pipeline retrieves World Bank electricity access data through the API, validates it, and publishes four analytical tables to MotherDuck. The Streamlit application uses Gemini to translate natural language questions into SQL and presents answers alongside the queries and returned rows.

## 2. Three decisions and tradeoffs

| Decision | Reason | Tradeoff |
|---|---|---|
| Weekly rather than daily updates | The World Bank generally publishes electricity access observations annually. Weekly execution is sufficient to check for new releases and revisions. | New releases may take up to a week to be incorporated under normal scheduled operation. |
| Dynamic reporting year rather than a fixed ending year | The application automatically identifies the latest year with usable observations without requiring annual changes to its analytical queries. | Missing observations must be excluded carefully to avoid presenting an unavailable year as current data. |
| One primary data source with four analytical tables | Using one consistent World Bank indicator keeps the pipeline simple, reproducible, and easier to validate. | The application cannot explain electricity reliability, prices, infrastructure investment, or the causes of changes in access. |

## 3. Known limits

- The latest available reporting year is 2024 as of the December 2026 evaluation. The reporting delay limits the application's ability to describe current conditions.
- Regional averages give each country equal weight rather than weighting by population.
- Missing observations may affect comparisons across countries and years.
- AI-generated answers may omit units or reporting years even when the underlying SQL results are correct.
- The configured API request range extends through 2030.

## 4. What leaves your control

The application sends user questions, table descriptions, and selected query results to Google's Gemini service. This is acceptable for the project because the underlying World Bank data is public. However, users should not enter confidential or personal information. A system handling non-public data would require stronger access controls, data minimization, and appropriate privacy and retention policies.

## Project links

- Repository: https://github.com/kyriec06/data-infra-project
- Application: https://test1239.streamlit.app/
