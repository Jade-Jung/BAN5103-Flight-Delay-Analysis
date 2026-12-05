# 2. Regression Diagnostics

## 2.1 Diagnostic Overview

Regression diagnostics were conducted for both the flight-only model (Model 1) and the flight-plus-weather model (Model 2) using the same complete-case sample of 291,140 flights. The purpose was to evaluate regression assumptions, identify potential model limitations, and assess the reliability of statistical inference.

| Diagnostic | Model 1 | Model 2 |
|---|---:|---:|
| Observations | 291,140 | 291,140 |
| R-squared | 0.0540 | 0.0797 |
| Adjusted R-squared | 0.0539 | 0.0796 |
| AIC | 2,985,835.2 | 2,977,827.0 |
| BIC | 2,986,078.6 | 2,978,133.8 |
| Breusch-Pagan LM statistic | 2,071.72 | 2,859.52 |
| Breusch-Pagan p-value | <0.001 | <0.001 |
| Durbin-Watson statistic | 1.45 | 1.50 |
| Maximum VIF | 2.96 (carrier_EV) | 4.47 (season_Summer) |
| Cook's D > 4/n | 10,777 | 11,599 |
| Maximum Cook's D | 0.146708 | 0.120467 |

Model 2 achieved higher R-squared and adjusted R-squared values, along with lower AIC and BIC values. These results favor the weather-inclusive model in terms of relative model fit, although its overall explanatory power remains limited.

## 2.2 Residual Analysis and Heteroskedasticity

![Regression diagnostic plots for both models](../results/diagnostics/regression_diagnostics.png)

*Figure: Residuals versus fitted values and normal Q-Q plots for Model 1 and Model 2.*

The residuals-versus-fitted plots show that residual variability is not constant across fitted arrival delay values. Both models exhibit uneven residual dispersion and several extreme positive residuals, indicating that the models substantially underestimate arrival delays for some flights.

The Breusch-Pagan test provides additional evidence of heteroskedasticity in both models (p < 0.001). Therefore, the assumption of constant error variance is not supported.

HC3 heteroskedasticity-robust standard errors were used for regression inference to address nonconstant error variance. This adjustment affects standard errors, confidence intervals, and significance tests without changing the estimated regression coefficients or fitted values.

### Comparison of Conventional OLS and HC3 Standard Errors

The following comparison illustrates how HC3 robust standard errors affect statistical inference in Model 2.

| Predictor | OLS SE | HC3 SE | Percentage Increase |
|---|---:|---:|---:|
| Precipitation | 6.383 | 9.223 | 44.5% |
| Visibility | 0.062 | 0.080 | 29.0% |
| Hawaiian Airlines (HA) | 2.405 | 4.691 | 95.1% |
| Carrier YV | 1.813 | 2.290 | 26.3% |

Percentage increases are calculated using the displayed standard errors.

The HC3 standard error for precipitation increased by approximately 44.5%, while the standard error for Hawaiian Airlines nearly doubled.

The Hawaiian Airlines coefficient was not statistically significant under HC3 inference (p = 0.315). All six weather predictors remained statistically significant (p < 0.001).

HC3 adjusts standard errors, test statistics, confidence intervals, and p-values without changing regression coefficients, fitted values, or R-squared.

However, HC3 does not address residual dependence, omitted-variable bias, or model misspecification.

For detailed coefficient estimates and confidence intervals, see the regression analysis notebooks and Section 1 of the final report materials.

## 2.3 Normality of Residuals

The normal Q-Q plots show substantial departures from the theoretical normal distribution, particularly in the upper tail. Both models exhibit strongly right-skewed residual distributions, reflecting the presence of unusually large positive prediction errors.

Adding weather variables does not eliminate this pattern. Although the large sample size supports asymptotic statistical inference under appropriate conditions, the non-normal residual distributions warrant caution when interpreting individual predictions and extreme delay outcomes.

## 2.4 Multicollinearity

Variance inflation factors (VIFs) were calculated to assess potential multicollinearity among the explanatory variables.

The maximum VIF was 2.96 for Model 1 and 4.47 for Model 2. Both values are below the commonly used screening threshold of 5, suggesting that severe multicollinearity is not evident under the current model specification.

However, this threshold is a practical guideline rather than a definitive statistical test. Some relationships among seasonal and weather-related predictors may still exist.

## 2.5 Independence of Residuals

The Durbin-Watson statistics were 1.45 for Model 1 and 1.50 for Model 2. Values below 2 may indicate positive residual autocorrelation under a meaningful observation ordering.

However, these results alone do not establish temporal autocorrelation because the interpretation depends on how observations are ordered. Flights may also share weather conditions, airport congestion, and operational disruptions.

HC3 robust standard errors address heteroskedasticity but do not account for dependence between observations. This remains a limitation of the current analysis.

## 2.6 Influential Observations

Cook's Distance was used to identify potentially influential observations. Using the screening threshold of 4/n, 10,777 observations in Model 1 and 11,599 observations in Model 2 were flagged.

These represent approximately 3.70% and 3.98% of the complete-case sample, respectively. The maximum Cook's Distance values were 0.146708 and 0.120467.

Although neither maximum exceeds the commonly used reference value of 1, observations exceeding 4/n may still warrant further investigation. These observations were not automatically removed because extreme flight delays may represent genuine operational disruptions.

The separate outlier sensitivity analysis provides further evidence of how extreme delays affect regression estimates and residual variability.

## 2.7 Overall Diagnostic Conclusion

The diagnostic results indicate that both regression models have important limitations, including heteroskedasticity, non-normal residuals, potentially influential observations, and possible dependence between flights.

Although adding weather variables improves relative model fit, it does not resolve the underlying residual distribution and variance issues.

The regression models are therefore more appropriate for identifying general associations and supporting operational insights than for providing precise predictions of individual flight delays. HC3 robust standard errors and sensitivity analyses improve the reliability and transparency of the statistical interpretation, but they do not eliminate all model limitations.
