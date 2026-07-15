# 🚀 GitHub Data Engineering Pipeline with Databricks

A end-to-end data engineering project that ingests GitHub repository data using the GitHub REST API, processes it through a **Medallion Architecture** (Bronze → Silver → Gold), and delivers analytics-ready insights using Databricks SQL.

---

## 📌 Project Overview

This project answers key questions about the **data engineering ecosystem on GitHub**:
- Which repositories are most popular?
- Which programming languages dominate?
- Are the most popular repos also the most well-maintained?
- Do older repos have more stars than newer ones?

---

## 🏗️ Architecture

```
GitHub REST API
      ↓
┌─────────────────┐
│  Bronze Layer   │  Raw JSON ingested as-is
│  (Landing Zone) │  → bronze_repositories
└────────┬────────┘
         ↓
┌─────────────────┐
│  Silver Layer   │  Cleaned, typed, structured
│  (Clean Zone)   │  → silver_repositories
└────────┬────────┘
         ↓
┌─────────────────┐
│   Gold Layer    │  Aggregated, business-ready metrics
│ (Analytics Zone)│  → gold_repo_score
│                 │  → gold_language_dominance
│                 │  → gold_repo_age
│                 │  → gold_quality_ratio
│                 │  → gold_issue_rate
└────────┬────────┘
         ↓
┌─────────────────┐
│ Databricks SQL  │  Dashboard & Visualizations
│   Dashboard     │
└─────────────────┘
```

---

## 📂 Project Structure

```
GITHUB-PROJECT/
│
├── notebooks/
│   ├── 01_bronze_ingestion.py      # Ingest raw data from GitHub API
│   ├── 02_silver_transformation.py # Clean and structure the data
│   └── 03_gold_aggregation.py      # Build analytics-ready metrics
│
└── README.md
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| **Databricks** | Cloud data platform |
| **PySpark** | Data processing |
| **Delta Lake** | Storage format |
| **GitHub REST API** | Data source |
| **Databricks SQL** | Analytics & dashboards |
| **Python `requests`** | API ingestion |
| **Databricks Secrets** | Secure token storage |

---

## 📊 Data Pipeline

### 🥉 Bronze Layer — Raw Ingestion
- Calls GitHub Search API with query `"data engineer"`
- Fetches up to 1000 repositories (GitHub API limit)
- Stores each repo as a raw JSON string in Delta table
- Append mode — preserves full history

**Table:** `main.github_project.bronze_repositories`

| Column | Type | Description |
|---|---|---|
| `raw_json` | string | Raw API response per repo |
| `ingested_at` | timestamp | When data was ingested |

---

### 🥈 Silver Layer — Cleaned & Structured
- Parses raw JSON into typed columns
- Renames columns for clarity
- Fills null values (`language` → "Unknown", `description` → "No description")
- Converts timestamps to date format

**Table:** `main.github_project.silver_repositories`

| Column | Type | Description |
|---|---|---|
| `id` | long | Unique repo ID |
| `name` | string | Repo name |
| `owner` | string | Owner login |
| `language` | string | Primary language |
| `description` | string | Repo description |
| `link_repo` | string | GitHub URL |
| `star_repo` | long | Star count |
| `forks` | long | Fork count |
| `open_issues` | long | Open issue count |
| `created_at` | date | Creation date |
| `updated_at` | date | Last update date |

---

### 🥇 Gold Layer — Analytics Ready

#### `gold_repo_score` — Popularity Score
Custom score combining stars, forks and issues:
```
score = (stars × 1) + (forks × 2) + (open_issues × 0.5)
```

#### `gold_language_dominance` — Language Market Share
- Repo count per language
- Total stars per language
- Market share percentage

#### `gold_repo_age` — Age vs Popularity
- Groups repos by age: `< 1 year`, `1-2 years`, `2-5 years`, `> 5 years`
- Average stars and forks per age group

#### `gold_quality_ratio` — Stars per Fork
```
quality_ratio = stars / forks
```
- High ratio = inspirational/reference repo
- Low ratio = actively used as template

#### `gold_issue_rate` — Repo Health
```
issue_rate = open_issues / stars
```
- Low rate = healthy, well maintained
- High rate = complex or under-maintained

---

## 🔍 Key Insights

- **`data-engineering-zoomcamp`** — 43k stars, 0 open issues → most well-maintained repo
- **`dbt-core`** — highest issue rate (0.11) → critical production tool with active bug reports
- **Python** dominates the data engineering ecosystem
- **2-5 year old repos** have the highest average star count
- Star count alone doesn't tell the full story — `quality_ratio` reveals deeper value

---

## ⚙️ Setup & Usage

### Prerequisites
- Databricks workspace (Free Edition works)
- GitHub Personal Access Token (`repo`, `read:org` scopes)

### 1. Store GitHub Token
```bash
databricks secrets create-scope github
databricks secrets put-secret github token --string-value "your_token_here"
```

### 2. Run Notebooks in Order
```
01_bronze_ingestion.py      → ingests raw data
02_silver_transformation.py → cleans data
03_gold_aggregation.py      → builds metrics
```

### 3. View Dashboard
Open **Databricks SQL → Dashboards → GitHub Analytics**

---