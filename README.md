# data-analysis-IBMDS

## Notebook Summary

This project analyzes residential house sales in King County, USA, and builds regression models to predict house price from property features.

link to notebook: [House_Sales_in_King_Count_USA-20231003-1696291200.jupyterlite.ipynb](House_Sales_in_King_Count_USA-20231003-1696291200.jupyterlite.ipynb)

### What the notebook covers

1. Data import and initial inspection
2. Data wrangling (dropping unused columns, handling missing values)
3. Exploratory data analysis (distribution checks, outliers, feature relationships)
4. Model development with linear regression and a pipeline
5. Model evaluation and refinement with train/test split and Ridge regression

### Technologies Used

- Language: Python
- Notebook format: Jupyter Notebook (`.ipynb`, JupyterLite-compatible template)

Core libraries used:

- `pandas` for data loading, cleaning, and tabular analysis
- `numpy` for numerical operations and NaN handling
- `matplotlib` and `seaborn` for plotting (boxplot and regression visualization)
- `scikit-learn` for machine learning workflows, including:
	- `LinearRegression`
	- `Ridge`
	- `Pipeline`
	- `StandardScaler`
	- `PolynomialFeatures`
	- `train_test_split`
	- `cross_val_score`

### Key analysis points

- The target variable is `price`, and the dataset contains structural, geographic, and quality-related house features.
- Missing values in `bedrooms` and `bathrooms` are handled using mean imputation.
- Feature relationships suggest stronger positive trends between larger living-area features and higher prices.
- Multiple modeling approaches are compared, including:
	- Single-feature linear regression
	- Multi-feature linear regression
	- Polynomial + scaling + linear model pipeline
	- Ridge regression with and without polynomial transformation

### Visual Results

#### 1) Waterfront vs. Price (Boxplot)

The boxplot shows that waterfront homes tend to have higher median prices and wider spread, with notable high-price outliers in both groups.

![Waterfront vs Price Boxplot](imgs/boxplot.png)

#### 2) `sqft_above` vs. Price (Regression Plot)

The regression plot indicates a positive relationship between above-ground living area (`sqft_above`) and house price, with increasing variance at larger sizes.

![sqft_above vs Price Correlation](imgs/correlation.png)

### Conclusion

The notebook demonstrates a full supervised-learning workflow: from cleaning and exploration to model training and refinement. Results indicate that size-related and location/quality features are useful predictors of housing price, and regularized/polynomial approaches can improve modeling flexibility.

