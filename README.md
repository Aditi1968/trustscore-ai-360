
# TrustScore AI 360 – Strategic Revenue Forecasting & Client Risk Intelligence System 🚀

A full-scale capstone analytics project that combines Power BI dashboards, DAX-driven risk intelligence, and Python-based revenue forecasting to deliver real-time insights into sales, margin volatility, and client churn risks.

## 📌 Problem Statement
Enterprises often struggle with:
- Revenue unpredictability due to untracked change orders
- Difficulty assessing project health in real time
- Poor client churn visibility
- No proactive trust metrics or forecasting

## 💡 Solution
TrustScore AI 360 solves these challenges by:
- Creating a TrustScore Engine to evaluate project risk
- Forecasting revenue using Prophet in Python
- Visualizing insights through Power BI dashboards
- Building a Star Schema model and 25+ custom DAX measures

## 🔢 Synthetic Dataset Generation (Python)
This project includes fully generated datasets using the Faker and Pandas libraries.
- `notebooks/00_data_generation_sales.ipynb`
- `notebooks/00_data_generation_purchase.ipynb`

## 🏗️ Star Schema Transformation
- `notebooks/01_star_schema_split.ipynb`
  Transforms the purchase dataset into a star schema with fact + dimension tables.

## 🧠 Forecasting with Prophet
- `notebooks/02_forecasting_prophet.ipynb`
  Predicts revenue trends and exports CSV for Power BI use.

## 🧠 TrustScore Engine
- `notebooks/03_trustscore_engine.ipynb`
  Generates client/project risk scores from margin, COs, complexity, revenue.

## 📊 Power BI Dashboards
- Admin Overview
- Forecasting & Growth
- Sales Attribution
- Churn Risk & Retention
- TrustScore Engine

See screenshots in `powerbi/screenshots/`

## 📂 Repository Contents
- `data/` → Cleaned input & star schema outputs
- `notebooks/` → All Python logic
- `powerbi/` → Power BI dashboards + visuals
