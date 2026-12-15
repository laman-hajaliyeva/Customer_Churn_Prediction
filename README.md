# Telco Customer Churn Prediction & Analysis

**Finds out why telecom customers leave, predicts who is likely to leave next, and turns the results into an interactive Power BI dashboard that a retention team can act on.**

**Tools:** Python (pandas, scikit-learn, XGBoost, matplotlib, seaborn), Jupyter Notebook, Power BI

![Overview dashboard](reports/01_overview.png)

## Key Results

| | |
|---|---|
| **Customers analyzed** | 7,043 (26.54% churned) |
| **Highest-risk segment** | Month-to-month contracts: 42.71% churn, versus 2.83% on two-year contracts |
| **Final model** | Logistic Regression (threshold 0.34), compared against Random Forest and XGBoost |
| **Leavers caught (test set)** | 267 of 374 (71.39% recall), ROC-AUC 0.8424 |
| **High-risk customers** | 1,581 (22.45%), with about $127,598 in monthly charges |

---

## Summary for Non-Technical Readers

- **The business problem:** Winning a new customer costs more than keeping an existing one. If we can see who is about to leave, the company can reach out before it is too late.
- **The data:** 7,043 customers of a telecom company. 1,869 of them (26.54%) left.
- **What we found:** Customers are most likely to leave when they:
  - are on a **month-to-month contract** (42.71% left, versus 2.83% on two-year contracts),
  - have been with the company for **12 months or less** (47.44% left),
  - use **fiber optic internet** (41.89% left, versus 18.96% for DSL),
  - pay by **electronic check** (45.29% left, versus 15.24% for credit card).
- **What we built:** A model that gives every customer a probability of leaving. On customers it had never seen, it **caught 267 of the 374 who left (71.39%)**. The trade-off is **222 false alarms**, meaning customers who were flagged but stayed.
- **What it means for the business:** About **1,581 customers (22.45%) are high risk**, with roughly **$127,598 in monthly charges** attached to them. The retention team can start with the highest-risk customers instead of contacting everyone.

---

## Dashboard Pages

The Power BI dashboard has five pages. Open `powerbi/Customer_Churn_Dashboard.pbix` in Power BI Desktop (free) to explore it interactively. The Overview page has filters for contract, internet service, payment method and risk level.

### 1. Overview
![Overview](reports/01_overview.png)

### 2. Churn Drivers
![Churn Drivers](reports/02_churn_drivers.png)

### 3. Risk Segmentation
![Risk Segmentation](reports/03_risk_segmentation.png)

### 4. Model Performance
![Model Performance](reports/04_model_performance.png)

### 5. About & Method
![About and Method](reports/05_about_method.png)

---

## Business Questions

1. Which customer segments have the highest churn rates?
2. Which customer characteristics are associated with churn?
3. How accurately can we identify customers at high risk of churn?
4. Which machine learning model performs best for this problem?
5. How can churn predictions support customer retention strategies?

---

## Approach

| Step | What was done |
|------|---------------|
| 1. Data quality | Checked missing values, duplicates and data types. Found 11 blank `TotalCharges` values (all brand-new customers with 0 months of tenure) and treated them as zero. |
| 2. Exploration | Compared churn rates by contract, tenure, monthly charges, internet service, payment method and number of extra services. |
| 3. Statistical tests | Chi-square tests confirmed that contract type, internet service and payment method are associated with churn. |
| 4. Modeling | Trained Logistic Regression, Random Forest (300 trees) and XGBoost in scikit-learn pipelines. Used a stratified 80/20 train-test split (`random_state=42`). The test set has 1,409 customers, 374 of whom left. |
| 5. Threshold tuning | Missing a customer who is about to leave costs more than a false alarm. So the cut-off for "likely to leave" was tuned on the training data with 5-fold cross-validation, instead of using the default 0.50. |
| 6. Final model | Logistic Regression with a 0.34 threshold. It is simple, easy to explain, and performs as well as the more complex models. |
| 7. Robustness check | Tuned all three models with randomized search and 5-fold cross-validation on the training data only. The tuned tree-based models were slightly better, but the difference was small, so the final model was not changed. |
| 8. Risk scoring | Each customer received a churn probability and a risk level: Low (up to 20%), Medium (20% to 50%), High (above 50%). |
| 9. Dashboard | Power BI report on top of the exported results. |

