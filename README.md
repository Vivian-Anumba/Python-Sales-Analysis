# EXPLORATORY DATA ANALYSIS – SALES DATA ANALYSIS PROJECT

The Sales Data Analysis project is designed to analysis a sales data consisting of 9 columns: Order ID, Date, Product, Price, Quantity, Purchase Type, Payment Method, Manager, and City. The purpose of the analysis is to use python to uncover insights such as the most preferred payment method, best-selling products, top-performing cities and managers, and overall sales trends. By applying data analysis and visualization techniques using Pandas, and Matplotlib, the project aims to uncover trends, performance, and key patterns within the dataset.

## Objectives 
- Clean and preprocess the dataset to ensure data integrity. 
- Create a column for revenue. 
- Analyze distribution and trends. 
- Solve business question. 
- Identify important insights that can help business.

## Expected Outcomes 
- A comprehensive understanding of the dataset through summary statistics. 
- Clear visual representations of sales distribution across rejoin and product. 
- Identification of high revenue and sales. 
- Actionable insights for decision-making.

## Key Questions 
- What was the Most Preferred Payment Method? 
- Which one was the Most Selling Product by Quantity and by Revenue? 
- Which City had maximum revenue, and Which Manager earned maximum revenue? 
- What was the Average Revenue? 
- What was the Average Revenue of November & December? 
- What was the Standard Deviation of Revenue and Quantity? 
- What was the Variance of Revenue and Quantity? 
- Was the revenue increasing or decreasing over the time? 
- What was the Average 'Quantity Sold' & 'Average Revenue' for each product? 
- What was the total number of orders or sales made?

# SALES DATA ANALYSIS PROJECT

 ## Table of Content
- [Project Overview](#project-overview)
- [Results](#results)
- [Recommendation](#recommendation)
- [Limitations](#limitations)
  
### Project Overview 

This Data Analysis Project aims to provide insight from a dataset containing details about a sales data consisting of 9 columns: Order ID, Date, Product, Price, Quantity, Purchase Type, Payment Method, Manager, and City, to uncover insights such as the most preferred payment method, best-selling products, top-performing cities and managers, and overall sales trends.

## Tools
- Excel [Website](https://office.com)
- Jupyter Notebook

## Cleaning and Preprocessing the Dataset
  To ensure data integrity:
  1.  Importing Libraries & Load Dataset
  2.  Removing duplicates (if any)
  3.  Clean header
  4.  Fix formatting issues (extra spaces)
  5.  Create revenue column 

## Exploratory Data Analysis (EDA)
  Key Questions
- What was the Most Preferred Payment Method? 
- Which one was the Most Selling Product by Quantity and by Revenue? 
- Which City had maximum revenue, and Which Manager earned maximum revenue? 
- What was the Average Revenue? 
- What was the Average Revenue of November & December? 
- What was the Standard Deviation of Revenue and Quantity? 
- What was the Variance of Revenue and Quantity? 
- Was the revenue increasing or decreasing over the time? 
- What was the Average 'Quantity Sold' & 'Average Revenue' for each product? 
- What was the total number of orders or sales made?

## Data Analysis
Code Used:
Import Library

<pre> import pandas as pd
import matplotlib.pyplot as plt </pre>

Import Dataset

<pre>
# Import dataset (Excel)
df = pd.read_excel("sales_data.xlsx", header=1) # Replace correct header 
print(df.head())
print(df.info()) </pre>

Clean Dataset

<pre>
# Remove duplicates
df.drop_duplicates(inplace=True)

# Clean headers
df.columns = df.columns.str.strip()

# Clean string values
df = df.applymap(lambda x: x.strip() if isinstance(x, str) else x)

# Create Revenue column
df['Revenue'] = df['Price'] * df['Quantity']

# Display first few rows
df.head() </pre>

### Results
Summary of Key Insights from the Car Inventory Analysis Price Trends:

1. Credit cards emerged as the most preferred payment method, indicating customer reliance on cashless transactions.
2. Among the products, beverages recorded the highest sales volume, while burgers generated the highest revenue, suggesting their strong profitability.
3. Lisbon City stood out as the top-performing location, with Manager Joao Silva leading revenue generation.
4. Financially, the business maintained an average revenue of approximately 3,029, with a steady increase from November (2,939) to December (3,102).
5. The standard deviation and variance figures highlighted moderate variability in both revenue and quantity sold, showing some fluctuations in demand.
6. Weekly sales trends indicated consistent activity but lacked a significant upward or downward trend, partly due to the limited timeframe of just two months.
7. Product-level analysis revealed that beverages and fries were the most frequently purchased items, while burgers contributed the highest average revenue.
8. Overall, 254 orders were processed, reflecting moderate but stable customer engagement.

### Recommendation
We recommend the following: 

1. Focus on high performers: Promote burgers as a premium item since they generate the most revenue and keep beverages and fries well-stocked due to high demand.
2. Leverage top locations: Invest in Lisbon City operations and support top-performing managers like Joao Silva to maximize returns.
3. Payment strategy: Since credit cards are the preferred payment method, ensure smooth, secure, and fast processing, and consider incentives for card payments.
4. Growth opportunities: Explore why sides and chicken sandwiches underperform and improve marketing, pricing, or variety to boost sales.
5. Track trends: Continue monitoring revenue patterns monthly to identify growth or seasonal dips early.

### Limitations

While the analysis provided key insights on sales performance, This analysis is based on data covering only two months (November and December), which may not fully represent long-term sales trends. Some manager names contained inconsistencies (extra spaces) that could affect grouping accuracy. The dataset may also have missing context, such as promotions, or external factors influencing sales (review).
