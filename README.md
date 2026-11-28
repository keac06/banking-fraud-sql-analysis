# Banking Fraud & Transaction Risk Analytics

## 1. Project Overview

This project focuses on banking transaction analysis, financial risk monitoring, and fraud detection using advanced SQL and Google BigQuery.

Based on more than **6.3 million synthetic financial transactions**, the project simulates analytical tasks performed by Data Analysts and Risk Analysts within banking and financial institutions.

The main objective is to leverage transactional data to identify unusual financial behaviors, detect accounting inconsistencies, assess fraud exposure, and evaluate the effectiveness of fraud detection mechanisms.

The project is structured around **10 business-oriented SQL analyses**, covering descriptive analytics, behavioral analysis, transaction monitoring, and fraud detection performance.

## 2. Business Objectives

Financial institutions process millions of transactions and must continuously monitor financial activity to identify potential risks.

This project addresses several key business challenges:

- Monitoring financial flows and transaction volumes.
- Identifying unusual transaction amounts and repetitive operations.
- Analyzing financial concentration and account-level exposure.
- Detecting changes in customer transaction behavior.
- Identifying inconsistencies in account balances.
- Analyzing transaction counterparties.
- Measuring fraud rates and financial exposure.
- Evaluating fraud detection performance.
- Supporting risk-based investigation prioritization.

## 3. Dataset

The project uses the **PaySim Synthetic Financial Dataset**, which simulates financial transactions based on mobile money activity.

