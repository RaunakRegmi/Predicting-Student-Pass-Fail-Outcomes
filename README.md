# 🎓 Student Performance Prediction Using Logistic Regression

A machine learning project that explores factors affecting student academic performance and predicts whether a student will pass or fail using Logistic Regression.

## 📖 Overview

This project analyzes the Student Performance Dataset from the UCI Machine Learning Repository. The objective is to:

- Identify factors associated with student success.
- Perform descriptive statistical analysis.
- Visualize relationships between important variables.
- Build a machine learning model to predict whether a student passes or fails.

The project combines educational data mining techniques with predictive analytics to understand student outcomes and demonstrate an early-warning prediction system.

---

## 📊 Dataset

Dataset: Student Performance Dataset (Portuguese Schools)

- 649 student records
- 33 attributes
- Demographic, educational, family, and social features
- Final grade (G3) used to determine pass/fail status

Pass Criteria:

```python
passed = 1 if G3 >= 10 else 0
```

### Key Features

| Feature | Description |
|----------|-------------|
| age | Student age |
| studytime | Weekly study time |
| failures | Number of previous failures |
| absences | Number of absences |
| Medu | Mother's education |
| Fedu | Father's education |
| higher | Intention to pursue higher education |
| Dalc | Workday alcohol consumption |
| Walc | Weekend alcohol consumption |

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn

---

## 📈 Exploratory Data Analysis

The project includes:

### Descriptive Statistics

- Mean
- Median
- Standard Deviation
- Min / Max values

### Visualizations

- Class Distribution
- Histograms
- Correlation Heatmap
- Scatter Plots
- Boxplots
- Bar Charts

### Key Findings

✅ More study time generally leads to better grades.

✅ Previous failures have the strongest negative relationship with performance.

✅ Parents' education positively correlates with student success.

✅ Students planning to pursue higher education achieve significantly higher pass rates.

✅ Alcohol consumption shows a negative relationship with grades.

---

## 🤖 Machine Learning Model

### Algorithm

Logistic Regression

### Data Preparation

- Removed G1, G2, and G3 from predictors
- One-Hot Encoding for categorical variables
- Standard Scaling
- 75/25 Train-Test Split

### Evaluation

| Metric | Result |
|----------|----------|
| Accuracy | 87.7% |

### Important Observation

Although the model achieved nearly 88% accuracy, it struggled to correctly identify failing students because the dataset is highly imbalanced.

This demonstrates why accuracy alone should not be used as the sole evaluation metric.

---

## 📉 Results

### Most Positive Factors

- Study Time
- Mother's Education
- Father's Education
- Desire for Higher Education

### Most Negative Factors

- Previous Failures
- Alcohol Consumption
- Absences

---

## 🚀 Future Improvements

- Address class imbalance using SMOTE or class weighting.
- Experiment with Random Forests and XGBoost.
- Use precision, recall, and F1-score for deeper evaluation.
- Build a web dashboard for educators.
- Develop an early-warning intervention system.

---

## 📷 Sample Visualizations

### Correlation Heatmap

Shows relationships between numeric variables and final grades.

### Confusion Matrix

Demonstrates model performance and highlights challenges with class imbalance.

---

## 📚 References

- Cortez & Silva (2008)
- UCI Machine Learning Repository
- James et al. – Introduction to Statistical Learning
- Romero & Ventura – Educational Data Mining

---

## 👨‍💻 Author

**Raunak Regmi**

Computer Science Student | Machine Learning Enthusiast


---

## ⭐ Project Goal

The goal of this project is not only to predict student outcomes but also to demonstrate how educational data can be used to identify at-risk students early and support better learning interventions.
