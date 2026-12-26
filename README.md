# Customer Segmentation using RFM Analysis and K-Means

## Project Overview
This project segments online store customers based on their purchasing behaviour using RFM (Recency, Frequency, Monetary) analysis and K-Means clustering.

The analysis uses transaction data and customer profiles to identify meaningful customer groups and recommend suitable marketing strategies.

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- Microsoft Word

## Methodology
1. Loaded transaction and customer profile datasets.
2. Removed return transactions and transactions with non-positive quantities.
3. Calculated Recency, Frequency and Monetary values for each customer.
4. Applied log transformation and StandardScaler.
5. Evaluated cluster counts from K=2 to K=8 using the Elbow Method and Silhouette Score.
6. Selected K=3 and performed K-Means clustering.
7. Used PCA to visualize the customer segments.

## Customer Segments

| Segment | Customers | Average Recency (days) | Average Orders | Average Spend (₹) |
|---|---:|---:|---:|---:|
| At-Risk Customers | 1,004 (41.83%) | 222.05 | 3.63 | 6,371.15 |
| Loyal High-Value Customers | 1,016 (42.33%) | 74.46 | 10.07 | 29,957.42 |
| Recent Low-Spend Customers | 380 (15.83%) | 26.83 | 1.64 | 2,866.45 |

**Total customers analysed:** 2,400

## Model Evaluation
- Selected number of clusters: **K = 3**
- Best Silhouette Score: **0.4177** at K=3.
- K=4 achieved a close score of 0.4157.
- PCA visualization was used to inspect the separation between clusters.

## Business Recommendations

### 1. At-Risk Customers
Send personalized win-back offers and reminders to encourage repeat purchases.

### 2. Loyal High-Value Customers
Provide loyalty rewards, VIP benefits and exclusive offers to retain valuable customers.

### 3. Recent Low-Spend Customers
Use product recommendations and repeat-purchase discounts to encourage more orders.

## Limitations
- The analysis is based on historical transaction data.
- Profit margins
