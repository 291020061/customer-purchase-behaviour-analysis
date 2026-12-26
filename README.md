# Customer Purchase Behaviour Analysis

## Project Overview
This project analyzes customer purchase behaviour in an online beauty and cosmetics retail dataset. The main aim is to understand customer activities, shopping patterns, and repeat purchase behaviour.

## Objectives
- Analyze customer shopping activities.
- Understand views, cart activities, and purchases.
- Identify repeat purchase behaviour.
- Study relationships between customer features.
- Find useful insights from customer activity data.

## Tools and Technologies
- Python
- Pandas
- Matplotlib
- Seaborn
- Google Colab
- GitHub

## Dataset Overview
- Total Events: 228,534
- Total Customers: 36,003
- Total Views: 97,417
- Total Cart Events: 89,977
- Total Purchase Events: 12,732

## Analysis Performed
1. Data Cleaning
2. Exploratory Data Analysis (EDA)
3. Hourly Customer Activity Analysis
4. Customer Feature Engineering
5. Repeat Purchase Distribution Analysis
6. Feature Correlation Analysis
7. Data Visualization

## Key Findings
- The highest customer activity was recorded at 11 AM UTC.
- 96.25% of customers had fewer than two purchase events.
- 3.75% of customers had two or more purchase events.
- Total events and unique products had a strong positive correlation (0.94).
- Repeat purchase behaviour had a positive correlation with total events (0.41).

## Important Note
Repeat purchase is defined as two or more purchase events by a customer. It is used as a proxy because confirmed repeat orders could not be identified from the available data.

## Project Files
- Customer_Purchase_Behaviour_Analysis.ipynb
- customer_features.csv
- feature_correlation_matrix.csv
- eda_summary.csv
- repeat_purchase_distribution.csv
- feature_correlation_heatmap.png

## Conclusion
This project helped identify customer activity patterns and understand repeat purchase behaviour using data analysis and visualization techniques.
