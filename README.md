# NovaTrust Bank — Customer Churn Analysis & Prediction

Exploratory data analysis and machine learning project to understand and predict customer churn for a retail bank. The project uncovers **why** customers leave, identifies **who** is most at risk, builds predictive models to flag at-risk customers, and simulates the expected impact of different retention strategies.

## Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Dataset](#dataset)
- [Approach](#approach)
- [Key Findings](#key-findings)
- [Recommendations](#recommendations)
- [Results](#results)
- [Tech Stack](#tech-stack)
- [Limitations & Next Steps](#limitations--next-steps)

## Overview

Customer churn is one of the most expensive problems a bank faces — acquiring a new customer costs far more than retaining an existing one. This project takes a data-driven approach to the problem in two stages:

1. **Exploratory Data Analysis** — clean the data and understand churn drivers through univariate/bivariate analysis and statistical significance testing.
2. **Predictive Modeling & Simulation** — train and compare classification models to predict churn, flag currently at-risk customers, and quantify the projected impact of retention actions using a what-if simulation.

## Problem Statement

The bank wants to know:
- Which customers are likely to churn, and why?
- Are the differences observed between churned and retained customers statistically meaningful, or just noise?
- If the bank intervenes with specific retention actions, how much could churn realistically be reduced?

## Dataset

- **518 customers**, **23 features** covering demographics, account details, transaction behavior, digital engagement, and support interactions.
- Features include age, gender, state, account type, customer segment, income, account balance, credit score, loan amount, satisfaction score, complaints, support calls, transaction recency, app/branch usage, competitor offers, and churn status.
- The raw data required cleaning: inconsistent categorical labels, missing values, and formatting issues were addressed before analysis.

## Approach

**1. Data Cleaning & Quality Checks**
Standardized categorical values, handled missing data, and validated data types before analysis.

**2. Exploratory Analysis**
Examined churn rate overall and across demographic/segment groups, and investigated behavioral and satisfaction signals associated with churn. A correlation heatmap was used to surface relationships between numeric features.

**3. Statistical Testing**
Applied significance testing to confirm which observed differences between churned and retained customers are statistically real rather than due to chance.

**4. Predictive Modeling**
Trained and compared four classifiers on a preprocessing pipeline (one-hot encoding for categorical features, standard scaling for numeric features):
- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting

Models were evaluated on a held-out test set using Accuracy, Precision, Recall, F1-score, and ROC-AUC. The best-performing model was carried forward for the remaining analysis.

**5. At-Risk Identification**
Used the best model to score all current customers and flag those above a churn-risk threshold.

**6. Retention Impact Simulation**
For each proposed retention action, simulated the effect on the at-risk group by adjusting the relevant features and re-scoring with the trained model — producing a predicted success rate, average churn-probability drop, and relative churn reduction per action, plus the combined effect of applying all actions together.

## Key Findings

1. **Behavior beats demographics** — usage patterns and complaints predict churn far better than age or income.
2. **Competitor offers matter** — customers targeted with better external deals churn significantly more.
3. **Low satisfaction drives exits** — poor satisfaction scores correlate directly with higher account closures.
4. **Complaints are a red flag** — a higher number of logged complaints strongly signals an at-risk customer.
5. **Repeated support calls** are an early warning sign of customer frustration.
6. **Declining transaction activity** — fewer monthly transactions signal disengagement before churn.
7. **Extended inactivity** — longer gaps since the last transaction sharply raise churn probability.
8. **Credit score has a modest link** to churn, hinting at financial strain among at-risk customers.

## Recommendations

1. **Boost customer satisfaction** — collect regular feedback and resolve pain points early.
2. **Speed up complaint resolution** — track SLAs and aim for first-attempt resolution.
3. **Counter competitor offers** — offer proactive loyalty pricing to high-risk, targeted customers.
4. **Encourage transaction activity** — send targeted prompts and rewards to drive routine usage.
5. **Re-engage dormant users** — launch automated re-activation campaigns for long-inactive accounts.
6. **Improve first-contact resolution** — train support teams to resolve queries on the first call.

## Results

| Metric | Value |
|---|---|
| Best model (by ROC-AUC) | Gradient Boosting |
| Currently at-risk customers | 197 of 505 (39.0%) |
| Bank-wide predicted churn rate today | 38.9% |
| Best single recommendation | Match competitor offers / loyalty pricing |
| Predicted success rate (top recommendation) | 42.1% of at-risk customers moved below risk threshold |
| Relative churn reduction (top recommendation) | 39.0% |
| Predicted churn rate if all recommendations applied | 38.9% → 0.7% |
| Overall projected reduction | 38.2 percentage points (98.1% relative) |

> **Interpreting these numbers:** The simulated impact figures are *estimated / projected*, derived from the model's response to feature changes — not measured, real-world outcomes. They're useful for prioritizing which retention lever to pilot first, but they are **not proof** that any intervention will reduce churn in practice. Confirming real impact requires an A/B pilot: apply the top recommendation(s) to a random sample of at-risk customers, hold out a control group, and compare churn after 60–90 days.

## Tech Stack

- **Language:** Python 3
- **Data handling:** pandas, numpy
- **Visualization:** matplotlib, seaborn
- **Statistics:** scipy
- **Machine learning:** scikit-learn


## Limitations & Next Steps

- The dataset is relatively small (518 customers), which limits statistical power and generalizability.
- The retention-impact simulation reflects model sensitivity to feature changes, not causal, real-world effects — a controlled A/B test is needed to validate actual impact before rolling out any recommendation at scale.
- Future work could include hyperparameter tuning, additional feature engineering (e.g., tenure, product holdings), and monitoring model performance over time as customer behavior evolves.
