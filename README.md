Indian Personal Loan Default Risk Analysis – EDA Using Python

This project focuses on Exploratory Data Analysis (EDA) of an Indian personal loan dataset to understand borrower characteristics and identify patterns associated with loan defaults.
The analysis explores demographic information, income, employment, existing financial obligations, credit history, and loan characteristics to generate meaningful business insights.

## Project Objectives
- Understand the distribution of loan defaults.
- Analyse borrower demographics and financial profiles.
- Compare defaulters and non-defaulters.
- Identify patterns in credit scores, repayment behaviour, and existing financial obligations.
- Explore relationships between numerical variables.
- Generate actionable business insights through data analysis.

## Dataset

- Dataset: `india_personal_loan_default_risk_2026.csv`
- Records: 25,000 applicants
- Features: 22 columns
- Target variable: `default_flag`

**Target variable:**
- `0` – Non-defaulter
- `1` – Defaulter

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Kaggle Notebook

## Analysis Performed

### 1. Data Understanding and Cleaning
- Dataset inspection and structural analysis
- Missing-value identification and treatment
- Duplicate record checks
- Data type inspection

### 2. Categorical Analysis
- Default distribution by gender
- Marital status analysis
- Employment type comparison
- City tier analysis
- Loan purpose analysis
- Collateral status analysis

### 3. Numerical Analysis
- Descriptive statistics
- Comparison of defaulters and non-defaulters
- Analysis of income, CIBIL scores, EMIs, credit utilisation, and repayment history

### 4. Data Visualisation
- Boxplots
- Histograms
- Bar charts
- Correlation heatmap

## Key Findings

- Defaulters had lower average and median CIBIL scores.
- Defaulters showed higher credit utilisation and more late payments.
- Defaulters had higher average existing EMI obligations.
- Applicants with collateral had a lower observed default rate.
- Default rates varied across employment categories, city tiers, and loan purposes.

## Business Insights

The findings highlight the importance of reviewing credit history, repayment behaviour, existing financial obligations, and loan affordability when assessing borrower risk.

## Project Limitations

- This project uses descriptive and exploratory analysis only.
- The findings indicate associations and do not establish causation.
- No machine learning or predictive modelling was performed.
- The methodology behind the supplied `default_risk_score` variable was not documented.

## Conclusion

This project demonstrates how Python-based exploratory data analysis can help uncover patterns in loan applicant data and translate them into meaningful business insights for financial risk analysis.