**Data source:** [PaySim – Synthetic Financial Datasets for Fraud Detection](https://www.kaggle.com/datasets/ealaxi/paysim1)

### Dataset Characteristics

| Metric | Value |
|---|---|
| Total transactions | 6,362,620 |
| Number of variables | 11 |
| Simulation duration | 744 hours |
| Observation period | 31 simulated days |
| Transaction types | 5 |
| Data category | Synthetic financial transactions |
| Processing environment | Google BigQuery |

### Transaction Types

- **CASH_IN:** Money deposited into an account.
- **CASH_OUT:** Money withdrawn from an account.
- **TRANSFER:** Funds transferred between accounts.
- **PAYMENT:** Payment for goods or services.
- **DEBIT:** Debit transaction.

### Data Dictionary

| Variable | Data Type | Description |
|---|---|---|
| step | INT64 | Simulated transaction hour |
| type | STRING | Transaction category |
| amount | FLOAT64 | Transaction amount |
| nameOrig | STRING | Originating account identifier |
| oldbalanceOrg | FLOAT64 | Initial originating account balance |
| newbalanceOrig | FLOAT64 | Final originating account balance |
| nameDest | STRING | Destination account identifier |
| oldbalanceDest | FLOAT64 | Initial destination account balance |
| newbalanceDest | FLOAT64 | Final destination account balance |
| isFraud | INT64 | Actual fraud indicator |
| isFlaggedFraud | INT64 | Fraud detection rule indicator |

## 4. Technologies and Technical Skills

| Technology | Application |
|---|---|
| SQL | Data extraction, transformation and analysis |
| Google BigQuery | Cloud-based analytical data warehouse |
| Google Cloud Platform | Cloud data processing environment |
| GitHub | Project documentation and source code management |

### Advanced SQL Concepts

The project demonstrates practical applications of:

- Common Table Expressions (CTEs)
- Window Functions
- Aggregate Functions
- Conditional Aggregation
- SQL Joins
- CASE WHEN Statements
- GROUP BY and HAVING
- QUALIFY
- COUNT DISTINCT
- LAG
- Rolling Averages
- Cumulative Sums
- DENSE_RANK
- SAFE_DIVIDE
- COALESCE
- Financial KPI Calculation

## 5. Business Analysis and SQL Missions

### Mission 01 — Daily Financial Flow Analysis

**Business objective:** Monitor daily financial activity and understand transaction distribution across different operation types.

**Analysis performed:**

- Daily transaction volumes.
- Total transaction amounts.
- Average transaction amounts.
- Financial activity by transaction category.

**SQL concepts:** GROUP BY, COUNT, SUM, AVG, temporal aggregation.

[View SQL query](sql/01_daily_transaction_analysis.sql)

### Mission 02 — Unusual Transaction Amount Detection

**Business objective:** Identify transactions that significantly exceed an account's average transaction amount.

The analysis identifies transactions whose amount exceeds three times the average transaction amount of the originating account.

This approach provides a rule-based indicator of potentially unusual financial activity.

**SQL concepts:** Window Functions, PARTITION BY, AVG OVER, QUALIFY.

[View SQL query](sql/02_unusual_transaction_amounts.sql)

### Mission 03 — High-Frequency Transaction Monitoring

**Business objective:** Identify accounts displaying unusually intensive transactional activity within a short period.

The analysis targets accounts performing at least five transactions during the same simulated hour.

**Indicators:**

- Number of transactions per account and hour.
- Total financial volume.
- Accounts ranked by transaction volume.

**SQL concepts:** GROUP BY, HAVING, COUNT, SUM, ORDER BY.

[View SQL query](sql/03_high_frequency_accounts.sql)

### Mission 04 — Fraud Analysis by Transaction Type

**Business objective:** Assess the distribution of fraudulent activity across banking transaction categories.

**Key performance indicators:**

- Fraud rate by transaction type.
- Total fraudulent transaction amount.
- Fraudulent amount as a percentage of total financial volume.

The analysis also accounts for transaction categories with no recorded fraud.

**SQL concepts:** CTEs, FULL JOIN, COALESCE, conditional filtering, financial ratios.

[View SQL query](sql/04_fraud_by_transaction_type.sql)

### Mission 05 — Financial Flow Concentration

**Business objective:** Analyze the distribution and concentration of financial flows across originating accounts.

The analysis calculates:

- Total transaction amount per account.
- Individual contribution to overall financial volume.
- Cumulative contribution to total financial activity.

The current implementation identifies accounts at or beyond the 80% cumulative contribution threshold.

This analysis introduces concentration risk assessment and Pareto-style financial analysis.

**SQL concepts:** CTEs, nested aggregations, Window Functions, cumulative sums.

[View SQL query](sql/05_concentration_analysis.sql)

### Mission 06 — Financial Behavioral Change Detection

**Business objective:** Identify significant increases in account-level daily transaction amounts.

The analysis compares daily financial activity against a rolling average of up to three preceding observed activity days.

Accounts are identified when their daily transaction amount exceeds the historical average by more than 100%.

This approach provides a behavioral monitoring indicator for unusual changes in financial activity.

**SQL concepts:** LAG, rolling averages, window frames, PARTITION BY, QUALIFY.

[View SQL query](sql/06_daily_amount_spikes.sql)

### Mission 07 — Bank Account Balance Anomaly Detection

**Business objective:** Identify inconsistencies between transaction amounts and changes in originating account balances.

The analysis applies transaction-specific accounting rules:

| Transaction type | Expected balance variation |
|---|---|
| CASH_IN | + Transaction amount |
| CASH_OUT | - Transaction amount |
| TRANSFER | - Transaction amount |
| PAYMENT | - Transaction amount |
| DEBIT | - Transaction amount |

Transactions that do not comply with the expected balance variation are classified as accounting anomalies.

The analysis subsequently measures the frequency of these anomalies by transaction category.

**SQL concepts:** CASE WHEN, conditional logic, CTEs, LEFT JOIN, anomaly classification.

[View SQL query](sql/07_balance_anomalies.sql)

### Mission 08 — Counterparty and Beneficiary Analysis

**Business objective:** Analyze the diversity of transaction beneficiaries associated with originating accounts.

The analysis calculates the number of distinct beneficiaries and total transferred amount for each originating account during each simulated day.

This indicator can support the identification of accounts distributing funds across multiple counterparties.

**SQL concepts:** COUNT DISTINCT, GROUP BY, temporal aggregation, transaction filtering.

[View SQL query](sql/08_distinct_beneficiaries.sql)

### Mission 09 — Fraud Detection Performance Evaluation

**Business objective:** Evaluate the effectiveness of the fraud flagging mechanism by comparing actual fraud labels with generated fraud alerts.

The analysis constructs the four components of a confusion matrix:

| Classification | Description |
|---|---|
| True Positive (TP) | Fraud correctly flagged |
| False Positive (FP) | Legitimate transaction incorrectly flagged |
| False Negative (FN) | Fraud not flagged |
| True Negative (TN) | Legitimate transaction correctly unflagged |

### Performance Metrics

| Metric | Formula | Business interpretation |
|---|---|---|
| Recall | TP / (TP + FN) | Ability to detect actual fraud |
| Precision | TP / (TP + FP) | Reliability of fraud alerts |
| Accuracy | (TP + TN) / Total | Overall classification accuracy |
| F1-score | 2TP / (2TP + FP + FN) | Balance between Precision and Recall |

Particular attention is given to Recall and Precision because financial fraud datasets are generally highly imbalanced.

A high Accuracy score alone does not necessarily indicate an effective fraud detection mechanism.

**SQL concepts:** COUNTIF, conditional aggregation, CTEs, SAFE_DIVIDE, KPI calculation.

[View SQL query](sql/09_fraud_detection_performance.sql)

### Mission 10 — Account-Level Fraud Exposure Ranking

**Business objective:** Identify accounts associated with the highest observed fraudulent financial amounts.

**Indicators calculated:**

- Total number of transactions.
- Total financial volume.
- Number of fraudulent transactions.
- Total fraudulent amount.
- Account-level fraud rate.
- Ranking based on fraudulent financial exposure.

This analysis supports the prioritization of accounts for retrospective fraud investigation and financial risk assessment.

**SQL concepts:** CTEs, COUNTIF, SUM IF, SAFE_DIVIDE, DENSE_RANK.

[View SQL query](sql/10_account_risk_ranking.sql)

## 6. Analytical Methodology

The project follows a structured analytical workflow:

1. **Data Understanding:** Explore transaction characteristics, account identifiers, financial variables and fraud labels.

2. **Data Preparation:** Convert simulated transaction hours into daily analytical periods and aggregate transactional information.

3. **Descriptive Analytics:** Analyze transaction volumes, financial flows and transaction categories.

4. **Behavioral Analytics:** Identify unusual amounts, repetitive operations and changes in financial activity.

5. **Risk and Fraud Analytics:** Analyze accounting inconsistencies, fraudulent amounts and account-level exposure.

6. **Performance Evaluation:** Measure the effectiveness of the existing fraud flagging mechanism using classification metrics.

7. **Business Interpretation:** Translate analytical outputs into indicators that can support financial risk monitoring and investigation.

## 7. Business Value

This project illustrates how advanced SQL can support banking and financial risk management through:

| Business Area | Analytical Contribution |
|---|---|
| Transaction Monitoring | Identification of unusual financial activity |
| Fraud Analytics | Measurement of fraud rates and financial exposure |
| Risk Management | Analysis of financial concentration and account exposure |
| Financial Control | Detection of accounting inconsistencies |
| Behavioral Analytics | Identification of significant changes in transaction patterns |
| Counterparty Analysis | Monitoring of beneficiary diversity |
| Performance Monitoring | Evaluation of fraud flagging effectiveness |
| Decision Support | Prioritization of potential investigations |

## 8. Repository Structure

- `README.md` — Project documentation
- `sql/`
  - `01_daily_transaction_analysis.sql`
  - `02_unusual_transaction_amounts.sql`
  - `03_high_frequency_accounts.sql`
  - `04_fraud_by_transaction_type.sql`
  - `05_concentration_analysis.sql`
  - `06_daily_amount_spikes.sql`
  - `07_balance_anomalies.sql`
  - `08_distinct_beneficiaries.sql`
  - `09_fraud_detection_performance.sql`
  - `10_account_risk_ranking.sql`

## 9. Reproducibility

All SQL queries were developed using Google BigQuery and GoogleSQL syntax.

The original table reference used throughout the project is:

`banking-fraud-sql-analysis.banking_fraud.transactions`

To reproduce the analyses:

1. Download the original PaySim dataset from Kaggle.
2. Access Google BigQuery through Google Cloud Platform.
3. Import the dataset into an accessible BigQuery table.
4. Update the table reference in the SQL scripts if necessary.
5. Execute the SQL queries individually.

The original dataset is not included in this repository due to its size.

**Dataset:** [Download PaySim on Kaggle](https://www.kaggle.com/datasets/ealaxi/paysim1)

## 10. Limitations and Future Improvements

### Dataset Limitations

- PaySim contains synthetic transactions and does not fully represent real-world banking activity.
- The observation period is limited to 31 simulated days.
- Many originating accounts have limited transaction history, reducing the effectiveness of historical behavioral comparisons.
- Zero account balances may require additional data-quality investigations.
- Accounting anomalies do not necessarily indicate fraudulent activity.

### Analytical Limitations

- The concentration analysis currently selects accounts at or beyond the 80% cumulative threshold rather than isolating the accounts responsible for the first 80% of financial volume.
- Rolling averages use preceding observed activity days rather than consecutive calendar days.
- Exact comparisons between FLOAT64 values may generate accounting anomalies due to numerical precision.
- The beneficiary analysis calculates distinct beneficiary counts without explicitly ranking the results.
- Account-level fraud rankings measure historical fraud exposure rather than future fraud probability.
- Fraud detection performance evaluates the existing PaySim flagging rule, not a newly trained Machine Learning model.

### Future Improvements

- Implement dynamic anomaly detection thresholds.
- Introduce calendar-based rolling financial indicators.
- Develop account-level risk scoring.
- Improve data-quality and balance consistency checks.
- Build interactive dashboards using Power BI or Looker Studio.
- Develop predictive fraud detection models using Python and Machine Learning.
- Automate data ingestion and analytical workflows.
- Implement incremental data processing and scheduled monitoring.

## 11. Conclusion

This project demonstrates the application of advanced SQL and cloud-based data analytics to financial risk management and banking fraud analysis.

By processing more than 6.3 million transactions through ten business-oriented analytical missions, the project combines technical SQL capabilities with financial reasoning, behavioral analysis, risk monitoring and fraud detection performance evaluation.

It reflects a practical approach to transforming large-scale financial data into actionable analytical indicators that can support banking operations, financial control and risk management teams.

---

**Domain:** Banking | Finance | Risk Management | Fraud Analytics

**Technical Stack:** SQL | Google BigQuery | Google Cloud Platform | GitHub

**Core Skills:** Data Analytics | Financial Analytics | Advanced SQL | Transaction Monitoring | Anomaly Detection | Fraud Analytics | KPI Development | Risk Assessment
