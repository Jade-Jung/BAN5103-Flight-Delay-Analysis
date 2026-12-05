# 2. Regression Diagnostics and HC3 Inference

## 2.1 Regression Assumptions and Diagnostic Results

Model 1 (No Weather) and Model 2 (With Weather) were estimated using OLS on 29,140 flights. This sample drops 36,206 flights (11.06%) from 327,346 cleaned flights as a result of missing weather values.

| Metric | Model 1 (No Weather) | Model 2 (With Weather) | Assessment |
| :--- | ---: | ---: | :--- |
| Sample size | 291,140 | 291,140 | Same complete sample |
| Predictors | 22 | 28 | Adds 6 weather terms |
| R-squared | 0.0540 | 0.0797 | Gains 2.57 percentage points |
| Adjusted R-squared | 0.0539 | 0.0796 | Gains 2.57 percentage points |
| AIC | 2,985,835.2 | 2,977,827.0 | Drops by 8,008.2 |
| BIC | 2,986,078.6 | 2,978,133.8 | Drops by 7,944.8 |
| Breusch-Pagan LM | 2,071.72 | 2,859.52 | Significant (p < 0.001), unequal variance |
| Durbin-Watson | 1.45 | 1.50 | Below 2.0, positive serial correlation |
| Highest VIF | 5.04 (carrier_UA) | 5.04 (carrier_UA) | Near 5.0 for carrier_UA, others lower |
| Cook's distance > 4/n | 10,777 | 11,599 | High-influence rows from extreme delays |
| Max Cook's distance | 0.146708 | 0.120467 | Driven by severe multi-hour delays |

### Residuals vs. Fitted and Normal Q-Q Diagnostics (n = 291,140)

![Regression Diagnostics Grid](../results/diagnostics/regression_diagnostics.png)

### Linearity

Arrival delay was modeled as a linear function of flight and weather features. Weather variables add fit, but over 92% of variance remians unexplained. Sharp delay spikes in rain or fog fit a straight line poorly. 

### Homoskedasticity

Breusch-Pagan tests show non-constant error variance in both models. Model 1: LM = 2,071.72 ($ p < 0.0001$). Model 2: LM = 2,859.52 ($p < 0.001$). Residual vs. Fitted plots show wider vertical spread at higher predicted delays.

### Normality

Normal Q-Q plots bend sharply up on the right tail for both models, and extreme delays create strong right skew and heavy tails. The large sample size (n = 291,140) supports asymptotic inference, yet tail errors depart from normal values.

### Independence

Durbin-Watson equals 1.45 for Model 1 and 1.50 for Model 2 values below 2.0 point to positive serial correlation across rows meaning flights on the same day, bank, or weather wave share delay risk.

### Multicollinearity and Influence

Carrier_UA shows the top VIF at 5.04 in both models, while other terms stay lower. Cook's distance exceeds 4/n for 10,777 flights in Model 1 (max 0.146708) and 11,599 flights in Model 2 (max 0.120467). These rows are kept as they reflect true delay events. 

## 2.2 Use of HC3 Robust Standard Errors

Breusch-Pagan tests confirm heteroskedasticity ($p < 0.001$) in both models. Unequal error variance biases standard OLS errors. T-statistics and confidence intervals lose accuracy when variance shifts across fitted values.

HC3 scales squared residuals $e_i^2$ by $1 / (1 - h_{ii})^2$ using leverage $h_{ii}$, giving stranger protection in finite samples than basic ribust errors.

HC3 updates standard errors, t-statistics, confidence intervals, and p-values, while coefficients, fitted values, and R-squared stay the same. HC3 fixes heteroskedasticity inference only, and does not fix serial correlation across rows or missing operational factors.

### Model 1 (No weather, n = 291,140) - HC3 Inference Summary

