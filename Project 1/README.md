# 🛍️ Mall Customer Segmentation | Unsupervised Machine Learning

**Customer Analytics · Unsupervised Learning · Clustering**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?logo=scikitlearn)
![Project](https://img.shields.io/badge/Project-Customer%20Segmentation-red)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 📌 Project Overview

Customer segmentation is an important application of data analytics in the retail industry. It helps businesses understand customer purchasing behaviour, identify different customer groups, and develop targeted marketing strategies.

This project focuses on **Mall Customer Segmentation** using Unsupervised Machine Learning techniques.

The main objective is to identify meaningful customer segments based on their annual income and spending behaviour by implementing and comparing three clustering algorithms:

- K-Means Clustering
- Agglomerative Hierarchical Clustering
- DBSCAN (Density-Based Spatial Clustering of Applications with Noise)

The project also includes Exploratory Data Analysis (EDA), feature preprocessing, cluster evaluation, visualization, and business recommendations.

## 🎯 Project Objectives

- Explore and understand customer demographic and spending data.
- Perform data cleaning and preprocessing.
- Apply Label Encoding and feature scaling.
- Identify customer groups using multiple clustering algorithms.
- Determine the optimal number of clusters using the Elbow Method and Silhouette Score.
- Evaluate and compare clustering performance.
- Translate clustering results into actionable business insights.

## 📂 Dataset Information

**Dataset:** Mall Customer Segmentation Dataset

**Source:** Kaggle

**Dataset Link:** [Mall Customer Segmentation Dataset](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

| Property                | Details                     |
| ----------------------- | --------------------------- |
| Total Records           | 200                         |
| Total Original Features | 5                           |
| Domain                  | Retail / Customer Analytics |
| Data Type               | Structured Data             |
| Missing Values          | None                        |
| Duplicate Records       | None                        |

### Dataset Features

| Feature                | Description                                 |
| ---------------------- | ------------------------------------------- |
| CustomerID             | Unique customer identifier                  |
| Gender                 | Customer gender                             |
| Age                    | Customer age                                |
| Annual Income (k$)     | Estimated annual income in thousands of USD |
| Spending Score (1-100) | Mall-assigned customer spending score       |

## 🛠️ Technologies & Libraries

| Technology   | Purpose                                |
| ------------ | -------------------------------------- |
| Python       | Programming language                   |
| Pandas       | Data manipulation and analysis         |
| NumPy        | Numerical operations                   |
| Matplotlib   | Data visualization                     |
| Seaborn      | Statistical visualization              |
| Scikit-learn | Machine Learning algorithms            |
| SciPy        | Hierarchical clustering and dendrogram |

## 🔍 Project Workflow

### 1. Data Loading & Understanding

- Loaded the Mall Customer dataset using Pandas.
- Inspected dataset structure using `head()`, `info()`, and `describe()`.
- Checked missing values and duplicate records.
- Studied feature distributions and statistical summaries.

### 2. Data Preprocessing

The following preprocessing steps were performed:

- Dropped `CustomerID` because it is only an identifier.
- Renamed columns:
  - `Annual Income (k$)` → `Annual_Income`
  - `Spending Score (1-100)` → `Spending_Score`
- Converted Gender into numerical values using Label Encoding.
- Applied StandardScaler to:
  - Age
  - Annual_Income
  - Spending_Score
- Kept Gender unscaled.
- Selected `Annual_Income` and `Spending_Score` for the primary two-dimensional clustering analysis.

### 3. Exploratory Data Analysis (EDA)

EDA was performed to understand customer characteristics and relationships between features.

Visualizations included:

- Histograms with KDE curves
- Pairplot
- Feature correlation heatmap

Key observations:

- Customer ages vary across a broad range.
- Annual income and spending score show distinct customer group patterns.
- Age and spending score show a negative correlation.
- Income and spending score have very weak linear correlation overall, making clustering useful for discovering groups beyond a simple linear relationship.

## 🤖 Clustering Algorithms

### 1. K-Means Clustering

K-Means is a centroid-based clustering algorithm that divides data into a predefined number of clusters.

**Implementation:**

- Used the Elbow Method to examine inertia for K = 1 to 10.
- Used Silhouette Score for K = 2 to 10.
- Selected K = 5 based on the highest silhouette score.
- Trained the final K-Means model with `random_state=42` and `n_init=10`.
- Visualized clusters and converted centroids back to the original feature scale.

**Evaluation:**

| Metric           |   Result |
| ---------------- | -------: |
| Optimal K        |        5 |
| Silhouette Score | 0.554657 |

### 2. Agglomerative Hierarchical Clustering

Agglomerative Clustering is a bottom-up hierarchical clustering technique. It starts with individual observations and progressively merges similar groups.

**Implementation:**

- Applied Ward linkage.
- Created a dendrogram to study hierarchical relationships.
- Selected a dendrogram cut and fitted the final model with 3 clusters.
- Visualized and profiled the resulting customer groups.

**Evaluation:**

| Metric             |   Result |
| ------------------ | -------: |
| Number of Clusters |        3 |
| Silhouette Score   | 0.461048 |

### 3. DBSCAN Clustering

DBSCAN is a density-based clustering algorithm that identifies dense regions and detects outliers as noise.

**Implementation:**

- Used a 4-Nearest Neighbour distance plot to estimate epsilon.
- Tested different combinations of `eps` and `min_samples`.
- Selected `eps=0.4` and `min_samples=4` as a practical balance between cluster formation and noise.
- Identified noise points using cluster label `-1`.

**Evaluation:**

| Metric             |   Result |
| ------------------ | -------: |
| Epsilon            |      0.4 |
| Min Samples        |        4 |
| Number of Clusters |        3 |
| Noise Points       |       14 |
| Silhouette Score   | 0.457570 |

*DBSCAN silhouette score is calculated after excluding noise points.*

## 📊 Model Comparison

The three clustering algorithms were compared using their number of clusters and Silhouette Scores.

| Algorithm    | Clusters | Silhouette Score |
| ------------ | -------: | ---------------: |
| K-Means      |        5 |         0.554657 |
| Hierarchical |        3 |         0.461048 |
| DBSCAN       |        3 |         0.457570 |

### Performance Interpretation

- K-Means achieved the highest Silhouette Score among the three evaluated models.
- Hierarchical Clustering provided a useful view of customer relationships through the dendrogram.
- DBSCAN identified density-based groups and marked 14 observations as noise.
- K-Means provided the strongest overall separation according to the evaluated Silhouette Scores.

**Final Model Recommendation: K-Means Clustering**

K-Means was selected as the preferred approach for this dataset because it provided the highest Silhouette Score and five interpretable customer segments.

## 💡 Business Insights & Customer Segments

The K-Means model identified five customer segments.

| Cluster   | Customer Segment                 | Business Strategy                                |
| --------- | -------------------------------- | ------------------------------------------------ |
| Cluster 0 | Middle Income, Moderate Spenders | Seasonal discounts and special offers            |
| Cluster 1 | High Income, High Spenders       | Premium membership and loyalty rewards           |
| Cluster 2 | Low Income, High Spenders        | Budget deals and combo offers                    |
| Cluster 3 | High Income, Low Spenders        | Personalized promotions and engagement campaigns |
| Cluster 4 | Low Income, Low Spenders         | Affordable products and value promotions         |

### Business Recommendations

1. **Premium Customer Retention:** Provide exclusive rewards and personalized services to high-income, high-spending customers.
2. **Customer Engagement:** Encourage high-income, low-spending customers through targeted promotions.
3. **Budget-Friendly Marketing:** Offer affordable product combinations to low-income customers.
4. **Loyalty Programs:** Build long-term relationships through reward points and membership benefits.
5. **Targeted Campaigns:** Use customer segments to improve marketing efficiency and customer engagement.

## 📈 Visualizations

The project includes:

- Customer feature distributions
- Pairwise feature relationships
- Correlation heatmap
- K-Means Elbow Method
- K-Means Silhouette Score
- K-Means cluster visualization with centroids
- Hierarchical dendrogram
- Hierarchical cluster visualization
- DBSCAN 4-NN distance plot
- DBSCAN cluster visualization with noise points
- Three-algorithm comparison visualization

## 📁 Project Structure

```text
Mall-Customer-Segmentation/
│
├── Dataset/
│   └── Mall_Customers.csv
│
├── Notebook/
│   └──Mall_Customer.ipynb
│   └── Mall_Customer.html
│
├── requirements.txt
└── README.md
```

*Adjust the folder and notebook names in this structure if your final GitHub repository uses different names.*

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Navigate to the Project Directory

```bash
cd Mall-Customer-Segmentation
```

### 3. Install Required Libraries

```bash
py -m pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
py -m pip install notebook
py -m notebook
```

Open `Mall_Customer.ipynb` and run the notebook cells sequentially.

## 📦 Requirements

The project dependencies are listed in `requirements.txt`.

```text
pandas==3.0.3
numpy==2.4.6
matplotlib==3.10.9
seaborn==0.13.2
scikit-learn==1.9.1
scipy==1.17.1
```

## 🚀 Key Learnings

Through this project, I gained practical experience in:

- Understanding Unsupervised Machine Learning.
- Performing Exploratory Data Analysis.
- Data preprocessing and feature scaling.
- Applying K-Means, Hierarchical, and DBSCAN algorithms.
- Selecting clustering parameters.
- Evaluating clustering quality using Silhouette Score.
- Visualizing and interpreting customer segments.
- Converting machine learning results into business recommendations.

## 🔮 Future Improvements

- Experiment with additional clustering algorithms such as Gaussian Mixture Models.
- Explore alternative feature combinations.
- Evaluate clustering stability on different datasets.
- Develop an interactive customer segmentation dashboard.
- Apply customer segmentation to larger real-world retail datasets.

## 👩‍💻 Author

**Shivani Marakana**

BCA Student | AI & Machine Learning | Data Science Enthusiast

Interested in Machine Learning, Data Analytics, and solving real-world business problems through data.

---

\<p align="center">
&#x20; \<b>Built with Python & Unsupervised Machine Learning\</b>\<br>
&#x20; \<i>Turning Customer Data into Meaningful Business Insights.\</i>
\</p>
