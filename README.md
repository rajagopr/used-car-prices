# Description
Personal learning repo that is used to predict used car prices using various regression models.

## Business Understanding
The goal is to model used car price as a continuous dependent variable and identify the independent variables (features) 
that significantly influence it. Using the dataset(~426K records), we will:

 - Perform exploratory data analysis (EDA) to understand distributions, correlations, and data quality issues.
 - Conduct feature engineering and preprocessing (handling missing values, encoding categorical variables, scaling 
where appropriate).
 - Train and evaluate regression models to estimate price.
 - Use feature importance and coefficients to quantify the impact of each predictor.

The primary objective is not only to build a predictive model, but to extract interpretable insights that identify the 
strongest price drivers, enabling the dealership to make data-informed inventory and pricing decisions.

## Findings
 - The Random Forest regression model provided the best results.
 - The features (Vehicle Age, Odometer and Miles Per Year) had a strong influence on the price of the car.

## Recommendations
 - Acquire vehicles that are 3 - 6 years old and under 70K miles.
 - Prioritize high resale brands.
 - Avoid vehicles with missing condition data, high-mileage luxury cars, and salvage vehicles.

## Next Steps
 - R2 value came out at 0.42 – meaning, 42% of pricing variation is structural and predictable.
 - Extract structure out of the remaining 58% from additional features such as color, region etc.
