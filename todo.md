1. Problem framing
    - Regression: Price prediction
    - Target: price
    - Sucess metrics: RMSE, R2, MAE

2. EDA
    - Load CSV
    - Inspect data: Shape, Type, Format, Missing, etc
    - Numeric data vs Categorical data
    - Target Distribution
    - Correlation heatmap for numericals
    - box plots of price, grouped by key categoricals

3. Data preprocessing
    - Numeric data: Impute missing values, Scaling
    - Categorical: Impute missing values, Encoding
    - Log transform price(if needed)
    - build a SKlearn pipeline for all transformations

4. Feature engineering
    - Try building valuable features. Eg - CPU gen from name strings

5. Modeling
    - Baseline model: DummyRegressor
    - Linear: Linear regressor
    - regularized: Ridge/Lasso regressor
    - tree: Decisiontree regressor
    - Ensemble: Random Forest regressor
    - Boosting: XG boost, Gradient boost

6. Model evaluation and Selection
    - train test val spilt
    - cross validation
    - residual plots
    - learning curves

7. Hyperparameter tunning
    - Grid and random search

8. Interpretation and Insights
    - Feature importances from tree-based model
    - SHAP values (stretch goal) — which features drive price up/down?
    - Answer: "Which specs matter most for pricing?"

