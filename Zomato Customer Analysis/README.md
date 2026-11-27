# Zomato Customer Analysis



# Description

The main goal of this analysis is to identify different types of Zomato customers, understand their characteristics, and analyze how their demographics may influence their purchasing behaviors. 


# Table of Contents For Repository Artifacts

| File number | Title | Description |
| :-----------: | ----------- |----------- |
| 1 | Zamoto Customer Analysis | The PowerBI Dashboard|
| 2 | Zomato Customer Analysis Data | A folder containing the Excel notebooks for Orders and Users.|
| 3 | Zomato Customer Analysis Research Plan | A PDF outlining my thought process on analyzing the data.|
| 4 | Zomato Customer Analysis Report | A PDF containing my final report.|
| 5| README.md | The current page.|

# DATA

* PowerBI Dashboard can be found [HERE](https://app.powerbi.com/groups/me/reports/3833567b-50a4-437f-b22f-af92377c212e?ctid=1e4d5237-395e-4e36-8a5e-8b90b808cae9&pbi_source=linkShare)

# Process

1. Examined the datasets to understand available columns, identify relevant fields for customer segmentation, and establish the relationship between the Users and Orders datasets using User ID.


2. Cleaned and prepared the data by checking for missing values, removing duplicates, standardizing categories, and verifying that income, sales, and quantity fields were correctly formatted.


3.  Created a relationship between the Users and Orders datasets using User ID so I can analyze both customer information and purchasing activity together.


4.  Created customer-level metrics and classifications, including total sales, order counts, average order value, income groups, and customer segments.


5.  Analyzed customer demographics, including age, gender, occupation, education, and marital status, to understand the overall composition of Zomato's customer base.


6.  Grouped customers based on demographic characteristics and income levels to identify distinct customer segments and compare their spending behaviors.


7.  Evaluated sales, order volume, and average order value across customer segments to identify purchasing patterns and high-value customer groups.


8.  Built an interactive Power BI dashboard featuring customer demographics, segmentation, and purchasing behavior to highlight key insights and support data-driven decisions.



# Data

> ## Users Dataset 
>
> The Users dataset contains information about Zomato customers, including: 
> * User ID 
> * Name 
> * Email 
> * Age 
> * Gender 
> * Marital status 
> * Occupation 
> * Monthly income 
> * Educational qualifications 
> * Family size 



> ## Orders Dataset
> 
> The Orders dataset contains customer purchasing information, including: 
> * Order date 
> * Sales quantity 
> * Sales amount 
> * Currency 
> * User ID 
> * Restaurant ID



# Assumptions

* Customers with higher monthly incomes may have higher spending amounts compared to lower-income customers.
* Customer purchasing behavior may differ depending on factors such as occupation, education level, and marital status. 
* Zomato customers can be separated into different groups based on their demographic and financial characteristics.
* Some customer segments will contribute more revenue than others because of differences in ordering frequency and spending habits. 



# Findings

* Customers aged 22–25 represent the largest portion of Zomato's customer base, with 23-year-olds accounting for the highest number of customers. This indicates that young adults are the platform's primary customer demographic.  
* The analysis did not support the original hypothesis that higher-income customers would generate the highest total sales. Instead, customers in the "No Income" segment generated the highest total sales. 
* The "Below $120" income segment recorded the highest average order value, indicating that the highest-spending individual orders did not come from the highest-income customers. 
* Students generated both the highest total sales and the highest average order value, identifying students as a high-value customer segment within this dataset. 
