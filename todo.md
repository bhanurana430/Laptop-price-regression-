1. Problem framing

2. EDA
    - Shape, types, missing
    - Target distribution + outliers
    - Numeric vs categorical breakdown
    - Correlation heatmap
    - Boxplots of price by categoricals
    - Scatter plots: price vs numerics

2.1 Feature engineering part 1

3. Train/Test split 

4. Preprocessing (fit on train only, via pipeline)
    - Impute, scale numerics
    - Impute, encode categoricals
    - Log-transform price if right-skewed

5. Feature engineering part 2
    - CPU gen from name, etc.

6. Feature selection
    - Drop high-correlation pairs
    - Drop near-zero variance

7. Modeling (all with 5-fold CV on train)
    - Dummy → Linear → Ridge/Lasso → Tree → RF → XGBoost

8. Hyperparameter tuning (top 2-3 models)

9. Final evaluation on test set
    - RMSE, R2, MAE
    - Residual plots
    - Learning curves

10. Interpretation
    - Feature importances
    - SHAP (stretch)