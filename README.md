# Diabetes Prediction Model

## Objective
Build a diagnostic machine learning model to predict whether a patient has diabetes based on specific clinical measurements.

## Dataset
- **File:** `diabetes_2.csv`
- **Focus:** Advanced data preprocessing, feature scaling, and handling hidden missing values.

---

## Key Challenges & Solutions

### Unmasking Hidden Missing Values
- The raw dataset appeared to have **zero missing values** when using traditional programmatic checks (`.isnull()`).
- However, clinical attributes like **Glucose**, **BloodPressure**, **SkinThickness**, **Insulin**, and **BMI** contained values of `0`, which is **biologically impossible** for a living patient.
- These zeros were successfully unmasked and converted to `NaN` placeholders.

### Smart Imputation
- Instead of using a simple global mean or median—which would blunt the model's predictive signals—missing values were imputed using the **column median grouped by the `Outcome` variable**.
- This preserved the distinct physiological baselines between diabetic and non-diabetic patient profiles.

### Model Implementation
- Features were standardized using **standard scaling** to ensure uniform variance.
- A classification model was trained to achieve optimal diagnostic accuracy.

---

## Tech Stack & Libraries Used

| Category | Tools |
|----------|-------|
| **Language** | Python |
| **Data Manipulation** | Pandas, NumPy |
| **Machine Learning** | Scikit-Learn |
| **Environment** | Jupyter Notebook / Python IDE |

---

## Key Steps

1. **Data Loading & Inspection**
2. **Unmasking Hidden Zeros as Missing Values**
3. **Group-Based Median Imputation**
4. **Feature Standardization (Scaling)**
5. **Model Training & Evaluation**
