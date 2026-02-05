# Determinants of Life Expectancy at Birth: A Multiple Linear Regression Analysis

This study investigates the socioeconomic and environmental factors influencing Life Expectancy at Birth (LEAB) using cross-sectional data from the World Bank (2022). The research employs multiple linear regression, rigorous outlier treatment, and variable transformations to ensure statistical validity.

---

## Research Objectives
* Identify key socioeconomic and environmental determinants of life expectancy.
* Estimate and interpret a robust multiple linear regression model.
* Validate the model by testing classical regression assumptions: linearity, normality, homoscedasticity, and autocorrelation.
* Improve model performance through variable transformations and outlier treatment.

---

## Methodology

### Data Overview
* **Source:** World Bank Indicators (2022)
* **Sample Size:** 126 countries (reduced to 115 after outlier detection)
* **Exclusions:** Health expenditure variables were excluded to prevent multicollinearity and indirect effects.

### Variables
| Type | Variable | Transformation |
| :--- | :--- | :--- |
| **Dependent** | Life Expectancy at Birth (LEAB) | Square Transformation ($SQLEAB$) |
| **Independent** | Infant Mortality Rate (MR) | Logarithmic ($logMR$) |
| **Independent** | Pop. using safely managed drinking water (PUSMDW) | None |
| **Independent** | Carbon intensity of GDP (CIOGDP) | Logarithmic ($LOGCIOGDP$) |

### Statistical Procedures
1. **Outlier Detection:** Managed via Standardized Residuals, Cook’s Distance, and Mahalanobis Distance.
2. **Model Diagnostics:** Durbin–Watson test for autocorrelation, P–P plots for normality, and heteroscedasticity analysis.
3. **Refinement:** Logarithmic and square transformations were applied to address skewness and improve linearity.

---

## Model Estimation and Results

### Final Regression Equation
Following the removal of the statistically insignificant Carbon Intensity variable, the final optimized model is:

$$SQLEAB = 6144.230 - 1285.730 \cdot logMR + 10.648 \cdot PUSMDW$$

### Performance Metrics
* **Explanatory Power:** The model achieves an $R^2 \approx 0.87$.
* **Autocorrelation:** Durbin–Watson $\approx 1.99$, indicating no autocorrelation.
* **Validity:** The final model satisfies all classical linear regression assumptions regarding normality and homoscedasticity.

---

## Key Findings
* **Infant Mortality Rate:** Demonstrates a strong and statistically significant negative effect on life expectancy. It explains a larger proportion of variance than other factors.
* **Drinking Water Access:** Access to safely managed water services has a statistically significant positive effect on life expectancy.
* **Environmental Factors:** Carbon intensity of GDP does not show a direct statistically significant effect once transformations are applied.

---

## Conclusions
The analysis indicates that life expectancy is most significantly influenced by infant mortality and access to clean drinking water. Reducing infant mortality appears to be the most effective factor in improving life expectancy globally. The regression model successfully explains a high proportion of the variation in the dataset while adhering to statistical assumptions.
