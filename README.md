### Overview
This lab focuses on implementing and analyzing various regression techniques to understand how different models perform on real-world data. The primary objective is to explore the progression from simple linear models to more complex polynomial models, and finally to apply regularization techniques to control overfitting.
The models implemented in this lab include:
- Simple Linear Regression
- Multiple Linear Regression
-  Polynomial Regression
- Ridge Regression (L2 Regularization)
- Lasso Regression (L1 Regularization)
Each model is evaluated using multiple performance metrics and visualizations to understand prediction accuracy, model behavior, and generalization capability.
### Objective
The key objectives of this lab are:

- To implement and compare different regression models.
- To understand the impact of using single vs multiple features.
- To explore non-linear relationships using polynomial regression.
- To analyze overfitting and underfitting behavior.
- To apply regularization techniques (Ridge and Lasso) to improve  model performance.
- To evaluate models using standard regression metrics:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)
- To visualize model predictions and interpret results effectively.

### Dataset Characteristics
There are total 442 samples with 10 features and targeting variable Disease Progression Measures.
The features include age, sex, body mass index (BMI), blood pressure, and blood serum measurements.
This dataset is ideal for regression of both linear and non-linear relationships.
### Methodology 
Step 1: Data Preparation
Loaded dataset using sklearn.datasets, then converted data into Pandas DataFrame. Checked for missing values (none found) and performed statistical summary and correlation analysis. Visualized feature relationships using a heatmap.
Step 2: Simple Linear Regression
Selected a single feature (BMI) as predictor then split dataset into training and testing sets. Trained a Linear Regression model. Evaluated using MAE, MSE, RMSE, and R².
Step 3: Multiple Regression
Used all features as input variables. Trained a Linear Regression model. Compared performance with simple regression. Visualized predicted vs actual values.
Step 4: Polynomial Regression
Applied polynomial feature transformation. Increased model complexity to capture non-linearity. Evaluated model performance. Observed overfitting behavior at higher degrees.
Step 5: Ridge and Lasso Regression
Implemented regularization techniques:
Ridge Regression (L2) → Penalizes large coefficients.
Lasso Regression (L1) → Performs feature selection.
Tuned alpha parameter to observe impact. Compared performance with previous models.
Step 6: Model Comparison
Compiled results into a comparison table.
Evaluated all models using:
- MAE
- MSE
- RMSE
- R² Score
Lastly identified best performance model.
### Evaluation Metrics 
Mean Absolute Error (MAE):
Measures average absolute difference between predicted and actual values. Lower values indicate better performance.
Mean Squared Error (MSE):
Penalizes larger errors more heavily. Sensitive to outliers.
Root Mean Squared Error (RMSE):
Square root of MSE. Provides error in same units as target variable.
R-squared (R²):
Represents proportion of variance explained by the model. Values closer to 1 indicate better fit.
### Challenges Faced
Selecting the appropriate polynomial degree without overfitting.
Choosing optimal alpha values for Ridge and Lasso.
Interpreting differences between multiple evaluation metrics.
Ensuring consistent evaluation across all models.
### Conclusion
This lab demonstrated the importance of selecting the right regression model based on data complexity. While more complex models can improve accuracy, they also introduce risks such as overfitting.

Regularization techniques like Ridge and Lasso play a crucial role in balancing model complexity and generalization, making them essential tools in modern machine learning workflows.
### Future Improvements
Perform hyperparameter tuning using GridSearchCV.
Use cross-validation for more robust evaluation.
Explore additional models like ElasticNet.
Apply feature scaling for improved performance.
Visualize residual errors for deeper analysis.