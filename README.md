
# Regression Models: Linear Regression, MAE, RMSE


## Dataset
24 months of data (2 years)
- **Features:** `tv_ads`, `social_ads`, `search_ads`, `discount_rate`
- **Target:** `sales` (thousand €)

## What I Did
1. Explored data with `head()`, `info()`, `describe()`
2. Split data: 75% train (18 rows) / 25% test (6 rows), `random_state=42`
3. Trained `LinearRegression()` from scikit-learn
4. Evaluated with MAE, RMSE, and R²
5. Predicted sales for a new month

## Results
- **MAE:** 0.92
- **RMSE:** 1.12
- **R²:** 0.994

**Coefficients:**
| Feature | Coefficient |
| :--- | :--- |
| tv_ads | 1.03 |
| **social_ads** | **1.52** |
| search_ads | 1.07 |
| discount_rate | 1.04 |
| Intercept | 1.79 |

**New month prediction:** tv=32, social=15, search=11, discount=10 → **79.74 thousand €**

## Key Learnings
- **MAE** = average error in original units (~920€ off)
- **RMSE > MAE** because squaring punishes large errors more
- `social_ads` has the largest coefficient, but that does not prove causation
- Model is **not production-ready**: only 24 rows, multicollinearity, no seasonality, R² suspiciously high

## Tools
Python, pandas, NumPy, matplotlib, scikit-learn
