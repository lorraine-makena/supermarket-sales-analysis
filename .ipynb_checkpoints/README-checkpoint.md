
📊 Supermarket Sales Analysis

Introduction


This report presents an analysis of a supermarket sales dataset containing 1,000 sales records and 17 variables, including branch, city, customer type, product line, payment method, revenue, gross income, and customer ratings. The purpose of the analysis was to identify key sales trends, revenue drivers, customer behavior patterns, and operational insights that can support better business decision-making.

🧾 Overview

This project analyzes supermarket sales data to understand how different factors such as product lines, customer behavior, location, and time influence revenue and overall performance.

The goal of the analysis was to move beyond raw numbers and uncover patterns that can help improve decision-making in areas like inventory planning, staffing, and customer experience.

📂 Dataset Description

The dataset contains 1,000 sales records with 17 variables, including:

Branch and city
Customer type and gender
Product line
Unit price, quantity, and total revenue
Payment method
Date and time of transaction
Gross income and customer ratings


Observations

There were no missing values in the dataset.
The dataset was complete enough for analysis.
Date and time columns were prepared for time-based analysis.

 Data Preparation


Before analysis, the dataset was checked for missing values, duplicates, and data type consistency. The date column was converted into datetime format, and additional variables such as hour and product line summaries were created to support trend analysis. Grouping and aggregation methods were then used to examine performance across product lines, time periods, and customer dimensions.


The time column was used to derive an hour variable for hourly sales analysis.

Objectives of the Analysis


The analysis aimed to:

identify the highest-performing product lines by revenue
determine peak sales hours
examine revenue patterns across cities and branches
assess customer behavior by payment method
identify areas where service quality may need improvement


Key Insights
1. Revenue is driven by specific product lines

The analysis showed that Food and Beverages generated the highest revenue at approximately $56,000, followed by Electronic Accessories at around $54,000.

This confirms that revenue is concentrated in a few high-performing categories rather than evenly distributed.

2. Sales vary across the day

The busiest sales period occurred at 19:00 (7 PM), generating the highest revenue among all hours.

This indicates that customer traffic peaks in the evening, likely after working hours.

3. Location impacts performance

Among the cities, Yangon generated the highest total revenue of approximately $106,000, followed closely by Mandalay and Naypyitaw.

This suggests that Yangon represents the strongest market in the dataset.

4. Payment methods show clear customer preference

The most commonly used payment method was Ewallet with approximately 345 transactions, followed by cash and credit card.

This indicates a strong preference for digital payment options.

5. Customer experience matters

Branch A recorded the highest average rating of approximately 7.1, while other branches scored slightly lower.

This shows that customer satisfaction varies across branches and should be monitored alongside sales performance.

📈 Business Implications

From the analysis, it is clear that performance is influenced by a combination of product demand, timing, location, and customer behavior.

Rather than treating all products and locations equally, the business should focus on what is already working and improve areas that show weaknesses.

💡 Recommendations

Based on the findings, the following actions are recommended:

Prioritize high-performing product lines in stock planning and promotions
Allocate more staff during peak sales hours to improve efficiency
Strengthen operations in top-performing cities to maximize revenue
Improve service quality in locations with lower customer ratings
Optimize the most frequently used payment methods to enhance customer convenience

 Conclusion

This analysis demonstrates that supermarket performance is not random but follows clear patterns driven by customer behavior and product demand.

By focusing on these patterns, the business can make more informed decisions, improve efficiency, and increase both customer satisfaction and revenue over time.

⚙️ Tools Used
Python
Pandas
Matplotlib
Jupyter Notebook
📎 Project Files
Supermarket_sales_analysis.ipynb → Full analysis and code
Dataset → Supermarket sales data
🔗 Author

Lorraine Makena