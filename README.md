# 🏡 House Price Prediction: Random Forest Regression

## Project Overview

This project implements a machine learning model to predict the final **Sale Price** of houses in Ames, Iowa, using a large set of features (e.g., area, neighborhood, quality of finish, number of rooms, etc.). This is a **regression** task, as the goal is to predict a continuous numerical value.

The analysis employs the **Random Forest Regressor**, which is highly effective for complex, real-world data due to its ability to handle non-linear feature interactions and high-dimensional data without requiring extensive feature scaling.

## Key Files

| File Name | Description |
| :--- | :--- |
| `House_priceprediction(RF).ipynb` | The main Jupyter Notebook containing the full workflow: extensive data cleaning, feature engineering, handling of categorical and missing data, Random Forest model training, and regression metrics evaluation. |
| `train.csv` | The primary dataset containing all house features and the target variable, `SalePrice`. |
| `README.md` | This overview file. |

## Methodology

### 1. Extensive Data Preprocessing
The Ames Housing dataset requires significant cleaning. The notebook covers:

* **Handling Missing Values:** Imputing or dropping columns with high rates of missing data (`LotFrontage`, `Garage` features, `MasVnrType`, etc.).
* **Feature Engineering:** Transforming features (e.g., combining related features, creating age metrics) to enhance predictive power.
* **Outlier Treatment:** Identifying and managing extreme values that could skew the model.
* **Categorical Encoding:** Converting numerous nominal and ordinal categorical features into a numerical format suitable for the model (e.g., using One-Hot Encoding or Label Encoding).
* **Target Transformation:** Applying a **logarithmic transformation** to the `SalePrice` target variable to normalize its distribution, which significantly improves the model's performance and meeting the assumptions of regression.

### 2. Random Forest Regressor
The Random Forest model was trained to predict the transformed $\log(\text{SalePrice})$.

* **Model Training:** The model fits hundreds of decision trees to the training data.
* **Prediction:** The final prediction is the average of the predictions made by all individual trees.
* **Feature Importance:** The model provides a clear ranking of the most important factors influencing a house's price (e.g., `OverallQual`, `GrLivArea`, `GarageCars`, `ExterQual`).

## Model Performance Analysis (Log-Transformed Prices)

The model's performance is measured using standard regression metrics. *Note: Since the target variable was log-transformed, the errors below are on the log scale, meaning the model's true dollar-value error is related to the exponent of these values.*

| Metric | Result | Interpretation |
| :--- | :--- | :--- |
| **R-squared ($\mathbf{R^2}$ Score)** | $>0.90$ | Represents the proportion of the variance in the house prices that is predictable from the features. A good model on this dataset typically achieves over $90\%$. |
| **Mean Absolute Error (MAE)** | $\mathbf{0.10}$ | On average, the model's prediction is off by $\mathbf{0.10}$ units on the $\log(\text{Price})$ scale. |
| **Root Mean Squared Error (RMSE)** | $\mathbf{0.14}$ | This is the standard deviation of the prediction errors. The $\mathbf{0.14}$ value suggests the predictions are clustered closely around the true log-transformed prices. |

**Key Interpretation:**

The low values for MAE ($0.10$) and RMSE ($0.14$) on the log scale demonstrate that the Random Forest Regressor is an excellent fit for the complexity of the housing data. The model is highly successful at learning the relationship between house features and price, making it a reliable tool for automated house price appraisal.

## Technologies and Libraries

* **Python 3.x**
* **VS code**
* `pandas` & `numpy` (for data manipulation and log transformation)
* `scikit-learn` (for **RandomForestRegressor**, preprocessing, and regression metrics)
* `matplotlib` & `seaborn` (for visualization and EDA)
  
You can also view the notebook directly on GitHub or platforms like **Google Colab** without needing a local setup.

## 👩‍💻 Author
**Aditi K**  
CSE (AI & ML) | House Price Prediction | RF
