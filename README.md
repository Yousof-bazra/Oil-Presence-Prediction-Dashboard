عالی، حالا README حرفه‌ای را مرحله‌به‌مرحله می‌سازیم.

ابتدا متن فعلی را پاک کن و این بخش را قرار بده:

# 🛢 Oil Presence Prediction Dashboard

## Project Overview

This project presents an end-to-end Machine Learning workflow for predicting oil presence in reservoir samples using geological and geophysical attributes.

The project integrates:

- Data preprocessing with Python
- Machine Learning model development
- Model evaluation
- Interactive Power BI dashboard visualization

The objective is to assist reservoir engineers and geoscientists in identifying potential oil-bearing formations through data-driven analysis.

---

## Project Objectives

- Predict oil presence using supervised machine learning.
- Compare Random Forest and XGBoost performance.
- Analyze feature importance.
- Build an interactive Power BI dashboard for exploration insights.

---

## Dataset

The dataset contains **5,000 reservoir samples** with the following variables:

| Feature | Description |
|---------|-------------|
| Seismic Score | Seismic interpretation score |
| Porosity | Reservoir porosity (%) |
| Permeability | Rock permeability (mD) |
| Estimated Reservoir Depth | Reservoir depth (m) |
| Rock Type | Limestone, Sandstone, Shale |
| Oil Status | Target variable (Oil / No Oil) |
---

# Machine Learning Models

Two classification algorithms were implemented and compared:

### Random Forest

- Ensemble learning method
- Robust against overfitting
- Provides feature importance analysis

### XGBoost

- Gradient Boosting algorithm
- High predictive performance
- Efficient handling of structured data

---

# Model Performance

| Model | Accuracy | Precision | Recall | F1 Score |
|--------|---------:|----------:|--------:|---------:|
| Random Forest | 90.90% | 91.03% | 73.02% | 81.04% |
| XGBoost | 90.90% | 91.89% | 73.38% | 81.60% |

### Key Findings

- Both models achieved approximately **91% accuracy**.
- **XGBoost** slightly outperformed Random Forest in Precision, Recall, and F1-score.
- Random Forest relied more heavily on **Seismic Score**.
- XGBoost assigned greater importance to **Rock Type**.

---
# Interactive Dashboard

The project includes a five-page interactive Power BI dashboard.

## Dashboard Pages

### 1. Executive Summary

Displays:

- Total Samples
- Oil Presence Rate
- Average Porosity
- Average Permeability
- Average Reservoir Depth
- Average Seismic Score
- Oil Presence Rate by Rock Type

![Executive Summary](page1.png)

---

### 2. Prediction Overview

Displays:

- Average Reservoir Properties
- Predicted Oil Distribution
- Average Seismic Score by Predicted Class
- Rock Type Filter

![Prediction Overview](page2.png)

---

### 3. Reservoir Relationship Analysis

Scatter plots illustrating relationships among:

- Seismic Score vs Permeability
- Seismic Score vs Porosity
- Reservoir Depth vs Porosity
- Reservoir Depth vs Permeability

![Relationship Analysis](page3.png)

---

### 4. Data Exploration

Exploratory analysis including:

- Porosity Distribution
- Permeability Distribution
- Rock Type Distribution
- Oil Status Distribution

![Data Exploration](page4.png)

---

### 5. Machine Learning Performance Comparison

Comparison between Random Forest and XGBoost:

- Accuracy
- Precision
- Recall
- F1 Score
- Feature Importance

![Machine Learning Performance](page5.png)

---
# Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Power BI

---

# Repository Structure

```
Oil-Presence-Prediction-Dashboard/
│
├── Oil_Presence_Dashboard.pbix
├── Oil_Presence_Dashboard.pdf
├── reservoir_data.xlsx
├── metrics_rf.xlsx
├── metrics_xgb.xlsx
├── feature_importance_rf.xlsx
├── feature_importance_xgb.xlsx
├── page1.png
├── page2.png
├── page3.png
├── page4.png
├── page5.png
└── README.md
```

---

# Future Improvements

- Hyperparameter optimization
- Additional ML algorithms
- SHAP explainability
- Power BI deployment to Power BI Service
- Real-time prediction dashboard

---

# Author

**Yousef Bazra**

Machine Learning • Data Science • Power BI

---

⭐ If you found this project useful, consider giving the repository a **Star**.