| Predictor | Coefficient | HC3 Std. Error | HC3 t-stat | HC3 p-value | 95% Confidence Interval |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `const` | -17.4458 | 0.402 | -43.412 | < 0.001 | [-18.233, -16.658] |
| `scheduled_hour` | 1.4484 | 0.016 | 91.942 | < 0.001 | [1.417, 1.479] |
| `distance` | -0.0011 | 0.000 | -8.255 | < 0.001 | [-0.001, -0.001] |
| `season_Spring` | -1.8034 | 0.212 | -8.493 | < 0.001 | [-2.220, -1.387] |
| `season_Summer` | 4.4513 | 0.234 | 19.052 | < 0.001 | [3.993, 4.909] |
| `season_Fall` | -8.5689 | 0.190 | -44.998 | < 0.001 | [-8.942, -8.196] |
| `carrier_AS` | -11.5195 | 1.372 | -8.398 | < 0.001 | [-14.208, -8.831] |
| `carrier_B6` | 6.6623 | 0.316 | 21.104 | < 0.001 | [6.044, 7.281] |
| `carrier_DL` | -0.4590 | 0.309 | -1.486 | 0.137 | [-1.065, 0.147] |
| `carrier_EV` | 11.5102 | 0.375 | 30.709 | < 0.001 | [10.776, 12.245] |
| `carrier_F9` | 19.4538 | 2.540 | 7.659 | < 0.001 | [14.476, 24.432] |
| `carrier_FL` | 15.3394 | 0.958 | 16.005 | < 0.001 | [13.461, 17.218] |
| `carrier_HA` | 2.9292 | 4.670 | 0.627 | 0.530 | [-6.223, 12.082] |
| `carrier_MQ` | 7.6321 | 0.374 | 20.420 | < 0.001 | [6.900, 8.365] |
| `carrier_OO` | 6.6238 | 8.438 | 0.785 | 0.432 | [-9.915, 23.162] |
| `carrier_UA` | 1.6681 | 0.344 | 4.843 | < 0.001 | [0.993, 2.343] |
| `carrier_US` | 0.9826 | 0.348 | 2.825 | 0.005 | [0.301, 1.664] |
| `carrier_VX` | 3.1884 | 0.768 | 4.154 | < 0.001 | [1.684, 4.693] |
| `carrier_WN` | 7.3216 | 0.489 | 14.983 | < 0.001 | [6.364, 8.279] |
| `carrier_YV` | 9.8434 | 2.340 | 4.206 | < 0.001 | [5.257, 14.430] |
| `carrier_9E` | 2.7119 | 0.455 | 5.959 | < 0.001 | [1.820, 3.604] |
| `origin_LGA` | 1.2243 | 0.226 | 5.420 | < 0.001 | [0.782, 1.667] |
| `origin_EWR` | 2.6467 | 0.267 | 9.902 | < 0.001 | [2.123, 3.171] |

### Model 2 (With Weather, n = 291,140) - OLS vs. HC3 Comparison

