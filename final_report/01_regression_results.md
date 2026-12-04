# 1. Regression Results and Interpretation

## 1.1 Model Overview

The outcome in both models is arrival delay in minutes. Model 1 includes scheduled departure hour, distance, season, airline, and origin airport. Model 2 adds temperature, humidity, wind speed, precipitation, atmospheric pressure, and visibility.

For a fair comparison, both models use the same 291,140 complete-case flights. The reference categories are Winter for season, American Airlines (AA) for carrier, and JFK for origin. All estimates below are adjusted for the other predictors in the relevant model. They describe associations and should not be interpreted as causal effects.

## 1.2 Overall Model Comparison

| Model | Flights | R-squared | Adjusted R-squared |
|---|---:|---:|---:|
| Model 1: flight characteristics | 291,140 | 0.0540 | 0.0539 |
| Model 2: flight characteristics plus weather | 291,140 | 0.0797 | 0.0796 |

Adding the weather variables increased R-squared by 0.0257, or about 2.57 percentage points. In this sample, Model 2 accounts for about 8.0% of the variation in arrival delay, compared with about 5.4% for Model 1. This is a measurable in-sample improvement, but most variation in delay remains unexplained. The out-of-sample comparison in the validation section also favors Model 2, with modestly lower prediction errors.

## 1.3 Key Coefficients

The table gives coefficient estimates in minutes, with HC3-robust 95% confidence intervals and p-values. A confidence interval that excludes zero corresponds to statistical significance at the 0.05 level.

| Predictor | Model 1 estimate (95% CI) | Model 1 p-value | Model 2 estimate (95% CI) | Model 2 p-value |
|---|---:|---:|---:|---:|
| Scheduled departure hour, per hour | 1.448 (1.417, 1.479) | <0.001 | 1.555 (1.523, 1.588) | <0.001 |
| Distance, per mile | -0.00107 (-0.00132, -0.00081) | <0.001 | -0.00104 (-0.00129, -0.00079) | <0.001 |
| Spring, relative to Winter | -1.803 (-2.220, -1.387) | <0.001 | -0.322 (-0.792, 0.147) | 0.179 |
| Summer, relative to Winter | 4.451 (3.993, 4.909) | <0.001 | 5.893 (5.182, 6.604) | <0.001 |
| Fall, relative to Winter | -8.569 (-8.942, -8.196) | <0.001 | -5.848 (-6.320, -5.376) | <0.001 |

After weather is controlled for, the Spring estimate is small and its confidence interval includes zero. The data therefore do not provide evidence of a Spring-Winter difference at the 0.05 level in Model 2. Summer is associated with higher delays than Winter, while Fall is associated with lower delays than Winter in both models.

For categorical predictors in Model 2, the airline estimates compare each carrier with AA, and airport estimates compare each origin with JFK. For example, the AS coefficient is -12.700 minutes (95% CI: -15.299 to -10.100, p < 0.001), while the B6 coefficient is +6.409 minutes (95% CI: 5.798 to 7.020, p < 0.001). The DL estimate is not statistically significant (-0.497 minutes, 95% CI: -1.097 to 0.102, p = 0.104). Compared with JFK, EWR is associated with +4.359 minutes (95% CI: 3.837 to 4.881) and LGA with +3.124 minutes (95% CI: 2.684 to 3.565); both airport estimates have p < 0.001. The full coefficient table is available in the weather-regression notebook.

### Model 2 Weather Coefficients

| Weather predictor | Estimate per unit (95% CI), minutes | P-value |
|---|---:|---:|
| Temperature, per 1°F | -0.061 (-0.075, -0.047) | <0.001 |
| Humidity, per percentage point | 0.229 (0.219, 0.240) | <0.001 |
| Wind speed, per 1 mph | 0.389 (0.358, 0.420) | <0.001 |
| Precipitation, per 1 inch | 70.584 (52.508, 88.661) | <0.001 |
| Atmospheric pressure, per 1 hPa | -0.416 (-0.438, -0.393) | <0.001 |
| Visibility, per 1 mile | -1.201 (-1.358, -1.043) | <0.001 |

To put the scales in context, a 10 mph increase in wind speed is associated with about 3.89 additional minutes of arrival delay (95% CI: 3.58 to 4.20). A 0.1-inch increase in precipitation is associated with about 7.06 additional minutes (95% CI: 5.25 to 8.87). A 10-percentage-point increase in humidity is associated with about 2.29 additional minutes (95% CI: 2.19 to 2.40). These are average adjusted associations, not guaranteed changes for an individual flight.

All six weather coefficients have confidence intervals that exclude zero in this sample. Their small p-values indicate statistical evidence of association, but do not by themselves show that the effects are large or operationally important. For example, the temperature estimate is statistically significant but modest in size: a 10°F increase corresponds to about 0.61 fewer minutes on average (95% CI: 0.47 to 0.75 fewer minutes).

## 1.4 Interpretation and Caveats

The estimates use HC3 heteroskedasticity-robust standard errors because the model diagnostics found nonconstant residual variance. This affects confidence intervals and p-values, not the fitted coefficients or R-squared values. The reported coefficient p-values are individual, unadjusted tests across many predictors. The large sample also means small associations can be statistically significant, so effect size and confidence-interval width matter alongside p-values.

The complete-case analysis excludes 36,206 otherwise-cleaned flights because one or more model variables were missing. Those excluded flights had higher average arrival delays than the included flights, so selection bias is possible. The models explain a limited share of delay variation and should be viewed as summaries of associations, not causal explanations or highly precise predictions. See [03_validation_limitations.md](03_validation_limitations.md) for missing-data, outlier-sensitivity, and out-of-sample results.
