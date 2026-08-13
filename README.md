# Smart Retail Analytics System using Machine Learning & Market Basket Analysis

## Project Overview

This project develops a Smart Retail Analytics System using Machine Learning and Market Basket Analysis.

The system analyzes retail transaction data to understand customer purchasing behavior, predict sales, classify customers, and recommend products based on purchasing patterns.

## Objectives

1. Analyze customer purchasing behavior.
2. Classify customers into different segments.
3. Predict sales using Machine Learning.
4. Discover frequently purchased product combinations.
5. Generate product recommendations.

## Dataset

Dataset: Online Retail Dataset

The dataset contains retail transaction information including:

- InvoiceNo
- StockCode
- Description
- Quantity
- InvoiceDate
- UnitPrice
- CustomerID
- Country

## Data Preprocessing

The following preprocessing steps were performed:

- Removed transactions without CustomerID.
- Removed cancelled transactions.
- Removed invalid quantities.
- Removed transactions with invalid prices.
- Created a Total_Sales column.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- MLxtend
- Joblib

## Machine Learning Techniques

### 1. Customer Classification

Customers were classified into:

- Low Spending
- Medium Spending
- High Spending

Algorithm used:

**Decision Tree Classifier**

### 2. Sales Prediction

Daily sales were calculated and Linear Regression was used to predict sales.

Algorithm used:

**Linear Regression**

Evaluation metrics:

- MAE
- MSE
- R² Score

### 3. Market Basket Analysis

The Apriori algorithm was used to identify frequently purchased products.

The following association-rule metrics were analyzed:

- Support
- Confidence
- Lift

### 4. Product Recommendation

Association rules were used to recommend products that are likely to be purchased together.

## Project Workflow

1. Data Collection
2. Data Loading
3. Data Cleaning
4. Exploratory Data Analysis
5. Customer Analysis
6. Customer Classification
7. Sales Prediction
8. Market Basket Analysis
9. Association Rule Generation
10. Product Recommendation
11. Model Evaluation
12. Model Saving

## Output

The system provides:

- Customer spending segments
- Sales prediction
- Frequent product combinations
- Association rules
- Product recommendations
- Visualizations
- Trained Machine Learning models

## Conclusion

The Smart Retail Analytics System demonstrates how Machine Learning and Market Basket Analysis can be applied to retail transaction data.

The system can help retailers understand customer behavior, identify important products, predict sales, and provide product recommendations based on purchasing patterns.