| Predictor | Coefficient | OLS Std. Error | HC3 Std. Error | HC3 t-stat | HC3 p-value | HC3 95% CI |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `const` | 399.6132 | 11.682 | 11.876 | 33.650 | < 0.001 | [376.337, 422.889] |
| `scheduled_hour` | 1.5554 | 0.017 | 0.017 | 92.622 | < 0.001 | [1.523, 1.588] |
| `distance` | -0.0010 | 0.000 | 0.000 | -8.173 | < 0.001 | [-0.001, -0.001] |
| `temp` | -0.0607 | 0.007 | 0.007 | -8.476 | < 0.001 | [-0.075, -0.047] |
| `humid` | 0.2292 | 0.005 | 0.005 | 42.166 | < 0.001 | [0.219, 0.240] |
| `wind_speed` | 0.3887 | 0.015 | 0.016 | 24.538 | < 0.001 | [0.358, 0.420] |
| `precip` | 70.5843 | 6.383 | 9.223 | 7.653 | < 0.001 | [52.508, 88.661] |
| `pressure` | -0.4159 | 0.011 | 0.011 | -36.225 | < 0.001 | [-0.438, -0.393] |
| `visib` | -1.2008 | 0.062 | 0.080 | -14.941 | < 0.001 | [-1.358, -1.043] |
| `season_Spring` | -0.3224 | 0.244 | 0.240 | -1.345 | 0.179 | [-0.792, 0.147] |
| `season_Summer` | 5.8931 | 0.361 | 0.363 | 16.241 | < 0.001 | [5.182, 6.604] |
| `season_Fall` | -5.8480 | 0.267 | 0.241 | -24.297 | < 0.001 | [-6.320, -5.376] |
| `carrier_AS` | -12.6999 | 1.644 | 1.326 | -9.576 | < 0.001 | [-15.299, -10.100] |
| `carrier_B6` | 6.4088 | 0.316 | 0.312 | 20.567 | < 0.001 | [5.798, 7.020] |
| `carrier_DL` | -0.4973 | 0.309 | 0.306 | -1.626 | 0.104 | [-1.097, 0.102] |
| `carrier_EV` | 11.5968 | 0.353 | 0.370 | 31.332 | < 0.001 | [10.871, 12.322] |
| `carrier_F9` | 19.7882 | 1.673 | 2.521 | 7.850 | < 0.001 | [14.847, 24.729] |
| `carrier_FL` | 15.4016 | 0.803 | 0.939 | 16.402 | < 0.001 | [13.561, 17.242] |
| `carrier_HA` | 4.7151 | 2.405 | 4.691 | 1.005 | 0.315 | [-4.479, 13.909] |
| `carrier_MQ` | 7.8652 | 0.373 | 0.370 | 21.283 | < 0.001 | [7.141, 8.589] |
| `carrier_OO` | 6.6147 | 7.752 | 8.321 | 0.795 | 0.427 | [-9.694, 22.924] |
| `carrier_UA` | 1.5253 | 0.333 | 0.341 | 4.475 | < 0.001 | [0.857, 2.193] |
| `carrier_US` | 0.9976 | 0.400 | 0.343 | 2.905 | 0.004 | [0.325, 1.671] |
| `carrier_VX` | 3.5659 | 0.664 | 0.762 | 4.681 | < 0.001 | [2.073, 5.059] |
| `carrier_WN` | 7.2761 | 0.469 | 0.481 | 15.141 | < 0.001 | [6.334, 8.218] |
| `carrier_YV` | 10.3915 | 1.813 | 2.290 | 4.537 | < 0.001 | [5.902, 14.881] |
| `carrier_9E` | 2.8432 | 0.429 | 0.447 | 6.364 | < 0.001 | [1.968, 3.719] |
| `origin_LGA` | 3.1243 | 0.228 | 0.225 | 13.898 | < 0.001 | [2.684, 3.565] |
| `origin_EWR` | 4.3589 | 0.256 | 0.266 | 16.363 | < 0.001 | [3.837, 4.881] |

### Key HC3 Findings

* All six weather predictors remain highly significant under HC3 sstandard errors ($p < 0.001$)
* Non-significant terms stay unchanged: `season_Spring` ($p = 0.179$), `carrier_DL` ($p = 0.104$), and `carrier_OO` ($p = 0.427$) do not show meaningful difference from their reference groups ('Winter' and 'AA').
* Hawaiian Airlines ('carrier_HA') shifts from bederlinesignificance under standard OLS ($t = 1.96, p = 0.005$) to non-significant under HC3 ($t = 1.005, p = 0.315$) as its standard error nearly doubles from 2.405 to 4.691.
* HC3 standard errors expand substantially for predictors which are assosicated with extreme delay spikes , including 'precip' rising 44.5% from 6.38 to 9.223 and 'carrier_YV' rising 26.3% from 1.813 to 2.290.
* Applying HC3 adjusts standard erros and F statistics (Model 1 F = 707.1, Model 2 F = 681.7, both $p < 0.001$) but leaves point estimates and $R^2$ (0.0540 and 0.0797) identical.

### Remaining Caveats

Because HC3 handles heterskedasticity only and Durbin-Watson statistics remain below 2.0 (1.45 in Model 1 and 1.50 in Model 2),positive serial correlation across consecutive flights and missing operational variables remain unaddressed and are evaluated in section 3. 
