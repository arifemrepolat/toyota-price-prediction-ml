# Toyota Price Prediction — Machine Learning Project

This project aims to predict Toyota car prices using various machine learning regression algorithms. The workflow includes data exploration, manual outlier detection, preprocessing, feature transformation, and model comparison.

## Project Workflow

### 1. Initial Data Exploration
Basic inspection of the dataset to understand variable distributions and relationships.

### 2. Outlier Detection and Removal
Outliers were identified manually using scatter plots for key numeric features. Observations that clearly deviated from natural patterns were removed to improve model stability.

### 3. Feature Engineering
Minor feature adjustments were applied when necessary to improve model interpretability and performance.

### 4. Target Transformation
The `price` variable was transformed using a logarithmic scale to reduce skewness and help the models learn more effectively.

### 5. Encoding and Preprocessing
Categorical variables were encoded using OneHotEncoder within a ColumnTransformer structure.

### 6. Train/Test Split
The dataset was split into training and testing sets to evaluate model performance fairly.

## Models Used
- Linear Regression  
- Ridge Regression  
- Lasso Regression  
- Random Forest Regressor  
- Gradient Boosting Regressor  
- XGBoost Regressor  
- Voting Regressor  
- Stacking Regressor  

All models were trained and evaluated on the processed dataset.

## Results
Among all tested models, the **Voting Regressor** achieved the best overall performance, providing the lowest error and most stable predictions after the logarithmic transformation of the target variable.

## Files
- `toyota.ipynb` — Main notebook containing the complete workflow  
- `toyota.csv` — Dataset used for model training and evaluation
