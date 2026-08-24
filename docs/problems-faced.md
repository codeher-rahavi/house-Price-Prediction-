# Problems Faced During the Project

## 1. Overfitting in Polynomial Regression

### Problem

After applying Polynomial Regression with a polynomial degree of 2, the model produced a significant difference between its training and testing performance.

The results were:

- **Training R²:** 0.718
- **Testing R²:** 0.041

The training R² was reasonably high, while the testing R² was very low.

### What I Observed

The model performed much better on the training data than on the unseen testing data.

This can be seen from the large difference:

```text
Training R² = 0.718
Testing R²  = 0.041
