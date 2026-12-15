# Customer Segmentation Using Unsupervised Learning
## Project Summary Report

### 1. Business Problem and Dataset

The main objective of this project is to identify different customer groups based on their purchasing behaviour and help businesses develop effective marketing strategies. Understanding customer behaviour allows businesses to improve customer engagement, customer retention, and sales performance.

The **Online Retail II dataset** from the UCI Machine Learning Repository was used. The original dataset contained 1,067,371 transaction records. After data cleaning and filtering for United Kingdom customers, 725,250 records and 5,350 unique customers were retained.

### 2. RFM Feature Engineering and Preprocessing

RFM analysis was performed to understand customer purchasing behaviour using three features:

- **Recency:** Number of days since the customer's last purchase.
- **Frequency:** Number of unique invoices or orders made by the customer.
- **Monetary:** Total amount spent by the customer.

Outliers were handled using the IQR-based capping method to reduce the influence of extreme values without deleting customer records. Frequency and Monetary showed positive skewness, so `log1p()` transformation was applied to make their distributions more symmetrical. Finally, StandardScaler was used to standardize all three features so that they contributed fairly to distance-based clustering algorithms.

### 3. Algorithm Comparison and Final Selection

Three clustering algorithms were implemented: K-Means, Agglomerative Clustering, and DBSCAN.

Their performance was evaluated using Silhouette Score, Davies-Bouldin Index, and Calinski-Harabasz Score.

| Algorithm | Silhouette Score | Davies-Bouldin |
|---|---:|---:|
| K-Means | **0.3735** | 0.9054 |
| Agglomerative | 0.3708 | **0.8786** |
| DBSCAN | 0.3335 | 1.0272 |

K-Means achieved the highest Silhouette Score and the best overall ranking across all three evaluation metrics. It also produced consistent results across five different random states, with a mean score of 0.3735 and standard deviation of 0.0000.

This result matches business intuition because K-Means identified four meaningful customer groups that can support targeted marketing strategies. Therefore, K-Means was selected as the recommended algorithm.

### 4. Identified Customer Segments

Four customer segments were identified:

- **Champions (Cluster 0):** These customers purchase recently, frequently, and spend the most. They represent the most valuable customer group.
- **Loyal Customers (Cluster 3):** These customers purchase fairly regularly and generate moderate spending. They can be encouraged through loyalty rewards.
- **Hibernating Customers (Cluster 2):** These customers have not purchased for a long time and show low purchase activity. They may need re-engagement campaigns.
- **At-Risk Customers (Cluster 1):** These customers have low purchase frequency and spending. Personalized offers may encourage them to purchase again.

### 5. Future Improvements

In the next iteration, additional features such as customer demographics, product preferences, discount usage, browsing behaviour, and purchase channels can improve segmentation quality.

Semi-supervised learning can also be explored by using available customer labels or business feedback to refine the segments. Finally, a real-time scoring API can be developed using the saved scaler and K-Means model to automatically assign segments to new customers and support personalized marketing campaigns.

### 6. Conclusion

This project successfully demonstrated how RFM analysis and unsupervised machine learning can identify meaningful customer segments. K-Means provided the best overall clustering performance and stable results. These insights can help businesses improve customer retention, marketing effectiveness, and long-term customer relationships.

---

**Project:** Customer Segmentation Using Unsupervised Learning  
**Final Recommended Algorithm:** K-Means Clustering  
**Author:** Shivani Marakana