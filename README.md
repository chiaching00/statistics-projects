# Statistics Projects

Statistics projects completed at Tamkang University, Department of Statistics (2018–2022): time series forecasting, regression modeling, and dimensionality reduction.

淡江大學統計學系專題（2018–2022）：時間序列預測、迴歸建模、降維分析。

| Project | Method | Tools | Key Result |
|---|---|---|---|
| [01 Time Series: Taipei Main Station MRT Ridership](./01-time-series-mrt-ridership) | SARIMA | R | Next 10 actual values all within the 95% prediction interval |
| [02 Regression: Factors Affecting Taiwan AQI](./02-regression-aqi) | Multiple regression | SAS, R | Validation MAPE 3.4% |
| [03 PCA: Calorie Sources Across Countries](./03-pca-food-calories) | Principal component analysis | SAS | 6 variables reduced to 2, ~80% of information retained |

---

## 01 Time Series Forecasting: Taipei Main Station MRT Ridership

**Objective:** Forecast monthly MRT ridership and test the forecast against actual values.

**Data:** 120 monthly observations (2002/01 – 2011/12).

**Method**
1. Decomposed the series into trend and seasonality
2. Built and compared 14 candidate SARIMA models
3. Selected the final model using AIC / SBC and the parsimony principle: **SARIMA(0,1,1)(2,1,0)₁₂**
4. Compared forecasts with the next 10 actual observations

**Result:** All 10 actual values fell within the 95% prediction interval.

**Files:** [report.pdf](./01-time-series-mrt-ridership/report.pdf), [data.xlsx](./01-time-series-mrt-ridership/data.xlsx)

---

## 02 Regression Modeling: Factors Affecting Taiwan AQI

**Objective:** Identify the key factors affecting Taiwan's Air Quality Index (AQI).

**Data:** 73 monitoring records from Taiwan's Environmental Protection Administration, split into training and validation sets (80:20).

**Method**
1. Removed severely collinear variables using VIF diagnostics
2. Compared 6 variable selection methods
3. Final model with two predictors: **PM₂.₅ and O₃**
4. Removed outliers and influential points, then verified homoscedasticity, normality, and independence of residuals

**Result:** Adjusted R² improved from 0.907 to 0.934, with a validation MAPE of 3.4%.

**Note:** The dataset is small (73 records), so results reflect a course-project scale.

**Files:** [report.pdf](./02-regression-aqi/report.pdf), [data.xlsx](./02-regression-aqi/data.xlsx)

---

## 03 Dimensionality Reduction: Calorie Sources Across Countries

**Objective:** Understand how calorie sources differ across countries.

**Data:** 26 countries, 6 food categories (2017).

**Method:** Applied PCA to condense 6 variables into 2 key components, retaining about 80% of the information.

**Findings**
- Differences between countries are mainly driven by **high-calorie food intake level** and **vegetable intake**
- Regional pattern: Europe > Americas > Oceania > Asia > Africa

**Files:** [report.pdf](./03-pca-food-calories/report.pdf), [data.xlsx](./03-pca-food-calories/data.xlsx)

---

## Tools
R, SAS
