 Overview

This project analyzes taxi trip data to understand how different payment types (cash vs card) impact revenue. Using hypothesis testing and exploratory data analysis, the goal is to derive actionable insights that can help maximize earnings for taxi drivers.

Objective
Analyze the relationship between payment type and revenue generation
Identify which payment method contributes more to higher fares
Use statistical hypothesis testing to validate findings
Dataset
Source: NYC Taxi Trip Data (January 2020)
File used: yellow_tripdata_2020-01.csv
Tech Stack
Python 
Pandas
NumPy
Matplotlib / Seaborn (for visualization)
Statistical Testing (Hypothesis Testing)
Project Workflow
1. Data Loading
Imported dataset using Pandas
Initial inspection using .head() and .tail()
2. Data Cleaning
Removed irrelevant columns
Handled missing values (~1%) by dropping
Removed duplicate records
Converted data types where required
3. Feature Engineering
Calculated trip duration from pickup & drop-off time
Selected relevant columns for analysis
4. Exploratory Data Analysis (EDA)
Distribution of fares
Comparison of payment types
Insights into trip patterns
5. Hypothesis Testing
Defined null and alternate hypotheses
Compared revenue between cash vs card payments
Applied statistical test to validate results
Key Insights
Payment type has a measurable impact on revenue
Card payments tend to show higher average fare values (if that’s what your result shows — adjust if needed)
Statistical testing confirms whether the difference is significant
Conclusion

The analysis suggests that encouraging certain payment methods can potentially increase revenue. These insights can help taxi operators and platforms optimize their strategies.