# 🏠 California Housing Price Prediction

This project predicts **house prices in California** using **machine learning**.  
It demonstrates an end-to-end ML workflow including **data preprocessing, model training, evaluation, and model persistence** using Python and Scikit-learn.

---

## 📊 Project Overview

The California Housing dataset contains information about different housing districts in California, such as:

- Median income
- Median house age
- Average number of rooms
- Population
- Latitude & Longitude
- Ocean proximity

The goal is to predict **median_house_value** based on these features.

---

## ⚙️ Key Features Used

✅ **Data Preprocessing**

- Handled missing values using **SimpleImputer**
- Scaled numerical attributes with **StandardScaler**
- Encoded categorical features using **OneHotEncoder**
- Added custom **income categories** for stratified sampling
- Split data using **StratifiedShuffleSplit** to maintain data distribution

✅ **Model Building**

- Built multiple regression models:
  - Linear Regression
  - Decision Tree Regressor
  - Random Forest Regressor
  - K-Nearest Neighbors Regressor

✅ **Pipeline and ColumnTransformer**

- Created a full preprocessing pipeline combining numeric and categorical transformations
- Ensured clean, reusable preprocessing steps for consistent data transformation

✅ **Model Evaluation**

- Evaluated models using:
  - Root Mean Squared Error (RMSE)
  - R² Score
  - Cross-validation (10-fold)
- Compared performance to find the best model

✅ **Model Persistence**

- Saved trained models using **Joblib** for later inference and deployment

✅ **Model Inference**

- Loaded the saved model and performed predictions on new data

✅ **Visualization**

- Used **Matplotlib** to visualize feature relationships and model performance

---

## 🧠 Best Performing Model

| Model         | RMSE    | R² Score |
| ------------- | ------- | -------- |
| Random Forest | ~48,000 | ~0.82    |

---

## 🧩 Tech Stack

- **Python**
- **NumPy**
- **Pandas**
- **Matplotlib**
- **Scikit-learn**
- **Joblib**

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/Arunkrishna1234/California-Housing-Price-Prediction.git
   ```
