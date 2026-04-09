# 🧠 Customer Segmentation using K-Means Clustering

## 📌 Project Overview

This project focuses on **Customer Segmentation** using **Unsupervised Learning (K-Means Clustering)**.
The goal is to group customers based on their **spending behavior** and **income**, and provide **data-driven marketing strategies** for each segment.

---

## 🎯 Objective

* Analyze customer data using EDA
* Apply **K-Means Clustering** to identify segments
* Use **PCA** for visualization
* Suggest **business strategies** based on clusters

---

## 📂 Dataset

* **Name:** Mall Customers Dataset
* **Features:**

  * CustomerID
  * Gender
  * Age
  * Annual Income (k$)
  * Spending Score (1-100)

---

## 🔍 Exploratory Data Analysis (EDA)

* Checked for missing values and data types
* Visualized relationships between features
* Focused on:

  * Annual Income
  * Spending Score
* Observed natural grouping patterns in data

---

## ⚙️ Data Preprocessing

* Selected relevant features:

  * `Annual Income (k$)`
  * `Spending Score (1-100)`
* Applied **StandardScaler** for normalization

---

## 📉 Finding Optimal Clusters

* Used **Elbow Method**
* Optimal number of clusters found: **5**

---

## 🤖 Model: K-Means Clustering

* Applied K-Means with `k = 5`
* Assigned cluster labels to each customer

---

## 📊 Dimensionality Reduction

* Applied **PCA (Principal Component Analysis)**
* Reduced data to 2D for visualization
* Clearly visualized cluster separation

---

## 📌 Results (Customer Segments)

| Cluster   | Description                 |
| --------- | --------------------------- |
| Cluster 0 | High Income – High Spending |
| Cluster 1 | High Income – Low Spending  |
| Cluster 2 | Low Income – High Spending  |
| Cluster 3 | Low Income – Low Spending   |
| Cluster 4 | Average Customers           |

---

## 💡 Marketing Strategies

* **High Income – High Spending**
  → Target with premium products, VIP access, loyalty programs

* **High Income – Low Spending**
  → Use personalized marketing and exclusive offers to increase engagement

* **Low Income – High Spending**
  → Offer discounts and deals to retain them

* **Low Income – Low Spending**
  → Focus on budget-friendly products and bundles

* **Average Customers**
  → Provide recommendations and improve engagement

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

## 🚀 How to Run

1. Install required libraries:

```
pip install pandas numpy matplotlib seaborn scikit-learn
```

2. Run the notebook or script:

```
jupyter notebook
```

3. Execute all cells step by step

---

## 🎥 Project Demo

A short video explanation is also included explaining:

* EDA
* Clustering process
* Final insights

---

## ✅ Conclusion

Customer segmentation helps businesses:

* Understand customer behavior
* Improve targeting
* Increase sales through personalized strategies

This project demonstrates how **data science can directly impact business decisions**.

---

## 📌 Author

**Nofil Muhammad Irfan**
Aspiring AI & Data Science Enthusiast
