# Paisabazaar Banking Analysis – Credit Score EDA

## Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on customer financial data associated with Paisabazaar.

The objective is to understand customer financial behaviour and identify patterns, trends, and relationships between financial attributes and credit score categories.

The analysis explores how factors such as income, outstanding debt, payment delays, credit inquiries, credit history, and credit mix are associated with different credit score categories.

## Business Problem

Financial institutions rely on credit scores to assess customer creditworthiness and make informed lending decisions.

However, the relationships between customer financial behaviour and credit score categories are not always immediately apparent.

This project uses data analysis and visualization techniques to uncover meaningful insights that can support credit risk assessment and financial product recommendations.

## Business Objective

- Understand customer financial profiles and credit behaviour.
- Identify factors associated with Good, Standard, and Poor credit scores.
- Analyze relationships between income, debt, payment behaviour, and creditworthiness.
- Provide actionable insights to support credit risk assessment.
- Help financial institutions make more informed lending and customer recommendations.

## Dataset Description

The dataset contains 100,000 customer records and 28 columns.

Each record represents a customer's financial profile, including information related to:

- Customer demographics
- Annual income and monthly salary
- Bank accounts and credit cards
- Outstanding debt
- Payment delays
- Credit inquiries
- Credit history
- Credit mix
- Monthly balance and investment behaviour

### Target Variable

`Credit_Score`

The target variable contains three categories:

- Good
- Standard
- Poor

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn

## Project Workflow

### 1. Data Understanding
- Examined dataset dimensions and structure.
- Reviewed data types and statistical summaries.
- Identified numerical and categorical variables.

### 2. Data Cleaning and Wrangling
- Checked for duplicate records.
- Examined missing values.
- Cleaned whitespace in categorical variables.
- Converted selected numerical columns to appropriate data types.
- Identified identifier columns that are not useful for credit score analysis.

### 3. Exploratory Data Analysis

Performed structured analysis using:

- Univariate Analysis
- Bivariate Analysis
- Multivariate Analysis

### 4. Data Visualization

Used different visualization techniques to understand customer financial behaviour:

- Histograms and KDE plots
- Box plots
- Bar charts
- Grouped count plots
- Correlation heatmaps

## Key Insights

### Payment Behaviour
Customers with Poor credit scores generally exhibited higher payment delays and a greater number of delayed payments.

### Credit Inquiries
Customers with Poor credit scores had a higher median number of credit inquiries compared with customers in the Good credit score category.

### Outstanding Debt
Customers with Poor credit scores generally had higher outstanding debt, while customers with Good credit scores had lower median outstanding debt.

### Credit History
Customers with Good credit scores generally had longer credit histories compared with customers with Poor credit scores.

### Credit Mix
A Good credit mix was associated with a higher concentration of customers with Good credit scores, while a Bad credit mix was associated with poorer credit score categories.

### Financial Relationships
The correlation analysis identified several relationships:

- Monthly in-hand salary and monthly investment amount showed a strong positive correlation.
- Payment delay and number of delayed payments showed a strong positive correlation.
- Outstanding debt was positively correlated with credit inquiries and interest rate.
- Credit history age was negatively correlated with outstanding debt.

## Business Recommendations

Based on the analysis:

1. Monitor customers with high outstanding debt and frequent payment delays.
2. Encourage responsible credit utilization and timely repayments.
3. Evaluate frequent credit inquiries during credit assessment.
4. Provide personalized financial guidance to customers with weaker credit profiles.
5. Consider multiple financial indicators when assessing customer creditworthiness.

## Conclusion

The project provides a comprehensive understanding of customer financial behaviour through exploratory data analysis.

The findings highlight meaningful associations between credit scores and factors such as payment delays, outstanding debt, credit inquiries, credit history, and credit mix.

These insights can help financial institutions improve their understanding of customer credit profiles and support more informed credit risk assessment and financial product recommendations.

## Project Files

- `creditcard_capstone_project(1).ipynb` – Jupyter Notebook containing data cleaning, exploratory data analysis, visualizations, insights, and business recommendations.

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Download or provide access to the dataset.
4. Open the Jupyter Notebook.
5. Update the dataset file path in the notebook.
6. Run the notebook cells sequentially.

## Author

Nikhil
