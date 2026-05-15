# FSA_PerformanceAnalytics_Dashboard

![Status](https://img.shields.io/badge/Status-In%20Progress-yellow)
![Python](https://img.shields.io/badge/Python-3.11-blue)
![License](https://img.shields.io/badge/License-MIT-green)

> A full-stack data analytics pipeline transforming raw legacy financial 
> records into actionable business intelligence — covering data engineering, 
> financial modeling, API development, dashboard visualization, and 
> machine learning forecasting.

---

## Table of Contents
- [Problem Statement](#problem-statement)
- [Project Architecture](#project-architecture)
- [Tech Stack](#tech-stack)
- [Project Phases](#project-phases)
- [Folder Structure](#folder-structure)
- [How to Run](#how-to-run)
- [Screenshots](#screenshots)
- [Key Results](#key-results)
- [Lessons Learned](#lessons-learned)
- [Author](#author)

---

## Problem Statement

Many businesses still store critical financial data in legacy DBF 
(database file) formats used by older ERP and accounting systems. 
This data is largely inaccessible for modern analysis, reporting, 
or decision-making.

This project builds a complete analytics system that:
- Extracts and maps raw DBF source files
- Cleans and transforms the data into a structured database
- Applies financial calculations and business KPIs
- Delivers insights through a REST API and interactive dashboard
- Forecasts future trends using predictive models
- Runs automatically on a scheduled pipeline

---

## Project Architecture
DBF Source Files
│
▼
ETL Pipeline  ──►  PostgreSQL Database
│
▼
Data Cleaning & Financial Calculations
│
▼
Analytics Metrics & Predictive Models
│
▼
REST API  ──►  Dashboard UI
│
▼
Automated Scheduling & Deployment

---

## Tech Stack

| Layer | Tools |
|---|---|
| Data Extraction | Python, dbfread |
| Database | PostgreSQL |
| ETL & Cleaning | Pandas, SQLAlchemy |
| Financial Logic | NumPy, Pandas |
| Analytics & ML | Scikit-learn, Statsmodels |
| Backend API | FastAPI |
| Dashboard | React / Plotly Dash |
| Automation | Apache Airflow / Cron |
| Deployment | Docker, GitHub Actions |

---

## Project Phases

| # | Phase | Status |
|---|---|---|
| 1 | Business Understanding | ✅ Done |
| 2 | DBF Mapping | ✅ Done |
| 3 | Database Design | 🔄 In Progress |
| 4 | ETL Pipeline | ⏳ Pending |
| 5 | Data Cleaning | ⏳ Pending |
| 6 | Financial Calculations | ⏳ Pending |
| 7 | Analytics Metrics | ⏳ Pending |
| 8 | Backend APIs | ⏳ Pending |
| 9 | Dashboard UI | ⏳ Pending |
| 10 | Predictive Analytics | ⏳ Pending |
| 11 | Automation | ⏳ Pending |
| 12 | Deployment | ⏳ Pending |

---

## Folder Structure
financial-analytics-pipeline/
│
├── README.md
├── docs/
│   ├── business_understanding.md
│   ├── dbf_mapping.md
│   └── database_design.md
│
├── data/
│   ├── raw/
│   └── processed/
│
├── etl/
├── cleaning/
├── calculations/
├── analytics/
├── api/
├── dashboard/
├── ml/
├── automation/
└── deployment/

---

## How to Run

### Prerequisites
- Python 3.11+
- PostgreSQL
- Docker (optional)

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/financial-analytics-pipeline.git
cd financial-analytics-pipeline

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env with your database credentials
```

### Running the ETL Pipeline

```bash
python etl/run_pipeline.py
```

### Running the API

```bash
uvicorn api.main:app --reload
```

### Running the Dashboard

```bash
cd dashboard
npm install
npm start
```

---

## Screenshots

> *(Add screenshots as you complete each phase)*

| Dashboard Overview | Financial Metrics |
|---|---|
| ![dashboard](docs/screenshots/dashboard.png) | ![metrics](docs/screenshots/metrics.png) |

---

## Key Results

> *(Fill in as the project progresses)*

- Processed **X records** from legacy DBF source files
- Reduced data cleaning time by **X%** through automation
- Forecasting model achieved **X% accuracy** on test data
- Dashboard loads key financial metrics in under **X seconds**

---

## Lessons Learned

> *(Update this section as you build)*

- Handling encoding issues in legacy DBF files
- Designing a schema that balances normalization and query performance
- Structuring a FastAPI project for scalability
- Deploying a multi-service app with Docker Compose

---

## Author

**Your Name**
- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [linkedin.com/in/yourprofile](https://linkedin.com/in/yourprofile)
- Email: your.email@example.com

---

*This project is part of my data analytics portfolio. 
Feel free to explore the code, raise issues, or reach out with questions.*
