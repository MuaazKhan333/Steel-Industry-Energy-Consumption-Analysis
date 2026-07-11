# Steel Industry Energy Consumption Prediction

**Week 2 Internship Task: Deep Exploratory Analysis, Feature Engineering & Baseline Modeling**

---

## Project Objective

This project demonstrates a complete machine learning workflow on the **Steel Industry Energy Consumption Dataset**. It includes deep EDA, feature engineering, and baseline regression modeling as per the task requirements.

**Dataset**: Real energy consumption data from a steel manufacturing plant (35,040 records, 15-minute intervals).

**Submission Date**: Saturday, 11 July 2026

---

## Project Structure

steel-energy-project/
├── data/
│ └── Steel_industry_data.xlsx
├── week2_eda.ipynb
├── week2_baseline_models.ipynb
├── README.md
└── requirements.txt

---

## Part 1: Deep Exploratory Analysis & Feature Engineering

### Key Steps Performed:

1. Loaded the dataset and examined its structure.
2. Converted `date` column to datetime format.
3. Extracted new features:
   - `hour` (hour of day)
   - `day_of_week_num`, `month`
   - `is_weekend` (binary)
4. Created `Power_Factor_Ratio = Leading_Current_Power_Factor / Lagging_Current_Power_Factor`
5. Created binary `High_Load` feature (Usage_kWh > 75th percentile)
6. Detected outliers in `Usage_kWh` using **IQR method** and visualized with boxplot.
7. Plotted **correlation heatmap** and identified top 3 features correlated with target.
8. Created grouped bar chart: Average energy consumption by `Load_Type`
9. Created line chart: Average energy usage by hour of day
10. Wrote detailed 250-word EDA Summary covering data quality, insights, and hypothesis.

---

## Part 2: Baseline Regression Modeling

### Key Steps Performed:

1. Loaded engineered dataset from Part 1.
2. Dropped `date` and target-leaking column (`High_Load`).
3. Applied **One-Hot Encoding** on categorical columns (`Load_Type`, `Day_of_week`, `WeekStatus`).
4. Performed 80/20 train-test split with `random_state=42`.
5. Trained 4 regression models:
   - Linear Regression
   - Ridge Regression
   - Decision Tree Regressor
   - Random Forest Regressor
6. Evaluated using **MAE, RMSE, R²** on test set.
7. Performed **5-fold cross-validation** and reported mean RMSE.
8. Created bar chart comparing test RMSE of all models.
9. Plotted **Predicted vs Actual** for the best model.
10. Documented Model Selection with justification.

**Best Model**: **Random Forest Regressor** (lowest RMSE, best generalization).

---

## Technologies Used

- Python 3.12
- pandas, numpy
- matplotlib, seaborn
- scikit-learn

---

## How to Run

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Launch Jupyter
jupyter notebook
```
