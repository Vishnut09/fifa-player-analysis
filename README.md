#  FIFA Player Data Analysis Project
#  Project Overview

This project focuses on performing an end-to-end data analysis and unsupervised machine learning study on the FIFA 20 player dataset. The objective is to extract meaningful insights about player performance, demographics, and market value, and to cluster football players into skill-based groups using multiple clustering algorithms.

The project combines data cleaning, exploratory data analysis (EDA), feature engineering, dimensionality reduction, clustering, model comparison, and evaluation — all implemented in a single Jupyter Notebook.

# Project Objectives

The primary goals of this project are:

Perform complete exploratory data analysis on FIFA player data.

Identify performance trends such as peak age and role-based wage differences.

Determine top football-producing countries.

Explore relationships between technical, physical, and mental attributes.

Apply multiple clustering algorithms to group players by skill profiles.

Compare clustering models using evaluation metrics.

Recommend the best model for production deployment.

# Dataset Description

The dataset contains detailed information about professional football players including:

Player demographics (age, nationality, position)

Performance ratings (overall, potential)

Technical skills (finishing, passing, dribbling, etc.)

Physical attributes (strength, stamina, acceleration, etc.)

Financial data (wage, market value)

The dataset required preprocessing due to:

Inconsistent financial formats (e.g., €50M, €200K)

Missing values

Mixed data types

High-dimensional correlated features

#  Data Preprocessing

The following preprocessing steps were performed:

Removed duplicate records

Converted financial columns into numeric values

Handled missing values using median imputation

Removed goalkeepers for clustering (different attribute distributions)

Standardized features using StandardScaler

Applied Principal Component Analysis (PCA) to reduce dimensionality

# 📈 Exploratory Data Analysis (EDA)

Key analyses performed:

🔹 Top 10 Countries Producing Players

Identified nations contributing the highest number of players.

🔹 Overall Rating vs Age

Analyzed performance trends across age groups and identified peak performance age.

🔹 Wage Comparison Among Offensive Roles

Compared median wages of Strikers (ST), Right Wingers (RW), and Left Wingers (LW).

🔹 Skill Distribution Analysis

Visualized distribution of key attributes like finishing, passing, pace, and defending.

# Clustering Models Applied

Multiple unsupervised learning algorithms were implemented and compared:

KMeans

Agglomerative Clustering

Gaussian Mixture Model (GMM)

DBSCAN

Evaluation Metrics Used:

Silhouette Score

Davies-Bouldin Index

Cluster size balance

Interpretability

# Model Comparison & Production Recommendation

After evaluating multiple clustering approaches:

KMeans achieved the best balance of performance, stability, and interpretability.

GMM performed competitively and is useful when soft cluster membership is required.

DBSCAN required extensive tuning and was sensitive to parameter selection.

Recommended Model for Production:

KMeans (with optimal k)

Reason:

High silhouette score

Balanced clusters

Easy scalability

Computational efficiency

Simple deployment (save scaler + PCA + centroids)

# Key Insights

Player performance generally peaks in the mid-to-late 20s.

Strikers tend to earn higher wages than wingers due to goal-scoring importance.

Certain countries consistently produce more professional-level players.

Clustering reveals clear player archetypes (attackers, playmakers, defenders, physical players).

# Challenges Faced
1. Inconsistent Financial Formats

Converted string-based currency values into numeric format.

2. Missing Data

Handled using robust median imputation.

3. High-Dimensional Feature Space

Applied PCA to reduce redundancy and improve clustering quality.

4. DBSCAN Sensitivity

Used k-distance heuristic and grid search to tune parameters.

5. Outliers

Extreme player profiles impacted centroid positioning.

# Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Jupyter Notebook

# 📁 Project Structure
FIFA-Player-Analysis/
│
├── fifa20.ipynb
├── clustering_models_summary.csv
├── model_comparison.md
├── challenges_report.md
├── README.md

🚀 How to Run the Project

Clone the repository

Install required libraries:

pip install pandas numpy matplotlib seaborn scikit-learn


Open fifa20.ipynb

Run all cells sequentially

# Future Improvements

Add multiple seasons for time-series performance tracking

Build a player similarity recommendation system

Deploy clustering model using Flask or FastAPI

Build an interactive dashboard (Power BI / Streamlit)

Include advanced player performance metrics
