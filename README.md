# Machine Learning Project: Regression Analysis and Model Selection

## Overview
This project focuses on building, evaluating, and selecting regression models using a real-world dataset. The objective is to predict car prices based on various features, compare model performance, apply feature selection and regularization techniques, and tune hyperparameters for optimal results.  


---

## Dataset
**Source:** YallaMotors Website (Scraped using Python Requests-HTML)  
**Link:** [Cars Dataset on Kaggle](https://www.kaggle.com/datasets/ahmedwaelnasef/cars-dataset/data)  

**Description:**  
- Contains ~6,750 rows and 9 columns.  
- Features include car make, model, year, mileage, engine size, etc.  
- Target variable: `Car Price` (requires standardization to a single currency).  

**Purpose:** Predict car prices to understand the relationship between car features and price.

---

## Project Steps

### 1. Data Preprocessing
- Handle missing values (imputation or removal).  
- Encode categorical features using one-hot encoding.  
- Normalize or standardize numerical features if needed.  
- Split data into **training (60%)**, **validation (20%)**, and **test (20%)** sets.  

---

### 2. Regression Models

**Linear Models:**  
- Linear Regression  
- LASSO Regression (L1 Regularization)  
- Ridge Regression (L2 Regularization)  

**Implementation Note:**  
- Linear Regression implemented using both **closed-form solution** and **gradient descent** without external libraries.  

**Nonlinear Models:**  
- Polynomial Regression (degree 2–10)  
- Radial Basis Function (RBF) Regression  

---

### 3. Model Selection
- Evaluate models using **Mean Squared Error (MSE)**, **Mean Absolute Error (MAE)**, and **R-squared**.  
- Choose the model with the lowest MSE or highest R-squared on the validation set.

---

### 4. Feature Selection
**Forward Selection Method:**  
- Start with an empty model.  
- Iteratively add features that improve validation performance.  
- Stop when additional features do not improve the model.

---

### 5. Regularization
- Apply **LASSO** and **Ridge Regression** to reduce overfitting.  
- Grid search is used to select optimal regularization parameter **λ**.

---

### 6. Hyperparameter Tuning
- Grid search is applied to find the best parameters for each model.  
- Ensures optimal performance and generalization.

---

### 7. Model Evaluation
- Final evaluation is done on the **test set**.  
- Report performance metrics and compare models.  
- Discuss generalization and limitations of the selected model.

---
