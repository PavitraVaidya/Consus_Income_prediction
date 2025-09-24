# 🏦 Census Income Prediction
Predict whether an individual's annual income exceeds $50K using census data and machine learning!

## 🚀 Project Overview
This project uses demographic and financial features to predict income levels. It handles data preprocessing, feature engineering, outlier removal, scaling, and multiple machine learning models to achieve high accuracy.

## 📊 Dataset

### Source: Census Income Dataset
Key Features: Age, Workclass, Education, Marital_status, Occupation, Relationship, Race, Sex, Capital_gain, Capital_loss, Hours_per_week, Native_country, Income

## 🔧 Data Preprocessing
#### - Handled missing values (? → NaN → removed)
#### - Encoded categorical variables using LabelEncoder
#### - Detected and removed outliers using IQR
#### - Scaled features with StandardScaler and PowerTransformer
#### - Visualized data with Seaborn: countplots, distribution plots, boxplots, pairplots, heatmaps

## 🧰 Machine Learning Models
### Tested multiple models to predict income:
  #### - Logistic Regression
  #### - Decision Tree
  #### - Random Forest
  #### - Gradient Boosting
  #### - XGBoost
  #### - Support Vector Machine (SVM)
### Techniques:
  #### - Oversampling using SMOTE for imbalanced classes
  #### - Model evaluation: Accuracy, Confusion Matrix, Classification Report, ROC Curves
  #### - Hyperparameter tuning with GridSearchCV

## 📈 Results
#### - High accuracy achieved across models
#### - Best-performing model saved for deployment:
``` bash
import joblib
model = joblib.load('Census.pkl')
y_pred = model.predict(x_test)
```


## 📉 Visualizations
#### - Feature distributions & counts
#### - Correlation heatmaps
#### - Boxplots for outlier detection
#### - Pairplots to visualize relationships


## ⚡ Quick Start
### 1. Clone the repository:
``` bash
git clone https://github.com/YourUsername/YourRepo.git
```
### 2. Install dependencies:
```bash
pip install -r requirements.txt
```
### 3. Run the notebook or load the model to predict income.

## 💡 Insights

#### - Education, Hours per week, and Capital gains are highly correlated with income
#### - Handling outliers and scaling significantly improves model performance
#### - Oversampling helps balance the dataset and improves prediction accuracy

## 📂 Libraries Used
pandas, numpy, matplotlib, seaborn, scikit-learn, xgboost, scikit-plot, joblib, statsmodels

## 📝 License
MIT License © 2025
You are free to use, modify, and distribute this project
