# 🛒 Retail Analytics Dashboard

> Self-serve CPG retail analytics platform built with Streamlit, DuckDB, and real product data from Open Food Facts.

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.32-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-0.10-FFF000?style=flat&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-0F6E56?style=flat)

---

## What this is

This dashboard mirrors the kind of self-serve retail insights platform I built at PDI Technologies for 40+ enterprise CPG brands. It pulls **real product data from the Open Food Facts API** (3M+ products), generates realistic sales transactions, and surfaces the analytics that CPG and retail teams actually care about:

- Revenue performance by brand, category, and region
- Store-level rankings and outlier detection
- Data freshness monitoring — which stores have stale data and by how much
- Nutri-Score distribution across product categories
- Top products by revenue

Built for analysts and business stakeholders who need answers fast — without writing SQL or waiting for a data team.

---

## Live demo

> 🔗 **[View the live dashboard →](https://your-app-name.streamlit.app)**
> *(Deploy instructions below)*

---

## Screenshots

| Overview KPIs | Store Performance |
|---|---|
| *(add screenshot after running)* | *(add screenshot after running)* |

---

## Architecture

```
Open Food Facts API
        │
        ▼
data/generate_data.py     ← fetches real CPG products, generates sales transactions
        │
        ▼
data/sample_data.csv      ← 3,000 transactions across 50 stores, 200 real products
        │
        ▼
app.py + sql/*.sql        ← DuckDB runs SQL queries on the DataFrame in memory
        │
        ▼
Streamlit dashboard       ← interactive filters, KPI cards, 5 Plotly charts
```

**Why DuckDB?**
DuckDB runs entirely in-memory — no server, no setup, no connection string. It lets us write clean, readable SQL against a pandas DataFrame and get results in milliseconds. This mirrors how I used Snowflake + Apache Superset at PDI: SQL views as the analytics layer, BI tool as the presentation layer.

---

## Quick start

### 1. Clone the repo
```bash
git clone https://github.com/aastha1513/self-serve-analytics
cd self-serve-analytics
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Fetch real product data + generate transactions
```bash
python data/generate_data.py
```
This hits the Open Food Facts API (~10 seconds), pulls 200 real CPG products across 5 categories, and generates 3,000 sales transactions. Saves locally — only needs to run once.

### 4. Launch the dashboard
```bash
streamlit run app.py
```
Opens at `http://localhost:8501`

---

## SQL views library

The `/sql` folder contains reusable query templates — the same pattern I used to build self-serve datasets at PDI.

| File | What it does |
|---|---|
| `sales_by_brand.sql` | Total revenue, units, avg price grouped by brand |
| `store_performance.sql` | Store rankings by revenue with regional breakdown |
| `data_freshness.sql` | Flags stores as Fresh / Stale / Critical based on data lag |

Each query runs against a DuckDB in-memory table registered from the pandas DataFrame — no database setup required. To adapt these for Snowflake, just swap `duckdb.connect()` for a Snowflake connector and point at your warehouse.

---

## Data source

Product data comes from **[Open Food Facts](https://world.openfoodfacts.org/)** — a free, open, collaborative database of food products from around the world.

- 3M+ products with brand, category, country, and Nutri-Score
- No API key required
- Updated daily by a global community of contributors
- License: [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/)

Sales transactions (store, date, units, revenue, data freshness) are synthetically generated to simulate a realistic retail environment.

---

## Deploy to Streamlit Cloud (free)

1. Push this repo to GitHub
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Click **"New app"** → select this repo → set main file as `app.py`
4. Click **Deploy** — your dashboard will be live at a public URL in ~2 minutes

Once deployed, add the URL to the Live demo link at the top of this README.

---

## Roadmap

- [ ] Snowflake connector — swap DuckDB for a live Snowflake warehouse
- [ ] Power BI export — generate `.pbix` compatible data model from the SQL views
- [ ] Alerting layer — email/Slack notification when data freshness exceeds threshold
- [ ] YoY comparison — add year-over-year revenue delta to KPI cards
- [ ] Claude Code integration — natural language queries over the dashboard data

---

## About this project

I built this as part of my TPM portfolio to demonstrate end-to-end ownership of a data and reporting solution — from data sourcing and pipeline design through BI delivery and stakeholder adoption.

At PDI Technologies, I led a similar platform that scaled to 400+ users across 40+ enterprise CPG customers, achieving $2M+ ARR. This project is a public, stripped-down version of those same patterns: real product catalog, SQL-based analytics layer, self-serve BI interface, and data quality monitoring.

---

## License

MIT — free to use, adapt, and build on.

---

*Built by [Aastha Garg](https://linkedin.com/in/aasthagarg15) · [Portfolio](https://ayuda.co.in/portfolio/aastha-garg)*
