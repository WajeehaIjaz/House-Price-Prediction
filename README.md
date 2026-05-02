# 🏠 Housing Price Prediction (Linear Regression)

This project builds a machine learning model to predict house prices using **Linear Regression, Lasso, and Ridge Regression**. It includes full data preprocessing, feature engineering, encoding, scaling, and model evaluation.

---

## 📁 Dataset
- HousePricePrediction.xlsx.csv  
- Target: `SalePrice`  
- Features: Location, area, house type, year built, etc.

---

## ⚙️ Libraries Used
- pandas  
- numpy  
- seaborn  
- matplotlib  
- sklearn  

---

## 🧹 Data Preprocessing
- Removed duplicates  
- Dropped unnecessary column (`Id`)  
- Handled missing values:
  - `SalePrice` filled using **mean (SimpleImputer)**
  - Remaining missing values filled with 0  

---

## 📊 Exploratory Data Analysis
- Boxplot used to detect outliers in `LotArea`
- IQR method used to remove outliers
- Checked unique values and dataset structure

---

## 🔄 Feature Engineering
- Categorical columns identified
- Applied **OneHot Encoding**
- Removed original categorical columns

---

## 📏 Feature Scaling
- Used **MinMaxScaler**
- Normalized all features between 0 and 1

---

## 🤖 Model Building

Dataset split into training and testing sets (80/20).

### Models Used:
- Linear Regression  
- Lasso Regression  
- Ridge Regression  

---

## 📈 Evaluation Metric
- Mean Absolute Error (MAE)

### Results:
- Linear Regression MAE: ~29949  
- Lasso Regression MAE: ~29916  
- Ridge Regression MAE: ~29945  

---

## 📌 Key Takeaways
- Lasso performed slightly better in reducing error  
- Feature scaling improved model stability  
- Outlier removal helped clean data distribution  
- Regularization (Lasso/Ridge) helps reduce overfitting  

