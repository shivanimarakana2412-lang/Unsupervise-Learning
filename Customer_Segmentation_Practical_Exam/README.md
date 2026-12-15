# 🛍️ Customer Segmentation Using Unsupervised Learning

<p align="center">   <b>RFM Analysis | Machine Learning | Customer Analytics</b> </p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.14-blue?logo=python" />
  <img src="https://img.shields.io/badge/Scikit--Learn-1.9.1-F7931E?logo=scikitlearn" />
  <img src="https://img.shields.io/badge/Project-Customer%20Segmentation-red" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
</p>

------
## 🎥 Project Explanation Video

Want to understand how this project works?

[![Project Explanation Video](https://img.shields.io/badge/▶%20Watch%20Project%20Video-video-red?style=for-the-badge&logo=video)](https://drive.google.com/file/d/1rAOwtwvo2IPdS8_GUmHSMw7g4ilOoJWX/view?usp=sharing)
---

## 📌 Project Overview

Customer Segmentation is an unsupervised machine learning project that groups customers based on their purchasing behaviour using **RFM Analysis**.

The project uses the Online Retail dataset to identify valuable customer groups and understand their shopping patterns.

Three clustering algorithms are implemented and evaluated:

- K-Means Clustering
- Agglomerative Clustering
- DBSCAN

Based on clustering evaluation and stability, K-Means is selected as the recommended model.

## 🎯 Project Objectives

- Understand customer purchasing behaviour using RFM analysis.
- Perform data cleaning and preprocessing.
- Handle outliers and skewed distributions.
- Apply feature scaling.
- Implement and compare clustering algorithms.
- Identify meaningful customer segments.
- Develop a reusable customer segment prediction function.
- Generate actionable marketing recommendations.

## 📂 Dataset Information

**Dataset:** Online Retail

**Source:** [UCI Machine Learning Repository – Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)

The dataset contains transactional records from a UK-based online retail business.

| Dataset Information | Details                           |
| ------------------- | --------------------------------- |
| Original Records    | 1,067,371                         |
| Cleaned Records     | 725,250                           |
| Unique Customers    | 5,350                             |
| Country Filter      | United Kingdom                    |
| Target Type         | No target – Unsupervised Learning |

### RFM Features

| Feature   | Meaning                              |
| --------- | ------------------------------------ |
| Recency   | How recently a customer purchased.   |
| Frequency | How frequently a customer purchased. |
| Monetary  | How much a customer spent.           |

## ⚙️ Project Workflow

```text
Raw Dataset
     |
     ▼
Data Cleaning & Preprocessing
     |
     ▼
RFM Feature Engineering
     |
     ▼
Outlier Treatment
     |
     ▼
Log Transformation
     |
     ▼
Feature Scaling
     |
     ▼
Clustering Algorithms
     |
     ├── K-Means
     ├── Agglomerative
     └── DBSCAN
     |
     ▼
Model Evaluation & Comparison
     |
     ▼
Customer Segmentation
     |
     ▼
New Customer Prediction
     |
     ▼
Business Recommendations
```

## 🧠 Algorithms Implemented

### 1. K-Means Clustering

Partitions customers into four clusters based on their RFM characteristics.

### 2. Agglomerative Clustering

Uses hierarchical clustering with different linkage methods to identify customer groups.

### 3. DBSCAN

Identifies density-based customer groups and detects unusual customers as noise points.

## 📊 Model Performance Comparison

| Algorithm     | Clusters | Silhouette Score | Davies-Bouldin |
| ------------- | -------: | ---------------: | -------------: |
| K-Means       |        4 |       **0.3735** |         0.9054 |
| Agglomerative |        4 |           0.3708 |     **0.8786** |
| DBSCAN        |        2 |           0.3335 |         1.0272 |

\<sub>DBSCAN metrics were calculated after excluding noise points.\</sub>

### 🏆 Final Model: K-Means

K-Means achieved the highest Silhouette Score and the best overall ranking across the evaluation metrics.

It also achieved consistent Silhouette Scores across five different random states:

**Mean Score: 0.3735 ± 0.0000**

## 👥 Customer Segments

Four customer personas were identified using K-Means:

| Cluster | Customer Persona         | Description                                                   |
| ------: | ------------------------ | ------------------------------------------------------------- |
|       0 | 🏆 Champions             | Recent, frequent, and high-spending customers.                |
|       3 | 💎 Loyal Customers       | Customers with fairly recent purchases and moderate spending. |
|       2 | 💤 Hibernating Customers | Customers who have not purchased for a long time.             |
|       1 | ⚠️ At-Risk Customers     | Customers with low purchase frequency and spending.           |

## 💡 Business Recommendations

| Segment               | Marketing Strategy                                         |
| --------------------- | ---------------------------------------------------------- |
| Champions             | Exclusive loyalty programmes and early access to products. |
| Loyal Customers       | Reward points and personalized recommendations.            |
| Hibernating Customers | Limited-time comeback discounts.                           |
| At-Risk Customers     | Personalized offers to encourage repeat purchases.         |

## 🔮 New Customer Prediction

A reusable `predict_segment()` function was developed to predict the customer segment from new RFM values.

**Example:**

```python
cluster, persona = predict_segment(
    recency=25,
    frequency=20,
    monetary=6000
)

print("Cluster:", cluster)
print("Persona:", persona)
```

**Expected Result:**

```text
Cluster: 0
Persona: Champions
```

The saved scaler and trained K-Means model are used for future predictions.

## 🛠️ Technologies & Libraries

| Technology       | Purpose                   |
| ---------------- | ------------------------- |
| Python           | Programming Language      |
| Pandas           | Data Manipulation         |
| NumPy            | Numerical Operations      |
| Matplotlib       | Data Visualization        |
| Seaborn          | Statistical Visualization |
| Scikit-learn     | Machine Learning          |
| SciPy            | Hierarchical Clustering   |
| Plotly           | Interactive Visualization |
| Joblib           | Model Serialization       |
| Jupyter Notebook | Development Environment   |

## 📁 Repository Structure

```text
customer-segmentation-unsupervised-learning/

```text
Customer_Segmentation_Practical_Exam/
│
├── Dataset/
│   └── Dataset/online_retail_II.xlsx
│
├── Models/
│   ├── Models/customer_segmentation_model.pkl
│   └── Models/rfm_scaler.pkl
│
├── Notebook/
│   └── Notebook/CustomerSegmentation_UnsupervisedLearning.ipynb
│
├── requirements.txt
├── README.md
└──summary_report.md
```

## 🚀 Installation & Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/customer-segmentation-unsupervised-learning.git
```

### Step 2: Open Project Folder

```bash
cd customer-segmentation-unsupervised-learning
```


Open `CustomerSegmentation_UnsupervisedLearning.ipynb` and run the notebook cells.

**Note:** Download the Online Retail dataset from the UCI link above and place it in the location expected by the notebook. The saved `.pkl` files can be loaded for prediction without retraining, provided compatible library versions are used.

## 📦 Saved Model Files

| File                              | Description                      |
| --------------------------------- | -------------------------------- |
| `rfm_scaler.pkl`                  | Saved StandardScaler             |
| `customer_segmentation_model.pkl` | Trained K-Means clustering model |

## 🔮 Future Improvements

- Include customer demographic information.
- Analyse product category preferences.
- Incorporate customer browsing behaviour.
- Use purchase channel and discount information.
- Build an interactive customer segmentation dashboard.
- Develop more advanced customer recommendation strategies.

## 📌 Key Learnings

- Practical implementation of RFM analysis.
- Data preprocessing and feature engineering.
- Outlier handling and log transformation.
- Feature scaling techniques.
- K-Means, Agglomerative, and DBSCAN clustering.
- Clustering evaluation and stability analysis.
- Model saving and new customer prediction.
- Converting machine learning results into business recommendations.

## 👩‍💻 Author

**Shivani Marakana**

Aspiring Data Analyst | Machine Learning Enthusiast

---

<p align="center">
&#x20; <b>⭐ If you find this project useful, consider giving it a star!</b>
</p>
