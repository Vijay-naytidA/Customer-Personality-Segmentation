# Customer Personality Segmentation using PCA & K-Means

This project aims to understand customer purchasing behavior and segment customers into meaningful groups using machine learning techniques. The analysis is performed on the Kaggle **Customer Personality Analysis** dataset, followed by visualization through interactive Tableau dashboards to support data-driven marketing decisions.

## 📘 Project Overview

Customer segmentation helps businesses understand different customer types, personalize marketing strategies, and optimize resource allocation. This project applies data preprocessing, dimensionality reduction, and clustering techniques to derive actionable insights from customer demographics and spending behavior.

## 🔧 Key Steps and Methodology

### 1. Data Preprocessing & Exploratory Data Analysis (EDA)
- Cleaned and prepared the raw Kaggle dataset for analysis.
- Handled missing values, standardized numerical features, and encoded categorical variables.
- Performed exploratory analysis to understand customer demographics, purchasing habits, and correlations between features.

### 2. Dimensionality Reduction using PCA
- Applied **Principal Component Analysis (PCA)** to reduce high-dimensional feature space.
- Retained components that preserved maximum variance.
- Enabled improved cluster separation and computational efficiency.

### 3. Customer Segmentation via K-Means
- Used the **Elbow Method** to determine the optimal number of clusters.
- Performed **K-Means clustering** on PCA-transformed data.
- Labeled clusters and analyzed their behavioral patterns and demographic profiles.

### 4. Post-Segmentation Visualization
- Designed interactive dashboards in Tableau to:
  - Visualize cluster-wise spending patterns  
  - Compare demographics across segments  
  - Explore shopping channels, product preferences, and campaign responses  
- Dashboards support marketing teams in identifying profitable segments and tailoring customer strategies.

## 📊 Tools & Technologies Used
- Python (NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn)
- Principal Component Analysis (PCA)
- K-Means Clustering
- Tableau for dashboards
- Jupyter Notebook for experimentation and visualization

## 🚀 Outcomes
- Identified distinct customer groups based on spending, demographics, and engagement levels.
- Generated insights to support targeted marketing and personalized communication.
- Delivered clear visual dashboards to assist stakeholders in decision-making.
