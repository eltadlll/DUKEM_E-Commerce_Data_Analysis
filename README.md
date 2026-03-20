# DUKEM_E-Commerce_Data_Analysis
**Summary and Findings of E-commerce Customer Data Analysis**

Based on the comprehensive analysis of the e-commerce customer data, here's a summary of the key findings:

**1. Data Preparation & Feature Engineering:**
* The dataset, comprising 250,000 entries and 13 columns, was successfully loaded and cleaned. This involved converting the `Purchase Date` to datetime format, imputing missing `Returns` values with their mean, and `Customer Age` and `Age` with their median. Duplicate entries were also removed.
* Several new features were engineered to enrich the analysis, including `Year`, `Month`, `Year-Month`, `Day_of_Week`, `Hour`, `Average Order Value (AOV)`, `Age Group`, and a flag for `Is_High_Value` transactions.

**2. Sales Performance Over Time:**
* **Monthly Sales Trends:** The analysis of total sales revenue over time indicated a relatively stable trend throughout the observed period (2020-2021), with no drastic peaks or troughs, suggesting consistent overall demand.
* **Daily and Hourly Patterns:** The heatmap analysis of sales by day of the week and hour of day can reveal specific periods of high activity, which would require visual inspection to pinpoint exact peak times.

**3. Product Category Analysis:**
* **Top Performers:** 'Books' and 'Clothing' emerged as the leading product categories, generating the highest total revenue and selling the largest quantities. 'Electronics' and 'Home' categories followed, contributing significantly but less than the top two.

**4. Customer Demographics and Payment Methods:**
* **Age and Gender Distribution of Revenue:** Revenue contributions were observed to be relatively balanced across genders. Most age groups, particularly those between 26 and 65, showed significant contributions to total revenue.
* **Payment Method Preference:** 'Credit Card' was the most popular payment method, accounting for the largest share of total revenue. 'PayPal' was the second most preferred, followed by 'Cash', while 'Crypto' represented the smallest proportion of transactions.

**5. Customer Behavior and Churn Analysis:**
* **RFM Metrics:** Recency, Frequency, and Monetary (RFM) values, along with Total Returns, were calculated for each customer to understand purchasing behavior.
* **Churn Insights:** A crucial finding from the correlation analysis is that `Recency`, `Frequency`, `Monetary`, and `Total_Returns` show extremely weak correlations with `Churn_Status`. This suggests that, in this dataset, these standard RFM metrics are not strong indicators for predicting customer churn. The boxplot comparing `Monetary` value against `Churn_Status` would likely reinforce this, showing similar lifetime spending patterns between churned and retained customers.

**Overall, the analysis provides a comprehensive view of sales trends, product category performance, demographic insights, and payment preferences. However, it highlights that traditional RFM metrics might not be sufficient on their own to predict customer churn effectively for this specific dataset.**
