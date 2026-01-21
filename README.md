# Human Activity Recognition: Unsupervised Learning Analysis

## Project Overview
This project explores **unsupervised learning techniques** to analyze human physical activities based on smartphone sensor data. Using the **UCI Human Activity Recognition (HAR)** dataset, the goal is to determine whether mathematical patterns in sensor readings can automatically group similar activities without prior knowledge of the labels.

The core challenge involves working with high-dimensional data (561 features) and effectively reducing it to visualize and cluster distinct motion patterns.

## Dataset
**Dataset:** [Human Activity Recognition Using Smartphones (UCI)](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones)
* **Source:** Accelerometer and gyroscope readings from Samsung Galaxy S II
* **Dimensions:** 10,299 samples, 561 attributes (time and frequency domain variables)
* **Activities:** Walking, Walking Upstairs, Walking Downstairs, Sitting, Standing, Laying

## Notebook Structure

The analysis follows a structured 10-section pipeline:

| Section | Description |
|---------|-------------|
| **1. Project Overview** | Goals and objectives |
| **2. Imports** | Required libraries |
| **3. Data Load** | Loading UCI HAR dataset |
| **4. EDA** | Exploratory Data Analysis |
| **5. Data Cleaning** | Preprocessing and scaling |
| **6. Dimensionality Reduction** | PCA and t-SNE visualization |
| **7. Clustering Analysis** | K-Means with k=2 and k=6 |
| **8. Model Evaluation** | ARI, NMI, Silhouette, Purity metrics |
| **9. DBSCAN Comparison** | Alternative density-based clustering |
| **10. Final Conclusions** | Summary and insights |

## Methodology

### Dimensionality Reduction
* **PCA Variance Analysis:** Only **65 components** (out of 561) retain 90% of variance
* **PCA 2D Visualization:** Shows macro-separation between static and dynamic activities
* **t-SNE 2D Visualization:** Reveals clearer cluster boundaries (non-linear)

### Clustering Algorithms
* **K-Means (k=2):** Binary clustering for Static vs Dynamic separation
* **K-Means (k=6):** Full clustering for all 6 activities
* **DBSCAN:** Density-based clustering with automatic cluster discovery and noise detection

### Evaluation Metrics
* **Adjusted Rand Index (ARI):** Cluster-to-label agreement
* **Normalized Mutual Information (NMI):** Mutual dependence measure
* **Silhouette Score:** Internal cluster quality
* **Cluster Purity:** Per-cluster dominant activity analysis
* **Confusion Matrix:** Visual cluster assignment comparison

## Key Results

### Algorithm Comparison

| Metric | K-Means (k=2) | K-Means (k=6) | DBSCAN |
|--------|---------------|---------------|--------|
| Purpose | Static vs Dynamic | All 6 Activities | Auto-discovery |
| Cluster Count | 2 | 6 | Automatic |
| Noise Detection | No | No | Yes |
| Static/Dynamic | Excellent | Good | Good |
| All Activities | N/A | 5 of 6 separated | Parameter-dependent |

### Key Findings

| Finding | Status |
|---------|--------|
| Distinguish static from dynamic activities | Excellent accuracy |
| Identify all 6 activities | 5 of 6 well-separated |
| SITTING vs STANDING separation | Overlapping (data limitation) |
| t-SNE vs PCA for visualization | t-SNE superior |
| K-Means vs DBSCAN | K-Means more consistent |

### DBSCAN Insights
* Automatically identified outlier/ambiguous samples
* Confirmed density-based cluster structure
* SITTING/STANDING confusion persists (confirms data limitation)
* Useful for identifying boundary cases between activities

## Project Structure
```
Project2-HAR-Unsupervised-Analysis/
├── main.ipynb              # Complete analysis notebook (10 sections)
├── README.md               # Project documentation
└── UCI HAR Dataset/        # Original dataset files
    ├── train/              # Training data
    ├── test/               # Test data
    ├── features.txt        # Feature names (561 features)
    └── activity_labels.txt # Activity mapping (6 activities)
```

## Technologies Used
* **Python 3.x**
* **pandas** - Data manipulation
* **numpy** - Numerical computations
* **matplotlib / seaborn** - Data visualization
* **scikit-learn**:
  * `StandardScaler` - Feature scaling
  * `PCA` - Principal Component Analysis
  * `TSNE` - t-Distributed Stochastic Neighbor Embedding
  * `KMeans` - K-Means clustering
  * `DBSCAN` - Density-based clustering
  * Metrics: `adjusted_rand_score`, `normalized_mutual_info_score`, `silhouette_score`

## Future Work
1. **Hierarchical Clustering:** Add agglomerative clustering with dendrogram analysis
2. **Feature Engineering:** Create features to distinguish Sitting from Standing
3. **Semi-Supervised Learning:** Use small labeled samples for improved assignment
4. **Ensemble Methods:** Combine multiple clustering algorithms
5. **Different Sensor Placement:** Explore wrist/chest sensor data

---
**Author:** Jakub Błaszczyk
