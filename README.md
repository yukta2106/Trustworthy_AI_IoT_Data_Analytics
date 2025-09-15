# 🏦 Loan Prediction Regression Project

This project was built as part of a **Trustworthy AI workshop**.  
The goal is to predict **Loan Amounts** based on applicant details using **Regression models**.

---

## 📂 Dataset
We used the **Loan Prediction Problem Dataset** from [Kaggle](https://www.kaggle.com/datasets/ninzaami/loan-predication).  
- Training Data: `train_u6lujuX_CVtuZ9i.csv`  
- Test Data: `test_Y3wMUE5_7gLdaTN.csv`  

---

## 🔎 Exploratory Data Analysis (EDA)
- Checked missing values and handled them appropriately  
- Visualized distributions of numerical columns (LoanAmount, ApplicantIncome, etc.)  
- Analyzed categorical variables (Gender, Education, Property_Area, etc.)  

---

## ⚙️ Preprocessing
- Handled missing values using mean/median and mode imputation  
- Converted categorical variables into numerical form using **OneHotEncoding**  
- Dropped unnecessary columns (`Loan_ID`)  
- Normalized/Scaled numerical features where needed  

---

## 📊 Models Implemented
1. **Linear Regression**  
2. **Random Forest Regressor**  

### ✅ Evaluation Metrics
- **Mean Squared Error (MSE)**  
- **R² Score (Coefficient of Determination)**  

---

## 📈 Results
- Linear Regression: (add your R² and MSE values here)  
- Random Forest Regressor: (add your R² and MSE values here, usually better than Linear)  

Scatter plots comparing **Actual vs Predicted Loan Amounts** were used to visualize accuracy.

---

## 💾 Saving the Model
The trained Random Forest model was saved using **joblib**:
```python
import joblib
joblib.dump(rf_reg, "loan_amount_predictor.pkl")'''

