# E-Commerce Sales Analysis

*A data analysis project exploring sales performance, customer
behaviour, and purchasing trends.*

## 📖 Table of Contents

-   [Project Overview](#-project-overview)
-   [Data Source](#-data-source)
-   [Tools & Technologies](#-tools--technologies)
-   [Data Cleaning & Preparation](#-data-cleaning--preparation)
-   [Exploratory Data Analysis (EDA)](#-exploratory-data-analysis-eda)
-   [Key Insights](#-key-insights)
-   [Recommendations](#-recommendations)
-   [How to Use](#-how-to-use)

## 📊 Project Overview

This project analyses an E-commerce dataset to understand sales
performance and customer purchasing behaviour. The main objective is to
identify sales trends, popular product categories, customer preferences,
and patterns across cities, payment methods, and devices. Python was
used for data cleaning and exploratory analysis, and Power BI was used
to create interactive dashboards that present the findings clearly.

## 🗂️ Data Source

-   **Dataset:** Saturia -- E-Commerce Dataset
-   **Source:** Hugging Face
-   **Data period:** 2024--2025
-   **Number of rows:** 5000 Rows
-   **Number of columns:** 21

The dataset includes order and customer details, order date, age,
gender, city, product category, unit price, quantity, discount amount,
sales amount, payment method, device type, session duration, pages
viewed, returning-customer status, delivery time, customer rating, and
date-related fields (year, month, and month name).

## 🛠️ Tools & Technologies

-   **Programming language:** Python
-   **Data analysis:** Pandas, NumPy
-   **Data visualization:** Matplotlib, Seaborn
-   **Dashboard and reporting:** Microsoft Power BI
-   **Notebook environment:** Google Colab  Notebook

## 🧹 Data Cleaning & Preparation

The dataset was cleaned and prepared using Python and Pandas to improve data quality and ensure accurate analysis.
The following cleaning steps were performed:
• Checked dataset shape, column names and data types.
• Converted all column names into lowercase for consistency.
• Checked duplicate records and duplicate order IDs.
• Checked for missing values across all columns.
• Removed unnecessary spaces from categorical and text columns.
• Verified and corrected data types where required.
• Converted the date column into the proper datetime format.
• Extracted year, month and month name from the date column.
• Checked for invalid or unrealistic age values.
• Checked negative and zero values in unit price and quantity.
• Verified discount amounts and total transaction amounts.
• Checked customer ratings to ensure they were within the 1–5 range.
• Identified unusual values and potential outliers in numerical columns.
• Checked the consistency of sales calculations using unit price, quantity and discount amount.
• Performed data validation to ensure the dataset was ready for further analysis.

## 🔍 Exploratory Data Analysis (EDA)

Performed Exploratory Data Analysis using Python to understand customer behaviour, sales performance and business trends.

Univariate Analysis
• Analysed the distribution of customer ages.
• Examined the distribution of unit prices and total sales.
• Analysed order quantities and discount amounts.
• Studied customer ratings and delivery time distributions.
• Identified skewness in numerical columns.
• Used log transformation to understand highly skewed sales data.
Bivariate Analysis
• Analysed sales performance across different product categories.
• Compared total revenue by city.
• Studied monthly sales trends.
• Compared customer ratings across product categories.
• Analysed the relationship between unit price and total amount.
• Examined the relationship between delivery time and customer ratings.
• Compared sales across different payment methods.
• Analysed returning and non-returning customer behaviour.
Multivariate Analysis
• Analysed sales performance based on product category, city and gender.
• Compared customer age groups with purchasing behaviour.
• Examined the impact of discounts on total sales.
• Studied relationships between quantity, unit price and total amount.
• Analysed customer ratings based on product category and delivery time.
Key Business Metrics
• Total Revenue
• Total Orders
• Average Order Value (AOV)
• Returning Customer Rate
• Average Customer Rating
• Average Delivery Time

## 💡 Key Insights

The analysis and dashboards were used to examine: - Overall sales
performance and order activity. - Monthly sales trends and changes over
time. - Sales distribution across product categories and cities. -
Customer preferences across payment methods and device types. - Customer
behaviour, including returning-customer status and ratings.

*Add 3--5 specific findings from your final charts here. Include actual
values or percentages where available; do not add estimates.*

## 🚀 Recommendations

Based on the patterns identified in the analysis, the business can
consider the following actions: - Focus on product categories that show
stronger sales performance. - Review sales performance across cities and
plan targeted marketing activities. - Use customer purchasing patterns
to improve promotional campaigns. - Encourage repeat purchases through
suitable customer-retention strategies. - Monitor delivery time and
customer ratings to identify opportunities to improve customer
experience.

## ⚙️ How to Use

1.  Download or clone this project repository.

2.  Download the E-commerce dataset from its source and place the CSV
    file in the project folder.

3.  Open the notebook in Google Colab  Notebook.

4.  Install the required Python libraries if they are not already
    available:

    ``` bash
    pip install pandas numpy matplotlib seaborn
    ```

5.  Update the dataset file path in the notebook if necessary.

6.  Run the notebook cells in order to perform data cleaning and
    exploratory analysis.

7.  Open the Power BI report file in Power BI Desktop to explore the
    interactive dashboards.

**Note:** Update the dataset row count, add your actual key findings,
and insert your dashboard screenshots before submitting or publishing
the project.

