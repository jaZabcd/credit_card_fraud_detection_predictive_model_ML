# Fraud Detection – Preprocessing Pipeline Documentation

This document explains the preprocessing pipeline used to prepare transaction data for fraud detection modeling.

---

## 1. Overview

The pipeline separates **numeric** and **categorical** features and applies different transformations to each.  
It handles **missing values**, **scaling**, and **encoding** in a clean, reusable way.

---

## 2. Column Definitions

- **IDENTIFIERS**: If Columns like `transaction_id` that are excluded from training (Now any unwanted column there).
- **TARGET**: The label column (`label`) where:
  - `0` → Legitimate transaction
  - `1` → Potential fraud
- **NUMERIC_COLS**: Continuous or integer-valued features (e.g., `account_age`, `transaction_amount`).
- **CAT_COLS**: Categorical or discrete features (e.g., `payment_method`, `category`).

---

## 3. Numeric Transformer
### Steps:
- **Median Imputation**: Missing values in `numeric columns` are replaced with the column’s `median`.
- **Standard Scaling**: Each `numeric column` is scaled to have `mean 0` and `standard deviation 1`.
### Reasons:
- `Median` is `robust` to outliers..
- `Scaling` ensures models like logistic regression or SVM treat features `equally`.

---

## 4. Categorical Transformer
### Steps:
- **Mode Imputation**: Missing values in `categorical columns` are replaced with the `most frequent category`.
- **One-Hot Encoding**: Converts each category into `binary` indicator columns..
- **Ignore Unknown Categories**: `Prevents errors` when `unseen` categories appear in test data.
### Reasons:
- `Median` is `robust` to outliers..
- `Scaling` ensures models like logistic regression or SVM treat features `equally`.

---

## 5. ColumnTransformer Assembly
### Function:
  - Applies the numeric pipeline to all numeric columns.

  - Applies the categorical pipeline to all categorical columns.

  - Outputs a single transformed dataset ready for modeling

---

## 6. Integration with a Classifier
   - Integrate the Pipeline with classifier Model(example:RandomForestClssifier...)

---

## 7. Benefits
- **Reproducibility**: Same transformations applied to training and test sets.
- **No Data Leakage**: Imputation/scaling/encoding fitted only on training data.
- **Modularity**: Easy to replace imputation, scaling, or encoding methods.
- **Scalability**: Can handle new columns and unseen categories.