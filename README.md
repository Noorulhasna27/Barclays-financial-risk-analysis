# Barclays-financial-risk-analysis
Python financial risk analysis project on Barclays transactional data
📊 Financial Risk Analysis with Python — Barclays

A complete Customer Financial Behavior and Risk Analysis project built in Python, simulating the role of a Financial Data Analyst at Barclays. This project cleans and analyzes 800+ customer transaction records to uncover behavioral patterns, segment customers, detect financial risk, and validate hypotheses through statistical testing.
🎯 Problem Statement

Barclays' executive team wants to understand:

How customers interact with different account types (Savings, Current, Credit)
Trends in debit vs. credit transactions across segments
Accounts with unusually high risk or inconsistent financial activity
Transaction behaviors that correlate with lower balances or overdraft incidents
🎯 Objective

Build a complete Customer Financial Behavior and Risk Analysis Report using Python — cleaning and consolidating Barclays' customer account data, uncovering transaction insights, and helping decision-makers align customer strategies with usage trends and financial risk indicators.

🗂️ Dataset
Metric	Value
Total transactions	800
Unique accounts	193
Unique customers	184
Date range	Jan 2023 – Jun 2024
Missing values (post-cleaning)	0

Fields: TransactionID, CustomerID, AccountID, AccountType, TransactionType, Product, Firm, Region, Manager, TransactionDate, TransactionAmount, AccountBalance, RiskScore, CreditRating, TenureMonths

🛠️ Tech Stack

Python · Pandas · NumPy · Matplotlib · Seaborn · SciPy
Tasks Performed

Task 1: Data Cleaning & Formatting
Validated and converted TransactionAmount / AccountBalance to numeric types
Parsed TransactionDate from DD-MM-YYYY string format into datetime objects
Standardized categorical fields (AccountType, TransactionType, Product, Region, Firm, Manager)
Result: 0 missing values, 0 invalid dates after cleaning

Task 2: Descriptive Transactional Analysis
2.1 Monthly & yearly credit/debit/net-volume summaries
2.2 Credit vs. debit trend visualization over time
![creditvsdebit](creditvsdebit.png)

2.3 Top/bottom performing accounts by net inflow
2.4 Dormant account flagging (60-day inactivity rubric) → 166 of 193 accounts (86%) showed at least one dormancy gap

Task 3: Customer Profile Building
3.1 Activity-level segmentation: High (≥5 txns) / Medium (3–4) / Low (<3)
3.2 Balance & volume segmentation (median-split)
3.3 Customer profiles: High-net-inflow (49 accounts), High-frequency low-balance (27), Negative/near-zero balance (2)

Task 4: Financial Risk Identification
Overdraft detection (14 accounts), large-withdrawal tracking, balance volatility (coefficient of variation)
IQR & z-score anomaly detection on transaction amounts
7 accounts flagged with irregular/suspicious behavior

Task 5: Visualization
6-panel EDA dashboard: transaction distribution, account type balances, risk score distribution, regional volume, credit rating vs. balance, transaction type share
![creditvsdebit](creditvsdebit.png)
![creditvsdebit](creditvsdebit.png)

Task 6: Hypothesis Testing
Welch's t-test: do high-volume accounts have higher average balances than low-volume accounts?
Result: Failed to reject H0 (p = 0.80) — transaction frequency alone does not predict account balance

💡 Key Insights
Debits outweighed credits in most months across 2023–2024, producing a net cash outflow trend
86% of accounts showed a dormancy gap at some point — a strong candidate for re-engagement campaigns
7 accounts flagged for irregular/suspicious behavior warrant manual risk review
Transaction volume does not significantly predict balance — customer value segmentation should weight tenure and credit rating instead
49 high-net-inflow accounts represent a strong base for premium relationship management
