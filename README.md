# 🛍️ Customer Segmentation with K-Means Clustering
## 📖 Project Overview

This project applies K-Means Clustering to segment customers based on their purchasing behavior.
Using the Online Retail Dataset, we group customers into meaningful segments according to their Recency, Frequency, and Monetary (RFM) values.

This analysis helps businesses identify different customer types — such as loyal, occasional, or inactive customers — and make data-driven marketing decisions.

### 🧩 Dataset

Source: Online Retail Dataset (UCI / Kaggle)

Description: Transactions from a UK-based online retail store between 2010–2011.

### Main Features:

InvoiceNo — Invoice number

StockCode — Product code

Description — Product name

Quantity — Number of items purchased

InvoiceDate — Date of the transaction

UnitPrice — Price per item

CustomerID — Unique customer identifier

Country — Country of the customer

### ⚙️ Steps and Methodology
1. Data Cleaning

Removed missing CustomerID values.

Filtered out transactions with non-positive Quantity or UnitPrice.

2. Feature Engineering

Created a new column:

df["TotalPrice"] = df["Quantity"] * df["UnitPrice"]


Built an RFM table using groupby(CustomerID):

Recency: Days since the customer’s last purchase

Frequency: Number of purchases (count of invoices)

Monetary: Total amount spent

3. Feature Scaling

Used StandardScaler to normalize the RFM data before clustering.

4. Choosing Optimal k (Elbow Method)

Tested different cluster counts (k = 1–10) and plotted Inertia (SSE) to identify the “elbow point” — where adding more clusters gives diminishing returns.

5. Model Training

Applied KMeans with the optimal number of clusters (typically k = 3 or 4) to segment customers.

6. Cluster Analysis

Interpreted clusters based on mean RFM values:

Cluster 0: Loyal & high-value customers

Cluster 1: Inactive or lost customers

Cluster 2: Occasional or average customers

### 📊 Results and Insights

The K-Means algorithm successfully identified distinct customer groups:

High-spending loyal customers

Irregular or one-time buyers

Customers who haven’t purchased recently

These insights can help businesses:

Design targeted marketing campaigns

Predict churn

Improve customer retention strategies

### 🧠 Technologies Used

Python

Pandas

NumPy

Matplotlib

Scikit-learn

### 🚀 How to Run
pip install pandas numpy matplotlib scikit-learn


### Run the Jupyter Notebook:

jupyter notebook Customer_Segmentation.ipynb

### 📁 File Structure
├── Customer_Segmentation.ipynb
├── Online Retail.csv
├── README.md

### 💡 Future Improvements

Use DBSCAN or Hierarchical Clustering for comparison.

Add time-based analysis (monthly purchasing patterns).

Visualize clusters in 3D using PCA.
