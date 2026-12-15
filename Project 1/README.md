# 🛍️ Mall Customer Segmentation | Unsupervised Machine Learning

**Customer Analytics · Unsupervised Learning · Clustering**
<p align="center">
  <img src="https://img.shields.io/badge/Python-3.14-blue?logo=python" />
  <img src="https://img.shields.io/badge/Scikit--Learn-1.9.1-F7931E?logo=scikitlearn" />
  <img src="https://img.shields.io/badge/Project-Customer%20Segmentation-red" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
</p>
------
## 🎥 Project Explanation Video

Want to understand how this project works?

[![Project Explanation Video](https://img.shields.io/badge/▶%20Watch%20Project%20Video-video-red?style=for-the-badge&logo=video)](https://drive.google.com/file/d/1Fl73veoVq5Gat89DumvM280vIdCtwGES/view?usp=sharing)
---

## 📌 Project Overview

Customer segmentation is an important application of data analytics in the retail industry. It helps businesses understand customer purchasing behaviour, identify different customer groups, and develop targeted marketing strategies.

This project focuses on **Mall Customer Segmentation** using Unsupervised Machine Learning techniques.

The main objective is to identify meaningful customer segments based on annual income and spending behaviour by implementing and comparing three clustering algorithms:

- K-Means Clustering
- Agglomerative Hierarchical Clustering
- DBSCAN (Density-Based Spatial Clustering of Applications with Noise)

The project includes Exploratory Data Analysis (EDA), data preprocessing, feature scaling, clustering, model evaluation, visualization, and business recommendations.

## 🎯 Project Objectives

- Explore customer demographic and spending data.
- Perform data cleaning and preprocessing.
- Apply Label Encoding and feature scaling.
- Identify customer groups using multiple clustering algorithms.
- Determine the optimal number of clusters using the Elbow Method and Silhouette Score.
- Evaluate clustering performance using multiple evaluation metrics.
- Compare the results of three clustering algorithms.
- Convert clustering results into actionable business insights.

## 📂 Dataset Information

**Dataset:** Mall Customer Segmentation Dataset

**Source:** Kaggle

**Dataset Link:** [Mall Customer Segmentation Dataset](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python)

| Property | Details |
|---|---|
| Total Records | 200 |
| Original Features | 5 |
| Domain | Retail / Customer Analytics |
| Data Type | Structured Data |
| Missing Values | None |
| Duplicate Records | None |

### Dataset Features

| Feature | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Estimated annual income in thousands of USD |
| Spending Score (1-100) | Mall-assigned customer spending score |

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning algorithms and evaluation |
| SciPy | Hierarchical clustering and dendrogram |

## 🔍 Project Workflow

### 1. Data Loading & Understanding

- Loaded the Mall Customer dataset using Pandas.
- Inspected the dataset using `head()`, `info()`, and `describe()`.
- Checked missing values and duplicate records.
- Examined feature distributions and statistical summaries.

### 2. Data Preprocessing

The following preprocessing steps were performed:

- Dropped `CustomerID` because it is only an identifier.
- Renamed columns:
  - `Annual Income (k$)` → `Annual_Income`
  - `Spending Score (1-100)` → `Spending_Score`
- Converted Gender into numerical values using Label Encoding.
  - Female = 0
  - Male = 1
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
- Income and spending score have a weak linear relationship overall, making clustering useful for identifying customer groups.

## 🤖 Clustering Algorithms

### 1. K-Means Clustering

K-Means is a centroid-based clustering algorithm that divides data into a predefined number of clusters.

**Implementation:**

- Used the Elbow Method to examine inertia for K = 1 to 10.
- Used Silhouette Score for K = 2 to 10.
- Selected K = 5 based on the highest Silhouette Score.
- Trained the final K-Means model with `random_state=42` and `n_init=10`.
- Visualized clusters and converted centroids back to the original feature scale.
- Generated cluster profiles using customer age, annual income, and spending score.

**Evaluation Results:**

| Metric | Result |
|---|---:|
| Optimal K | 5 |
| Silhouette Score | 0.5547 |
| Davies-Bouldin Index | 0.5722 |
| Calinski-Harabasz Index | 248.6493 |

### 2. Agglomerative Hierarchical Clustering

Agglomerative Clustering is a bottom-up hierarchical clustering technique. It starts with individual observations and progressively merges similar groups.

**Implementation:**

- Applied Ward linkage.
- Created a dendrogram to study hierarchical relationships.
- Selected a dendrogram cut and fitted the final model with 3 clusters.
- Visualized and profiled the resulting customer groups.

**Evaluation Results:**

| Metric | Result |
|---|---:|
| Number of Clusters | 3 |
| Silhouette Score | 0.4610 |
| Davies-Bouldin Index | 0.7073 |
| Calinski-Harabasz Index | 143.7796 |

### 3. DBSCAN Clustering

DBSCAN is a density-based clustering algorithm that identifies dense regions and detects outliers as noise.

**Implementation:**

- Used a 4-Nearest Neighbour distance plot to estimate epsilon.
- Tested different combinations of `eps` and `min_samples`.
- Selected `eps=0.4` and `min_samples=4` as a practical balance between cluster formation and noise.
- Identified noise points using cluster label `-1`.
- Visualized noise points using black `x` markers.

**Evaluation Results:**

| Metric | Result |
|---|---:|
| Epsilon | 0.4 |
| Min Samples | 4 |
| Number of Clusters | 3 |
| Noise Points | 14 |
| Silhouette Score | 0.4576 |
| Davies-Bouldin Index | 0.6546 |
| Calinski-Harabasz Index | 132.0363 |

*DBSCAN evaluation metrics are calculated after excluding noise points.*

## 📊 Model Comparison

All three clustering algorithms were evaluated using three performance metrics.

| Algorithm | Clusters | Silhouette Score | Davies-Bouldin Index | Calinski-Harabasz Index |
|---|---:|---:|---:|---:|
| K-Means | 5 | 0.5547 | 0.5722 | 248.6493 |
| Hierarchical | 3 | 0.4610 | 0.7073 | 143.7796 |
| DBSCAN | 3 | 0.4576 | 0.6546 | 132.0363 |

### Performance Interpretation

- **Silhouette Score:** Higher values indicate better-separated clusters.
- **Davies-Bouldin Index:** Lower values indicate better clustering quality.
- **Calinski-Harabasz Index:** Higher values indicate better-defined clusters.

K-Means achieved the highest Silhouette Score, lowest Davies-Bouldin Index, and highest Calinski-Harabasz Index.

**Final Model Recommendation: K-Means Clustering**

K-Means was selected as the preferred approach because it provided the strongest overall results across all three evaluation metrics and identified five interpretable customer segments.

## 💡 Business Insights & Customer Segments

The K-Means model identified five customer segments.

| Cluster | Customer Segment | Business Strategy |
|---|---|---|
| Cluster 0 | Middle Income, Moderate Spenders | Seasonal discounts and special offers |
| Cluster 1 | High Income, High Spenders | Premium membership and loyalty rewards |
| Cluster 2 | Low Income, High Spenders | Budget deals and combo offers |
| Cluster 3 | High Income, Low Spenders | Personalized promotions and engagement campaigns |
| Cluster 4 | Low Income, Low Spenders | Affordable products and value promotions |

### Customer Cluster Profiles

| Cluster | Average Age | Annual Income | Spending Score |
|---|---:|---:|---:|
| 0 | 42.72 | 55.30 | 49.52 |
| 1 | 32.69 | 86.54 | 82.13 |
| 2 | 25.27 | 25.73 | 79.36 |
| 3 | 41.11 | 88.20 | 17.11 |
| 4 | 45.22 | 26.30 | 20.91 |

### Business Recommendations

1. **Premium Customer Retention:** Provide exclusive rewards and personalized services to high-income, high-spending customers.
2. **Customer Engagement:** Encourage high-income, low-spending customers through targeted promotions.
3. **Budget-Friendly Marketing:** Offer affordable product combinations to low-income customers.
4. **Loyalty Programs:** Build long-term relationships through reward points and membership benefits.
5. **Targeted Campaigns:** Use customer segments to improve marketing efficiency and customer engagement.

## 📈 Visualizations

The project includes the following visualizations:

- Customer feature distributions using histograms and KDE
- Pairplot for feature relationships
- Correlation heatmap
- K-Means Elbow Method
- K-Means Silhouette Score
- K-Means cluster visualization with centroids
- Hierarchical dendrogram
- Hierarchical cluster visualization
- DBSCAN 4-NN distance plot
- DBSCAN cluster visualization with black noise markers
- Three-algorithm clustering comparison

### Selected Project Visualizations

**1. Exploratory Data Analysis**

![EDA Histograms](Outputs/EDA_Histograms.png)

![Pairplot](Outputs/Pairplot.png)

![Correlation Heatmap](Outputs/Heatmap.png)

**2. Clustering Results**

![K-Means Clustering](Outputs/KMeans.png)

![Hierarchical Clustering](Outputs/Hierarchical.png)

![DBSCAN Clustering](Outputs/DBSCAN.png)

**3. Algorithm Comparison**

![Clustering Algorithm Comparison](Outputs/Comparison.png)

## 📁 Project Structure

```text
Project 1/
│
├── Dataset/
│   └── Mall_Customers.csv
│
├── Notebook/
│   ├── Mall_Customer.ipynb
│   └── Mall_Customer.html
│
├── Outputs/
│   ├── Clustering_Comparison.png
│   ├── DBSCAN_Clustering.png
│   ├── EDA_Correlation_Heatmap.png
│   ├── EDA_Histograms.png
│   ├── Hierarchical.png
│   ├── KMeans_Clustering.png
│   └── Pairplot.png
│
├── requirements.txt
└── README.md
```

*Update the structure if your actual exported HTML file or other files are stored in different locations.*

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/shivanimarakana2412-lang/Unsupervise-Learning.git
```

### 2. Navigate to the Project Directory

```bash
cd "Unsupervise-Learning/Project 1"
```

### 3. Install Dependencies

```bash
py -m pip install -r requirements.txt
```

### 4. Run the Notebook

Open `Notebook/Mall_Customer.ipynb` in Jupyter Notebook or VS Code and execute the cells sequentially.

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
- Evaluating clustering quality using multiple metrics.
- Visualizing and interpreting customer segments.
- Understanding noise points in density-based clustering.
- Converting machine learning results into business recommendations.

## 🔮 Future Improvements

- Experiment with additional clustering algorithms such as Gaussian Mixture Models.
- Explore alternative feature combinations.
- Evaluate clustering stability on different datasets.
- Develop an interactive customer segmentation dashboard.
- Apply customer segmentation to larger real-world retail datasets.

## 🎥 Project Explanation Video

**Video Link:** Add your project explanation video link here after uploading it.

## 👩‍💻 Author

**Shivani Marakana**

BCA Student | AI & Machine Learning | Data Science Enthusiast

Interested in Machine Learning, Data Analytics, and solving real-world business problems through data.

---

<p align="center">
<b>Built with Python & Unsupervised Machine Learning</b><br>
<i>Turning Customer Data into Meaningful Business Insights.</i>
</p>