# HealthyPact Business Analytics Project

This repository contains the work for the Business Analytics course project (Milestone 1 & Model Development).  
It includes the full workflow: data staging, cleaning, feature engineering, model building, evaluation, and documentation.

---

## 📂 Repository Structure

- **HealthyPact_M1_Staging_And_Cleaning.ipynb**  
  Initial data staging, cleaning, and preprocessing.

- **prepare_for_model.ipynb**  
  Feature engineering, data preparation, and dataset splitting.

- **Modelling_Pipeline.ipynb**  
  Model development, training (Random Forest), evaluation, and feature importance analysis.

- **data/**  
  Contains input CSVs (cleaned retail transactions).

- **models/**  
  Stores trained models and feature importance outputs.

- **requirements.txt**  
  List of dependencies to recreate the environment.

---

## 🚀 Steps Followed

1. **Data Review & Cleaning**  
   - Checked column types, handled missing values, and coerced numerics.  
   - Parsed and validated dates (`invoice_date`).  
   - Dropped invalid or incomplete rows.

2. **Feature Engineering**  
   - Created lag features (`lag1`, `lag7`) and moving averages (`ma7`, `ma14`).  
   - Added temporal features (`dow`, `month`, `is_weekend`).  
   - Encoded categorical variable `country` using one-hot encoding.

3. **Model Development**  
   - Trained a **Random Forest Regressor**.  
   - Performed hyperparameter tuning with `GridSearchCV`.  
   - Evaluated performance on **train, validation, and test sets**.

4. **Evaluation Metrics**  
   - **MAE** (Mean Absolute Error)  
   - **RMSE** (Root Mean Square Error)  
   - **R²** (Coefficient of Determination)  
   - **MAPE** (Mean Absolute Percentage Error)  

5. **Documentation**  
   - All notebooks structured step-by-step.  
   - Outputs include saved model, feature importance CSV, and plots.  

---

## 📊 Key Results

- **Validation Performance:**  
  - R² ≈ **0.97**  
  - MAE ≈ **1.2**  
  - RMSE ≈ **11.2**

- **Top Features Driving Sales:**  
  - `avg_price`  
  - `revenue`  
  - `ma7` (7-day moving average)  
  - `lag1`, `lag7` (previous values)  

---

## 🛠️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
