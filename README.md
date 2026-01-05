# Spectral Clustering on KDDCup 99 Dataset

## 📌 Project Overview
This project explores the application of **Spectral Clustering**, an unsupervised machine learning technique, on the classic **KDDCup 99** network intrusion detection dataset. The goal is to evaluate the model's ability to group network traffic into "Normal" and "Attack" categories without prior labeling, comparing its performance against a **K-Means** baseline.

## 🚀 Key Features
- **Exploratory Data Analysis (EDA)**: Visualization of class distributions (Normal vs. Attack) and feature correlation.
- **Data Preprocessing Pipeline**:
    - **Categorical Encoding**: Transformation of protocol types, services, and flags using `LabelEncoder`.
    - **Feature Scaling**: Implementation of `StandardScaler` to ensure numerical stability for clustering.
    - **Dimensionality Reduction**: Application of **Principal Component Analysis (PCA)** to reduce the feature space while retaining 95% variance.
- **Optimized Clustering**: Hyperparameter tuning for the Spectral Clustering algorithm.
- **Performance Evaluation**: Comprehensive assessment using **Silhouette Score** and **Davies-Bouldin Index**.

## 📊 Dataset Detail
The project uses the `SA` subset (10% version) of the **KDDCup 99** dataset:
- **Total Samples**: 100,655
- **Features**: 41 (Network connection attributes)
- **Class Distribution**: ~96.6% Normal traffic vs. ~3.4% Attack traffic.
- **Complexity Management**: Due to the $O(n^3)$ computational complexity of Spectral Clustering, the model uses a representative sub-sampling strategy.

## 🛠️ Tech Stack & Requirements
- **Python 3.8+**
- **Libraries**: `scikit-learn`, `numpy`, `pandas`, `matplotlib`, `seaborn`

To install dependencies:
```bash
pip install numpy pandas matplotlib seaborn scikit-learn
