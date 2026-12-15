# California Housing: Random Forest and Boosting

Predicting median house values in California using tree-based ensemble models.

## Dataset
- **Source:** California Housing dataset, from scikit-learn (`fetch_california_housing`)
- **Size:** 20,640 rows, 8 features
- **Features:** median income, house age, average rooms, average bedrooms, population, average occupancy, latitude, longitude
- **Target:** median house value per district, in units of $100,000

## Models
- **Random Forest (bagging):** trains trees independently on bootstrap samples and averages their predictions, which reduces variance.
- **Boosting (XGBoost):** trains trees one after another, each correcting the errors of the previous ones, which reduces bias.

## Results
| Model | RMSE | R² |
|---|---|---|
| Random Forest | 0.496 | 0.816 |
| Boosting | **0.448** | **0.849** |

RMSE is in units of $100,000, so the boosting model's typical error is about $45,000, compared with about $50,000 for the random forest.

## What I learned
- **Boosting performed better on this dataset.** It reduced RMSE by about 10% and raised R² from 0.816 to 0.849.
- **Median income was the most important feature in both models**, which makes sense because people with higher incomes can afford more expensive homes.
- **Location (latitude and longitude) also mattered in both models.** House prices vary a lot by area, for example between coastal and inland California.

## Feature Importance for XGBoost
![Feature importance](RF_Boosting/feature_importance_xg.png)

## Feature Importance for Random Forest
![Feature importance](RF_Boosting/feature_importanceRF.png)