## Model Results (Test Set, 1,409 Customers)

| Model | Threshold | Recall | Precision | F1-Score | ROC-AUC |
|-------|-----------|--------|-----------|----------|---------|
| **Logistic Regression (final)** | 0.34 | 71.39% | 54.60% | 61.88% | 0.8424 |
| Random Forest | 0.35 | 67.38% | 54.90% | 60.50% | 0.8242 |
| XGBoost | 0.31 | 74.33% | 52.55% | 61.57% | 0.8403 |

**How to read this:**
- **Recall:** of the customers who really left, the share the model caught.
- **Precision:** of the customers the model flagged, the share who really left.
- **F1-score:** a single number that balances the two.
- **ROC-AUC:** how well the model ranks risky customers above safe ones (1.0 is perfect, 0.5 is guessing).

**What the final model does on the 1,409 test customers:**

| Outcome | Customers |
|---------|-----------|
| Left and was flagged (caught) | 267 |
| Left but was not flagged (missed) | 107 |
| Stayed but was flagged (false alarm) | 222 |
| Stayed and was not flagged (correct) | 813 |

Logistic Regression and XGBoost perform very similarly. With only 374 leavers in the test set, the small gap between them should not be over-interpreted.

---

## Recommendations

1. **Target month-to-month customers** with offers that encourage longer contracts.
2. **Engage new customers early.** Churn is highest in the first 12 months, so onboarding and early check-ins matter.
3. **Look into fiber optic customers.** Their churn rate is high, so service quality or pricing may be worth investigating.
4. **Review the electronic check experience.** Find out whether billing friction plays a role.
5. **Prioritize by risk score.** Contact the highest-risk customers first.

---

## Limitations & Design Notes

- **Correlation is not causation.** The patterns describe who leaves, not proven reasons why.
- **Evaluation vs. scoring.** All model performance numbers come only from a held-out test set the model never saw during training. The dashboard's risk levels ("High Risk Customers", "Monthly Revenue at Risk") score all 7,043 customers to demonstrate how the tool would be used. In production, the model would score current customers who have not yet left.
- **Hyperparameter tuning was a robustness check only.** The final model uses default settings. In a separate check (notebook Section 7.11), tuned Random Forest and XGBoost scored slightly higher on the test set (tuned XGBoost: 78.61% recall, ROC-AUC 0.8482). The gap was small relative to the 374 leavers in the test set, so Logistic Regression was kept for its interpretability. A tuned XGBoost is a natural next step. The threshold was chosen to maximize F1-score because no cost figures for retention actions are available.
- **Single snapshot.** The data does not show how customer behavior changes over time.
- **False alarms are expected.** About 45% of flagged customers (222 of 489) stay. Retention offers should be designed with that in mind.

---

## Repository Structure

```
Customer_Churn_Prediction/
├── data/
│   ├── raw/
│   │   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   └── processed/
│       ├── customer_churn_data.csv
│       ├── model_comparison.csv
│       ├── model_comparison_tuned.csv
│       ├── model_coefficients.csv
│       └── confusion_matrix.csv
├── notebooks/
│   └── customer_churn_analysis.ipynb
├── powerbi/
│   ├── Customer_Churn_Dashboard.pbix
│   └── Churn_Theme.json
├── reports/
│   └── 01_overview.png ... 05_about_method.png
├── requirements.txt
└── README.md
```

## How to Reproduce

```bash
pip install -r requirements.txt
jupyter notebook notebooks/customer_churn_analysis.ipynb
```

Run the notebook from top to bottom. The last cells export the files in `data/processed/` that feed the Power BI dashboard. To explore the dashboard, open `powerbi/Customer_Churn_Dashboard.pbix` in Power BI Desktop.

## Dataset

IBM Telco Customer Churn dataset (7,043 customers, 21 columns), a public sample dataset.
