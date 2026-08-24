# Polynomial Regression Project

## 📌 Project Overview

This project implements a **Polynomial Regression model** using Python and Machine Learning libraries.

The goal of the project is to understand how polynomial features can be used to model **non-linear relationships** between input variables and a target variable.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## 📊 Dataset

The dataset is divided into:

- **Training data:** 3680 samples
- **Testing data:** 920 samples

After applying polynomial feature transformation with **degree = 2**, the feature dimensions became:

- `X_train`: `(3680, 133)`
- `X_test`: `(920, 133)`
- `y_train`: `(3680,)`
- `y_test`: `(920,)`

## 🔄 Project Workflow

1. Load the dataset
2. Explore and understand the data
3. Perform data preprocessing
4. Split the dataset into training and testing sets
5. Create polynomial features with degree 2
6. Train the regression model
7. Generate predictions
8. Compare actual and predicted values
9. Evaluate the model using R² score
10. Improve the model to reduce overfitting

## 📈 Current Model Results

The current Polynomial Regression model gives:

```text
Training R²: 0.718
Testing R²: 0.041