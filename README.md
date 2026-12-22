# Artem Zhukov

**Data Scientist / Data Analyst** · Python, SQL, statistics · Tbilisi, Georgia (UTC+4)
[LinkedIn](https://www.linkedin.com/in/artemjzhukov/) · [artemjzhukov@gmail.com](mailto:artemjzhukov@gmail.com)

I build models that end up in someone's working day. 15+ models and the reporting
around them inside a $200M+ IT outsourcing group, one of which cut
supply-chain costs by up to **$500K/month**; 10+ years in analytics before that,
including financial modelling and budgeting for early-stage EdTech teams.

## Models I built

| Model | Problem | Approach | Result |
|---|---|---|---|
| Bankruptcy scoring | Early-warning credit risk on 95 candidate variables | ANOVA, SFS and Lasso for feature selection (Lasso L1 keeps 31), then CatBoost | **ROC-AUC 0.9419** on the 31 selected, **0.9509** on all 95 |
| Energy demand forecasting | Grid load for generation planning | Ridge regression, lag features, cyclical encoding | **R² 0.96** |
| Class imbalance | White-wine quality binarised to good vs ordinary, heavy minority class | Stratified split, over/under-sampling comparison, voting ensemble | **F1 0.71, PR-AUC 0.83** |
| Startup profitability | Regression on a small 50-row sample | EDA, preprocessing, linear regression vs gradient boosting | **R² 0.79** on a 15-row holdout (0.94 in-sample) |
| Supply-chain ordering (Maykor) | 30-40 daily requests, ~200 SKUs, buying at unit prices | Consumption statistics per district, analogue matching for the catalogue, lifecycle-end pull-in | Costs down by up to **$500K/month**, repair turnaround **-50%**, inventory turnover **+35%** |
| Assortment and stock (Hairshop) | Dead stock and stockouts | Pareto analysis, per-item consumption statistics in MS Navision, multi-scenario forecasts with currency risk | Dead stock **-$200K (-30%)**, turnover **1.7x**, revenue **+15%** |

I also placed **13th (top 10%)** in the Open Data Science community ML competition,
Autumn 2025, and hold the IBM Data Science Professional Certificate.

## Data engineering behind the models

| Project | What it is | Stack |
|---|---|---|
| **[career_ops_dbt](https://github.com/Artemjzhukov/Portfolio/tree/main/career_ops_dbt)** | dbt + DuckDB star schema over plain-text TSVs: staging/intermediate/marts, SCD2 snapshot, unit tests on the join and repost logic, sqlfluff, CI on every push | dbt, DuckDB, SQL, Python |
| **[history-rag](https://github.com/Artemjzhukov/Portfolio/tree/main/history-rag)** | Local RAG over an assessment knowledge base: LangChain LCEL, Qdrant in Docker, Llama 3 via Ollama, Pydantic validation, evaluation suite before scaling the corpus | Python, LangChain, Qdrant, Ollama |
| **[English-tutor](https://github.com/Artemjzhukov/Portfolio/tree/main/English-tutor) + home automations** | Telegram tutor with Whisper voice input, LLM lessons cached in SQLite, SRS review and Anki export; n8n flows for reminders, email triage and drafts, receipts to Notion and a monthly budget in pandas | Python, n8n, SQLite, Telegram Bot API, Whisper |
| **[agentic-analytics-pipeline](https://github.com/Artemjzhukov/agentic-analytics-pipeline)** | Tooling written by directing a coding agent: API scanner over Greenhouse, Lever, Ashby, Workday, portal audit, local notes editor with backup, canonical locked writes | Node.js, Playwright, YAML/TSV |

## Where the analytics happened

- **Senior Data Analyst, Maykor** (2017-2019): Oracle/SQL ordering model, 5 Tableau
  dashboards for a major oil company's project budgeting, reporting for a 16-person
  procurement function in a $200M+ outsourcing group.
- **Senior Data Analyst, Hairshop** (2013-2017): procurement analytics inside MS Navision,
  multi-scenario financial forecasts, assortment optimisation.
- **Data Analyst, Unident** (2008-2012): expiry-date control through per-item unique IDs,
  inventory planning, supplier settlement.
- **Independent Data Scientist / Financial Analyst** (2019-now): budgets, unit economics
  and paid-acquisition experiments for early-stage EdTech products.

## Stack

Python · Pandas · NumPy · scikit-learn · XGBoost / LightGBM / CatBoost · SMOTE ·
statistics (ANOVA, Lasso, feature selection) · SQL (Oracle, DuckDB) · dbt · Tableau ·
Excel · Jupyter · LangChain · Qdrant · Ollama · Docker · Git
