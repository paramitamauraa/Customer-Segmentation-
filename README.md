Customer Segmentation by Income and Spending (K-Means)

Grouping customers by income and total spending so that marketing actions can be tailored to each group.

Business question

Which customer groups exist, and how should each one be approached?

Data
File: marketing_campaign.csv (tab-separated)
Subset analysed: the first 560 records
Features used: Income and Total_Spending (sum of spending on wines, fruits, meat, fish, sweets and gold products)
Method
Filled missing income values with the median and built Total_Spending.
Explored the relationship between income and spending.
Standardised both features.
Compared k = 2 to 6 using the elbow method, Silhouette, Davies-Bouldin and Calinski-Harabasz.
Fitted K-Means with k = 3 and profiled each cluster.

Choice of k: Silhouette, Davies-Bouldin and Calinski-Harabasz all scored best at k = 2. k = 3 was used because it separates a middle segment that can be targeted differently, at the cost of weaker cluster separation.

Final model: Silhouette 0.50, Davies-Bouldin 0.73.

Results
Segment	Customers	Avg. income	Avg. spending	Share of total spending
High value (cluster 0)	112 (20%)	78,357	1,547	52%
Mid value (cluster 2)	154 (28%)	63,441	791	37%
Low value (cluster 1)	294 (52%)	34,835	130	11%

Key insight: 20% of customers account for about 52% of spending in this subset.

Recommendations
Segment	Action	Suggested KPI
High value	Exclusive loyalty programme, priority service, premium offers	Retention rate
Mid value	Product bundling	Average spending per customer
Low value	Discount campaigns and referral programme	Purchase conversion rate

These actions are proposals and have not been tested.

Limitations
Only two features are used; demographics, recency and channel behaviour are ignored.
Only 560 records are analysed, so results may not represent the full dataset.
The segments describe spending patterns and do not show what causes them.
How to run
Install: pip install pandas numpy matplotlib seaborn scikit-learn
Place marketing_campaign.csv in a sample_data/ folder.
Run Data_Mining_Segmentasi_Nilai.ipynb from top to bottom.
Tools

Python, pandas, scikit-learn, matplotlib, seaborn
