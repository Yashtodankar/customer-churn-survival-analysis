# Customer Churn Survival Analysis

> Predicting **when** customers churn — not just if they will — using survival analysis techniques on 7,032 real telecom customer records.

---

## Business Problem

A telecom company is losing customers but doesn't know when or why. Standard churn models only predict *if* a customer will leave. This project goes further — using survival analysis to predict *when* they will leave and *which factors* are accelerating churn.

---

## Key Findings

- **40% of customers churn** within 6 years of joining
- **Fiber optic customers** on month-to-month contracts carry **59% higher churn hazard**
- **Two-year contract customers** show **78% lower churn risk** vs month-to-month
- **Tech support** reduces churn hazard by 41%
- Model achieved **82% concordance** (accuracy)

**Business recommendation:** Convert month-to-month customers to annual contracts and offer tech support — these two actions alone target the highest risk segment.

---

## Project Architecture

---

## Tools & Technologies

| Layer | Tool |
|---|---|
| Data Storage | MySQL |
| Data Analysis | Python (pandas, lifelines, matplotlib, seaborn) |
| Statistical Models | Kaplan-Meier, Cox Proportional Hazards |
| Dashboard | Power BI |
| Version Control | Git, GitHub |

---

## Statistical Models Used

### Kaplan-Meier Curve
Plots the probability of a customer remaining active at each month. Shows the overall survival rate drops from 100% to 60% over 72 months with the steepest drop in the first 12 months.

### Cox Proportional Hazards Model
Identifies which features speed up or slow down churn. Key hazard ratios:

| Feature | Hazard Ratio | Meaning |
|---|---|---|
| Fiber optic internet | 1.59 | 59% higher churn risk |
| Month-to-month contract | baseline | reference group |
| One year contract | 0.35 | 65% lower churn risk |
| Two year contract | 0.22 | 78% lower churn risk |
| Tech support | 0.59 | 41% lower churn risk |

---

## Project Structure

---

## How to Run

```bash
# 1. Install dependencies
pip install pandas lifelines matplotlib seaborn mysql-connector-python sqlalchemy

# 2. Set up MySQL
# Create a database called churn_db and update credentials in notebook

# 3. Run the notebook
jupyter notebook churn_analysis.ipynb
```

---

## Dashboard Preview

Power BI dashboard includes:
- Survival curve (probability of staying over time)
- Hazard ratio bar chart with reference line at 1.0
- Customer risk score table
- KPI cards — total customers, churned, churn rate, model accuracy
- Slicers for contract type and internet service

---

## Dataset

- **Source:** IBM Telco Customer Churn — [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Records:** 7,032 customers (after cleaning)
- **Features:** 21 columns including tenure, contract type, monthly charges, internet service
- **Churn rate:** 26.6%

---

## Author

**Yash Todankar**  
Data Analyst | Mumbai  
[LinkedIn](https://www.linkedin.com/in/yash-todankar) · [GitHub](https://github.com/Yashtodankar)