# ML Workflow Assignment

## Task 1 — Label and Data Leakage Identification

* **Label:**
  `repeat_purchase_flag`
  **Justification:** This is the target variable we are trying to predict, indicating whether a customer makes a repeat purchase within 30 days.

* **Data Leakage Column:**
  `discount_used_on_repeat_order`
  **Justification:** This column contains information about the repeat purchase event itself, which would not be available at prediction time and would leak future information into the model.

---

## Task 2 — Missing Steps in the ML Workflow

### Step 1: Exploratory Data Analysis (EDA)

**Explanation:**
EDA helps in understanding the dataset, identifying patterns, detecting outliers, and checking relationships between variables. Without EDA, important insights and data quality issues may be missed, leading to poor model performance.

---

### Step 2: Data Preprocessing and Feature Engineering

**Explanation:**
Before training a model, data must be cleaned and prepared, including handling missing values, scaling features, and creating meaningful variables. Proper preprocessing ensures that the model learns from high-quality and relevant data.

---

## Summary

A well-structured ML workflow begins with understanding and preparing the data before applying complex models. Skipping foundational steps like EDA and preprocessing can lead to inaccurate predictions and unreliable results.
