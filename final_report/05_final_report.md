# Seasonal Flight Delays at New York City Airports (2013)

**BAN 5103 — Introduction to Statistics for Business Analytics**

**Final Project Report**

**Team Members:**  
Hyejung Jung, Caleb Ogier, Kira J. Sandys, Diana Navarrete

**December 7, 2026**

---

## 1. Introduction

Flight delays present significant operational challenges for airlines and airports, affecting scheduling efficiency, resource allocation, passenger satisfaction, and operational reliability. Understanding the factors associated with flight delays can help stakeholders identify higher-risk operating conditions and make more informed planning decisions.

This study examines flight arrival delays at three major New York City airports in 2013: Newark Liberty International Airport (EWR), John F. Kennedy International Airport (JFK), and LaGuardia Airport (LGA).

The analysis investigates how seasonal patterns, airline characteristics, scheduled departure time, flight distance, origin airport, and weather conditions are associated with arrival delays.

Using descriptive statistics, exploratory data analysis, hypothesis testing, multiple linear regression, regression diagnostics, and model validation, this study evaluates both the statistical significance and practical relevance of these relationships.

The primary stakeholders are airline operations managers and airport management teams seeking to improve operational awareness, scheduling decisions, and resource planning.

## 2. Data

### 2.1 Data Source

The data were obtained from the publicly available nycflights13 dataset, which contains flight records, hourly weather observations, and airline reference information.

Source: https://nycflights13.tidyverse.org/

Three datasets were used in this study:

| Dataset | Observations | Description |
|---|---:|---|
| Flights | 336,776 | Flight schedules, actual departure and arrival times, delays, carriers, airports, and distances |
| Weather | 26,115 | Hourly weather observations at the three origin airports |
| Airlines | 16 | Airline carrier codes and corresponding airline names |

The unit of analysis is an individual flight departing from EWR, JFK, or LGA during 2013.

### 2.2 Variables

The response variable is arrival delay (arr_delay), measured in minutes. Positive values indicate late arrivals, negative values indicate early arrivals, and zero indicates arrival at the scheduled time.

The explanatory variables include both flight characteristics and weather conditions.

| Variable | Description | Unit or Type |
|---|---|---|
| arr_delay | Arrival delay | Minutes |
| season | Season derived from departure month | Categorical |
| carrier | Airline carrier | Categorical |
| origin | Departure airport | Categorical |
| scheduled_hour | Scheduled departure hour | Hour |
| distance | Flight distance | Miles |
| temp | Temperature | Degrees Fahrenheit |
| humid | Relative humidity | Percentage |
| wind_speed | Wind speed | Miles per hour |
| precip | Precipitation | Inches |
| pressure | Atmospheric pressure | hPa |
| visib | Visibility | Miles |

## 3. Business/Research Problems

The primary research question is:

**How are season, airline, scheduled departure time, flight distance, origin airport, and weather conditions associated with flight arrival delays at major New York City airports?**

To address this question, the study examines the following research problems:

1. Do average arrival delays differ significantly across seasons?
2. How are flight characteristics associated with arrival delays?
3. Do weather conditions provide additional explanatory and predictive information beyond flight characteristics?
4. How reliable are the regression models when evaluated using diagnostic tests, sensitivity analyses, and out-of-sample validation?
5. How can the findings support operational planning and decision-making?

The analysis focuses on identifying historical associations rather than establishing causal relationships.

## 4. Data Preparation and Summary

### 4.1 Data Integration and Cleaning

The original flight dataset contained 336,776 observations. Hourly airport weather records were integrated using origin and time_hour as a composite join key.

A many-to-one join was used to prevent the weather integration process from duplicating flight records. Of the original flights, 335,220 matched an hourly weather record, resulting in a weather match rate of approximately 99.54%.

A total of 9,430 flights with missing arrival delay values were excluded because they could not contribute to analyses of the response variable.

Missing arrival delay values were not automatically interpreted as evidence of flight cancellation or diversion.

The resulting analysis-ready dataset contained 327,346 flights and 34 variables.

| Data Preparation Stage | Observations |
|---|---:|
| Original flight records | 336,776 |
| Flights matched to weather records | 335,220 |
| Flights without matching weather records | 1,556 |
| Flights excluded due to missing arrival delay | 9,430 |
| Cleaned analytical dataset | 327,346 |
| Complete-case regression dataset | 291,140 |

Although most flights matched a weather record, individual weather variables could still contain missing values. Therefore, the regression analysis used a smaller complete-case sample to ensure that both regression models were estimated using the same observations.

### 4.2 Feature Engineering

Season was derived from the departure month using the following definitions:

- Winter: December through February
- Spring: March through May
- Summer: June through August
- Fall: September through November

Scheduled departure hour was derived from the scheduled departure time.

For descriptive analysis, scheduled departure hours were grouped into four periods:

| Departure Period | Scheduled Departure Time |
|---|---|
| Overnight | 00:00–05:59 |
| Morning | 06:00–11:59 |
| Afternoon | 12:00–17:59 |
| Evening | 18:00–23:59 |

The original time_hour variable was used for weather integration. The resulting weather measurements represent hourly airport-level conditions rather than exact weather exposure for individual flights.

Extreme observed arrival delays were retained in the primary analysis because they may represent genuine operational disruptions. Their influence was evaluated separately through sensitivity analysis.

### 4.3 Overall Arrival Delay Distribution

| Measure | Value |
|---|---:|
| Observations | 327,346 |
| Mean arrival delay | 6.90 minutes |
| Median arrival delay | -5.00 minutes |
| Standard deviation | 44.63 minutes |
| Minimum | -86 minutes |
| Maximum | 1,272 minutes |
| Skewness | 3.7168 |
| Flights arriving late (>0 minutes) | 40.63% |
| Flights delayed by more than 15 minutes | 23.71% |
| Flights delayed by more than 60 minutes | 8.49% |
| Flights delayed by more than 120 minutes | 3.07% |

The arrival delay distribution is strongly right-skewed. Although the average arrival delay was 6.90 minutes, the median flight arrived five minutes ahead of schedule.

This difference demonstrates the influence of extreme positive delays on the mean. Therefore, both mean and median arrival delays are considered throughout the descriptive analysis.

### 4.4 Seasonal Patterns

| Season | Flights | Mean Delay (min) | Median Delay (min) | Delay >15 min |
|---|---:|---:|---:|---:|
| Winter | 77,029 | 9.04 | -2 | 26.26% |
| Spring | 83,594 | 6.81 | -5 | 24.23% |
| Summer | 84,124 | 12.99 | -3 | 28.64% |
| Fall | 82,599 | -1.22 | -9 | 15.80% |

Summer experienced the highest average arrival delay, while Fall experienced the lowest. These descriptive differences motivate the formal seasonal hypothesis testing presented in Section 5.

### 4.5 Scheduled Departure Time

| Departure Period | Flights | Mean Delay (min) | Delay >15 min |
|---|---:|---:|---:|
| Overnight | 1,940 | -4.80 | 9.95% |
| Morning | 126,646 | -1.78 | 14.68% |
| Afternoon | 127,017 | 10.43 | 27.09% |
| Evening | 71,743 | 16.27 | 34.06% |

Flights scheduled later in the day generally experienced higher average arrival delays and higher proportions of delays exceeding 15 minutes.

The relatively small number of overnight flights should be considered when comparing departure periods.

### 4.6 Airport, Airline, and Distance Patterns

| Origin Airport | Flights | Mean Delay (min) | Delay >15 min |
|---|---:|---:|---:|
| EWR | 117,127 | 9.11 | 25.59% |
| JFK | 109,079 | 5.55 | 22.97% |
| LGA | 101,140 | 5.78 | 22.36% |

EWR had the highest average arrival delay among the three airports.

Arrival delay also varied across airlines. However, differences in flight volume, routes, operating schedules, and other characteristics limit the interpretation of unadjusted airline comparisons.

Flight distance had a weak negative Pearson correlation with arrival delay (r = -0.0619), suggesting that distance alone explains little of the observed variation.

### 4.7 Weather and Combined Operational Conditions

| Weather Condition | Flights | Mean Delay (min) | Delay >15 min |
|---|---:|---:|---:|
| No precipitation | 304,877 | 5.05 | 22.05% |
| Precipitation | 20,942 | 33.54 | 47.69% |

The precipitation comparison excludes flights with missing precipitation values.

Flights with recorded precipitation experienced substantially higher average arrival delays than flights without precipitation.

![Season and scheduled departure period](../results/figures/integrated_season_departure_heatmap.png)

**Figure 1. Arrival delay by season and scheduled departure period.**

Summer evening flights experienced an average arrival delay of approximately 29.14 minutes. This suggests that combined operating conditions may provide more useful descriptive insights than individual variables considered separately.

![Season and precipitation](../results/figures/integrated_season_precipitation.png)

**Figure 2. Arrival delay by season and precipitation.**

Summer flights with precipitation experienced an average arrival delay of 48.84 minutes, compared with 10.39 minutes for summer flights without precipitation.

These findings are descriptive and unadjusted. Multiple linear regression is subsequently used to examine associations while controlling for other included explanatory variables.

---
## 5. Statistical Analysis

### 5.1 Seasonal Differences in Arrival Delay

#### Hypothesis Testing

Welch's one-way ANOVA was conducted to determine whether mean arrival delays differed significantly across the four seasons.

- Null hypothesis (H₀): μWinter = μSpring = μSummer = μFall
- Alternative hypothesis (H₁): At least one seasonal population mean differs.
- Significance level: α = 0.05

The analysis included all 327,346 cleaned flight observations.

#### Assumption Assessment

| Assumption | Assessment |
|---|---|
| Independence | Potential dependence among flights sharing dates, airports, or weather conditions |
| Normality | D'Agostino's normality test indicated departures from normality |
| Equal variances | Levene's test indicated unequal seasonal variances |

Levene's test produced a statistic of 1,269.42 (p < 0.001), indicating that the equal-variance assumption was not supported. Therefore, Welch's ANOVA was selected instead of the conventional one-way ANOVA.

Although the large seasonal sample sizes help reduce concerns about non-normality, potential dependence between flight observations remains a limitation.

#### ANOVA Results

| Statistic | Result |
|---|---:|
| Sample size | 327,346 |
| Number of groups | 4 |
| Welch's F-statistic | 1,798.18 |
| P-value | <0.001 |
| Eta squared (η²) | 0.0137 |
| Decision | Reject H₀ |

The results provide statistically significant evidence that mean arrival delays differ across seasons.

However, the effect size was small. Season accounted for approximately 1.37% of the observed variation in arrival delays, indicating that seasonal differences alone explain only a limited portion of flight delay variability.

#### Post-hoc Pairwise Comparisons

Six pairwise Welch t-tests were conducted to identify which seasonal means differed. Bonferroni adjustments were applied to control the family-wise error rate at 0.05.

| Comparison | Mean Difference (min) | Bonferroni-Adjusted CI (min) | Adjusted P-value |
|---|---:|---:|---:|
| Winter − Spring | 2.23 | [1.65, 2.81] | <0.001 |
| Winter − Summer | -3.95 | [-4.58, -3.33] | <0.001 |
| Winter − Fall | 10.26 | [9.74, 10.77] | <0.001 |
| Spring − Summer | -6.18 | [-6.81, -5.55] | <0.001 |
| Spring − Fall | 8.03 | [7.51, 8.55] | <0.001 |
| Summer − Fall | 14.21 | [13.64, 14.79] | <0.001 |

All six comparisons remained statistically significant after the Bonferroni adjustment. The confidence intervals were also adjusted to provide at least 95% simultaneous coverage across the six comparisons under the test assumptions.

The largest mean difference was observed between Summer and Fall, with Summer flights experiencing approximately 14.21 additional minutes of arrival delay on average.

These findings establish statistical evidence of seasonal differences but do not demonstrate that season itself causes flight delays. Additional flight and weather characteristics were therefore examined through multiple linear regression.

### 5.2 Multiple Linear Regression

#### Model Specification

Two multiple linear regression models were developed to examine the relationships between flight characteristics, weather conditions, and arrival delays.

| Component | Model 1 | Model 2 |
|---|---|---|
| Scheduled departure hour | Included | Included |
| Flight distance | Included | Included |
| Season | Included | Included |
| Airline carrier | Included | Included |
| Origin airport | Included | Included |
| Temperature | — | Included |
| Humidity | — | Included |
| Wind speed | — | Included |
| Precipitation | — | Included |
| Atmospheric pressure | — | Included |
| Visibility | — | Included |

Both models were estimated using the same 291,140 complete-case observations to ensure a consistent comparison.

Categorical predictors were represented using dummy variables. Winter, American Airlines (AA), and JFK were selected as the reference categories for season, carrier, and origin airport, respectively.

HC3 heteroskedasticity-robust standard errors were used for statistical inference.

#### Overall Model Comparison

| Metric | Model 1: Flight Only | Model 2: Flight + Weather |
|---|---:|---:|
| Observations | 291,140 | 291,140 |
| R-squared | 0.0540 | 0.0797 |
| Adjusted R-squared | 0.0539 | 0.0796 |
| AIC | 2,985,835.2 | 2,977,827.0 |
| BIC | 2,986,078.6 | 2,978,133.8 |

Adding weather variables increased R-squared by 0.0257, equivalent to approximately 2.57 percentage points.

Model 2 also achieved lower AIC and BIC values, indicating improved relative model fit despite the inclusion of additional predictors.

Nevertheless, Model 2 explained only approximately 7.97% of the observed variation in arrival delays. Most delay variability remained unexplained.

#### Flight Characteristics and Seasonal Coefficients

The following table presents selected regression coefficients with HC3-robust 95% confidence intervals.

| Predictor | Model 1 Estimate (95% CI) | Model 2 Estimate (95% CI) | Model 2 P-value |
|---|---:|---:|---:|
| Scheduled departure hour | 1.448 [1.417, 1.479] | 1.555 [1.523, 1.588] | <0.001 |
| Distance (per mile) | -0.00107 [-0.00132, -0.00081] | -0.00104 [-0.00129, -0.00079] | <0.001 |
| Spring vs. Winter | -1.803 [-2.220, -1.387] | -0.322 [-0.792, 0.147] | 0.179 |
| Summer vs. Winter | 4.451 [3.993, 4.909] | 5.893 [5.182, 6.604] | <0.001 |
| Fall vs. Winter | -8.569 [-8.942, -8.196] | -5.848 [-6.320, -5.376] | <0.001 |

All coefficients are interpreted while holding the other included predictors constant.

In Model 2, each additional scheduled departure hour was associated with approximately 1.56 additional minutes of arrival delay.

An additional 100 miles of flight distance was associated with approximately 0.10 fewer minutes of arrival delay, indicating a statistically significant but practically small association.

Compared with Winter, Summer was associated with approximately 5.89 additional minutes of arrival delay, while Fall was associated with approximately 5.85 fewer minutes.

The Spring-Winter difference was not statistically significant after controlling for weather conditions (p = 0.179). This illustrates how adjusted regression results may differ from unadjusted seasonal comparisons.

#### Airline and Origin Airport Associations

Selected airline and airport coefficients from Model 2 are presented below.

| Predictor | Estimate (min) | Robust 95% CI | P-value |
|---|---:|---:|---:|
| AS vs. AA | -12.700 | [-15.299, -10.100] | <0.001 |
| B6 vs. AA | 6.409 | [5.798, 7.020] | <0.001 |
| DL vs. AA | -0.497 | [-1.097, 0.102] | 0.104 |
| EWR vs. JFK | 4.359 | [3.837, 4.881] | <0.001 |
| LGA vs. JFK | 3.124 | [2.684, 3.565] | <0.001 |

The results indicate differences in adjusted arrival delays across selected airlines and origin airports.

For example, flights departing from EWR were associated with approximately 4.36 additional minutes of arrival delay compared with JFK, holding other included predictors constant.

These estimates should not be interpreted as direct measures of airline or airport operational quality because unobserved differences in routes, congestion, scheduling, and operational conditions may influence the results.

#### Weather Coefficients

| Weather Predictor | Estimate per Unit (min) | Robust 95% CI | P-value |
|---|---:|---:|---:|
| Temperature (1°F) | -0.061 | [-0.075, -0.047] | <0.001 |
| Humidity (1 percentage point) | 0.229 | [0.219, 0.240] | <0.001 |
| Wind speed (1 mph) | 0.389 | [0.358, 0.420] | <0.001 |
| Precipitation (1 inch) | 70.584 | [52.508, 88.661] | <0.001 |
| Atmospheric pressure (1 hPa) | -0.416 | [-0.438, -0.393] | <0.001 |
| Visibility (1 mile) | -1.201 | [-1.358, -1.043] | <0.001 |

All six weather coefficients were statistically significant at the individual 0.05 significance level.

To provide more practically interpretable estimates:

- A 0.1-inch increase in precipitation was associated with 7.06 additional minutes of arrival delay.
- A 10-mph increase in wind speed was associated with 3.89 additional minutes.
- A 10-percentage-point increase in humidity was associated with 2.29 additional minutes.
- A one-mile increase in visibility was associated with 1.20 fewer minutes.
- A 10°F increase in temperature was associated with 0.61 fewer minutes.

These results represent adjusted average associations rather than causal effects or guaranteed changes for individual flights.

#### Statistical and Practical Significance

The large sample size allows relatively small associations to achieve statistical significance. Therefore, coefficient magnitudes, confidence intervals, and model performance should be considered alongside p-values.

The reported coefficient p-values are individual tests and have not been adjusted for multiple comparisons.

Overall, weather variables provided additional explanatory information beyond flight characteristics, but the limited R-squared values suggest that many important operational factors remain unobserved.

### 5.3 Regression Diagnostics

Regression diagnostics were conducted to evaluate model assumptions, residual behavior, multicollinearity, and potentially influential observations.

| Diagnostic | Model 1 | Model 2 |
|---|---:|---:|
| Breusch-Pagan LM statistic | 2,071.72 | 2,859.52 |
| Breusch-Pagan p-value | <0.001 | <0.001 |
| Durbin-Watson statistic | 1.45 | 1.50 |
| Maximum VIF | 2.96 | 4.47 |
| Observations with Cook's D > 4/n | 10,777 | 11,599 |
| Maximum Cook's Distance | 0.146708 | 0.120467 |

![Regression diagnostics for Model 1 and Model 2](../results/diagnostics/regression_diagnostics.png)

**Figure 3. Residuals-versus-fitted and normal Q-Q plots for both regression models.**

#### Residual Variance and Model Specification

The residuals-versus-fitted plots show uneven residual dispersion across fitted values, indicating that the constant-variance assumption is not supported.

Both models also exhibit extreme positive residuals, suggesting that they substantially underestimate arrival delays for some flights.

The Breusch-Pagan test confirms evidence of heteroskedasticity in both models (p < 0.001).

HC3 robust standard errors were therefore used to adjust statistical inference for nonconstant error variance. This adjustment does not change the estimated regression coefficients or fitted values.

#### Comparison of Conventional and HC3 Standard Errors

The comparison between conventional OLS and HC3 standard errors illustrates the practical importance of accounting for heteroskedasticity.

| Predictor | Conventional OLS SE | HC3 SE | Percentage Increase |
|---|---:|---:|---:|
| Precipitation | 6.383 | 9.223 | 44.5% |
| Visibility | 0.062 | 0.080 | 29.0% |
| Hawaiian Airlines (HA) | 2.405 | 4.691 | 95.1% |
| Carrier YV | 1.813 | 2.290 | 26.3% |

Percentage increases are calculated using the displayed standard errors.

For precipitation, the HC3 standard error increased by approximately 44.5%, demonstrating that conventional OLS inference may understate uncertainty for some predictors.

Similarly, the standard error for Hawaiian Airlines nearly doubled after applying HC3. Its adjusted coefficient was not statistically significant under HC3 inference (p = 0.315).

All six weather predictors remained statistically significant under HC3 inference (p < 0.001).

These findings demonstrate that accounting for heteroskedasticity can materially affect statistical uncertainty and significance tests, even when regression coefficients and model fit remain unchanged.

However, HC3 does not correct model misspecification, residual dependence, or omitted-variable bias.

#### Normality of Residuals

The normal Q-Q plots show substantial departures from normality, particularly in the upper tail.

Both models exhibit strongly right-skewed residual distributions, reflecting unusually large positive prediction errors. Adding weather variables does not eliminate this pattern.

Although the large sample size supports asymptotic inference under appropriate conditions, the non-normal residual distributions warrant caution when interpreting individual predictions and extreme delay outcomes.

#### Multicollinearity

The maximum variance inflation factor was 2.96 for Model 1 (carrier_EV) and 4.47 for Model 2 (season_Summer).

Both values are below the commonly used screening threshold of 5, suggesting that severe multicollinearity is not evident under the current model specification.

However, this threshold is a practical guideline rather than a definitive statistical test.

#### Independence of Observations

The Durbin-Watson statistics were 1.45 and 1.50 for Models 1 and 2, respectively.

Values below 2 may indicate positive residual autocorrelation when observations have a meaningful ordering. However, these statistics alone do not establish temporal dependence.

Flights may share weather conditions, airport congestion, and operational disruptions. HC3 robust standard errors address heteroskedasticity but do not account for such dependence.

#### Influential Observations

Using Cook's Distance with a screening threshold of 4/n, approximately 3.70% of Model 1 observations and 3.98% of Model 2 observations were flagged as potentially influential.

Neither model had a maximum Cook's Distance exceeding the commonly used reference value of 1.

Nevertheless, flagged observations warrant further investigation. They were retained in the primary analysis because extreme delays may represent genuine operational disruptions.

The separate sensitivity analysis in Section 5.4 evaluates how extreme arrival delays influence the regression results.

#### Diagnostic Conclusion

Adding weather variables improved relative model fit but did not resolve heteroskedasticity, non-normal residuals, or the presence of extreme prediction errors.

Both models are therefore more appropriate for identifying general associations than for providing precise predictions of individual flight delays.

### 5.4 Model Validation and Limitations

#### Missing Data and Potential Selection Bias

Of the 327,346 cleaned flights, 36,206 observations (11.06%) were excluded from the complete-case regression analysis because one or more model variables were missing.

Missing weather information was the primary reason for this reduction. Atmospheric pressure alone contained 36,142 missing observations. Missing values across variables may overlap and should not be added together.

| Measure | Included Flights | Excluded Flights |
|---|---:|---:|
| Observations | 291,140 | 36,206 |
| Mean arrival delay | 4.76 min | 24.07 min |
| Median arrival delay | -6 min | 5 min |
| Arrival delay >15 min | 21.82% | 38.99% |

A Welch two-sample t-test identified a statistically significant difference in mean arrival delays between the included and excluded groups (p < 0.001).

The standardized mean difference was 0.3756, indicating a small-to-moderate difference between the groups.

Excluded flights experienced substantially higher average delays and late-arrival rates. Consequently, the complete-case regression sample may underrepresent flights experiencing more severe delays.

The complete-case approach was retained to ensure a consistent comparison between the two regression models, but potential selection bias remains an important limitation.

#### Outlier Sensitivity Analysis

An IQR-based sensitivity analysis was conducted using the complete-case regression sample.

A total of 23,997 observations (8.24%) were identified as outliers based on arrival delay.

| Measure | Original Sample | Outliers Excluded |
|---|---:|---:|
| Observations | 291,140 | 267,143 |
| Mean arrival delay | 4.76 min | -4.88 min |
| Residual standard deviation | 40.25 min | 19.24 min |
| Scheduled-hour coefficient | 1.56 | 0.51 |
| Precipitation coefficient | 70.58 | 31.26 |

The directions of all 11 selected regression coefficients remained consistent after outlier removal. However, the magnitudes of several coefficients decreased substantially.

The Spring coefficient also became statistically significant in the filtered analysis, despite being insignificant in the original weather-inclusive model.

These findings indicate that extreme delays influence both residual variability and estimated regression relationships.

A separate threshold-based sensitivity analysis was conducted using the full cleaned dataset.

| Scenario | Flights Retained | Mean Arrival Delay |
|---|---:|---:|
| All cleaned flights | 327,346 | 6.90 min |
| Excluding delays >180 min | 323,503 | 4.02 min |
| Excluding delays >120 min | 317,312 | 1.26 min |
| Excluding delays >60 min | 299,557 | -3.71 min |

The overall mean arrival delay decreased substantially as increasingly large positive delays were excluded.

Extreme delays were retained in the primary analysis because they represent observed flight outcomes. The filtered results were used as sensitivity checks rather than replacements for the original data.

#### Out-of-Sample Validation

Predictive performance was evaluated using an approximately 80/20 train-test split grouped by calendar date.

Grouping by date ensured that flights departing on the same calendar date were not divided between the training and test sets.

| Dataset | Observations |
|---|---:|
| Training set | 233,332 |
| Test set | 57,808 |
| Total | 291,140 |

Both models were evaluated using the same test observations and compared with a mean-prediction baseline.

| Model | MAE (min) | RMSE (min) | Test R-squared |
|---|---:|---:|---:|
| Mean baseline | 26.53 | 44.34 | -0.0068 |
| Model 1: Flight Only | 25.93 | 43.01 | 0.0529 |
| Model 2: Flight + Weather | 25.39 | 42.12 | 0.0916 |

Both regression models outperformed the mean baseline.

Compared with Model 1, Model 2 achieved:

- A 2.10% reduction in MAE.
- A 2.06% reduction in RMSE.
- An increase in test R-squared from 0.0529 to 0.0916.

These results demonstrate that weather information provided additional predictive value. However, the improvement was modest, and both models explained less than 10% of arrival delay variation in the test data.

Furthermore, the random date-based split does not establish predictive performance for future years or operating environments.

#### Overall Model Limitations

The principal limitations of the analysis include:

- Potential selection bias arising from missing model variables.
- Sensitivity of regression estimates to extreme arrival delays.
- Heteroskedasticity and non-normal residual distributions.
- Possible dependence among flight observations.
- Limited explanatory and predictive performance.
- Unobserved operational factors, including congestion, aircraft availability, crew scheduling, and air traffic restrictions.
- Limited geographic and temporal coverage.

These limitations do not eliminate the usefulness of the analysis. Rather, they define the appropriate scope of its interpretation.

The models provide evidence of historical associations and general operational risk patterns but should not be treated as causal explanations or highly accurate individual-flight prediction systems.

---
## 6. Recommendation for Stakeholders

The findings provide practical insights for airline operations managers and airport management teams. Although the analysis does not establish causal relationships, the observed patterns can help stakeholders identify higher-risk operating conditions, prioritize resources, and improve operational monitoring.

### 6.1 Prioritize High-Risk Departure Periods

Flights scheduled later in the day generally experienced higher arrival delays. Evening departures averaged 16.27 minutes of arrival delay, compared with -1.78 minutes for morning departures.

After controlling for other flight and weather characteristics, each additional scheduled departure hour was associated with approximately 1.56 additional minutes of arrival delay.

Airline operations managers should consider strengthening operational monitoring during afternoon and evening periods. Potential actions include reviewing aircraft turnaround schedules, staffing availability, schedule buffers, and contingency resources during periods with historically higher delay risks.

These measures should be evaluated before implementation because the analysis does not establish that changing departure schedules will directly reduce delays.

### 6.2 Incorporate Seasonal Risk into Operational Planning

Summer experienced the highest average arrival delay at 12.99 minutes, while Fall experienced the lowest at -1.22 minutes.

Welch's ANOVA confirmed statistically significant differences across seasons. However, season alone accounted for approximately 1.37% of total arrival delay variation.

Stakeholders should incorporate seasonal patterns into staffing plans, scheduling reviews, and operational preparedness. Summer operations may warrant additional attention, particularly during later departure periods and adverse weather conditions.

Season should be treated as one operational risk indicator rather than a standalone explanation of flight delays.

### 6.3 Strengthen Weather-Based Operational Monitoring

Weather variables provided additional explanatory and predictive information beyond flight characteristics.

In Model 2, a 0.1-inch increase in precipitation was associated with approximately 7.06 additional minutes of arrival delay, while a 10-mph increase in wind speed was associated with approximately 3.89 additional minutes, holding other included predictors constant.

Airlines and airport operators should consider incorporating weather forecasts into operational risk dashboards and contingency planning.

Precipitation, wind speed, humidity, and visibility may help identify conditions that warrant closer monitoring and operational preparation.

However, the regression coefficients represent historical associations based on observed weather conditions. Their usefulness for advance operational planning should be evaluated using weather forecasts available before departure.

### 6.4 Improve Data Quality and Monitor Severe Delays

The complete-case regression analysis excluded 11.06% of cleaned flights because of missing model variables.

Excluded flights experienced an average arrival delay of 24.07 minutes, compared with 4.76 minutes among included flights. This difference suggests that incomplete data may disproportionately affect the representation of more severely delayed flights.

Stakeholders should investigate missing weather records, improve data integration, and monitor whether missing observations are associated with adverse weather or operational disruptions.

In addition, severe delays should be monitored separately rather than relying exclusively on average arrival delay.

The following performance indicators are recommended:

| Performance Indicator | Operational Purpose |
|---|---|
| Mean arrival delay | Monitor overall delay performance |
| Median arrival delay | Evaluate typical flight performance |
| Percentage of flights delayed by more than 15 minutes | Monitor recurring delay risks |
| Percentage of flights delayed by more than 60 minutes | Identify severe operational disruptions |
| Weather-data completeness | Monitor data reliability and potential selection bias |
| Delay performance by season, airport, and departure period | Identify higher-risk operating conditions |

Monitoring these indicators together can provide a more comprehensive understanding of operational performance and extreme delay risks.

### 6.5 Use Regression as a Decision-Support Tool

Although Model 2 performed better than Model 1, its predictive improvement was modest.

The weather-inclusive model achieved an out-of-sample MAE of 25.39 minutes, RMSE of 42.12 minutes, and test R-squared of 0.0916.

Given these limitations, the model should not be used as a standalone system for predicting individual flight delays or making automated scheduling decisions.

Instead, it can support exploratory risk assessment, identify relevant operational patterns, and guide further investigation alongside operational expertise and additional data.

### 6.6 Summary of Recommended Actions

| Key Finding | Recommended Action | Primary Stakeholder |
|---|---|---|
| Higher delays during afternoon and evening periods | Review staffing, turnaround schedules, and operational buffers | Airline operations managers |
| Higher average delays during Summer | Incorporate seasonal risk into resource planning | Airlines and airport management |
| Associations between adverse weather and arrival delays | Integrate weather forecasts into operational monitoring | Operations and dispatch teams |
| Higher delays among excluded observations | Improve weather-data completeness and investigate missingness | Data and analytics teams |
| Sensitivity to extreme delays | Monitor severe delays separately from average performance | Operations managers |
| Limited regression predictive performance | Use regression for decision support rather than automated individual-flight prediction | Analytics and planning teams |

These recommendations are intended to guide operational investigation and planning. Their effectiveness should be evaluated using additional data and appropriate operational performance measures before widespread implementation.

---

## 7. Generalization and Future Directions

### 7.1 Generalizability of Findings

This study is based on flights departing from EWR, JFK, and LGA during 2013.

The findings therefore reflect the geographic, temporal, and operational characteristics of this specific dataset.

Airline scheduling practices, airport infrastructure, traffic volume, weather patterns, and operational technologies may have changed since 2013. Consequently, the estimated relationships should not be assumed to represent current airline operations or other geographic regions.

The regression results also apply primarily to the complete-case sample. Because excluded observations experienced substantially higher average delays, the findings may not fully represent flights affected by severe disruptions.

Nevertheless, the analytical framework can be adapted to other airports, airlines, and time periods. The combination of descriptive analysis, hypothesis testing, regression diagnostics, and model validation provides a systematic approach for investigating flight delay patterns.

### 7.2 Expand Geographic and Temporal Coverage

Future research should include additional years and airports to determine whether the observed relationships remain consistent across different operating environments.

More recent data would help assess whether changes in airline scheduling, airport infrastructure, and operational practices affect the findings.

Including airports with different traffic volumes, geographic locations, and weather conditions would also provide a stronger basis for evaluating external validity.

### 7.3 Incorporate Additional Operational Variables

The current regression models explain only a limited proportion of arrival delay variation, suggesting that important operational factors remain unobserved.

Future studies could incorporate additional variables such as:

- Aircraft turnaround times and previous-flight delays
- Airport congestion and traffic volume
- Crew availability and scheduling
- Air traffic control restrictions
- Aircraft maintenance and operational disruptions
- Destination-airport weather conditions

These variables may improve explanatory and predictive performance.

However, their availability and timing should be evaluated carefully. Variables used for advance prediction must be available at the intended prediction time to avoid information leakage.

### 7.4 Improve Statistical Modeling

Future research should investigate nonlinear relationships and interactions among flight and weather characteristics.

For example, the association between precipitation and arrival delay may vary across seasons, airports, or departure periods.

Alternative modeling approaches could include:

- Regression models with interaction terms
- Nonlinear regression models
- Quantile regression
- Classification models for severe-delay probability
- Models that account for grouped or correlated flight observations

Quantile regression may be particularly useful for examining how explanatory variables relate to different parts of the arrival delay distribution rather than focusing exclusively on the conditional mean.

Models designed to estimate severe-delay probabilities could also provide operational insights that are not captured by average-delay regression.

Because flights may share weather conditions and operational disruptions, future studies should consider clustered standard errors or other methods that account for dependence between observations.

### 7.5 Address Missing Data and Strengthen Validation

The differences between included and excluded flights indicate that missing data should receive additional attention in future research.

Potential improvements include investigating missing-data mechanisms, evaluating appropriate imputation methods, and conducting additional sensitivity analyses.

Future validation should also incorporate chronological train-test splits and independent datasets from later years.

Although the current date-grouped train-test split reduces overlap between flights departing on the same date, it does not establish predictive performance for future operating periods.

External validation would provide stronger evidence regarding model reliability, generalizability, and practical usefulness.

---

## 8. Conclusions

This study examined how seasonal patterns, airline characteristics, scheduled departure time, flight distance, origin airport, and weather conditions were associated with arrival delays at three major New York City airports in 2013.

The original dataset contained 336,776 flight records. After excluding observations with missing arrival delay values, 327,346 flights were available for descriptive analysis and seasonal hypothesis testing. A complete-case sample of 291,140 flights was used for regression analysis.

The descriptive analysis identified substantial differences in arrival delays across seasons, departure periods, airports, and weather conditions. Summer and evening departures generally experienced higher average delays, while flights with recorded precipitation experienced substantially higher average delays than flights without precipitation.

Welch's one-way ANOVA confirmed statistically significant differences in mean arrival delays across seasons (F = 1,798.18, p < 0.001). All six seasonal pairwise comparisons remained statistically significant after Bonferroni adjustment.

However, the seasonal effect size was small (η² = 0.0137), indicating that season alone explained approximately 1.37% of observed arrival delay variation.

Multiple linear regression provided additional insights into the associations between flight characteristics, weather conditions, and arrival delays.

Adding weather variables increased in-sample R-squared from 0.0540 to 0.0797. Several weather characteristics, including precipitation, wind speed, humidity, and visibility, were statistically associated with arrival delays after controlling for other included predictors.

Regression diagnostics identified heteroskedasticity, substantial departures from residual normality, potentially influential observations, and possible dependence between flights.

HC3 robust standard errors were used to address heteroskedasticity, while sensitivity analyses demonstrated that extreme delays affected coefficient magnitudes and residual variability.

Out-of-sample validation showed that the weather-inclusive model outperformed both the flight-only model and the mean-prediction baseline. Nevertheless, its test R-squared of 0.0916 and RMSE of 42.12 minutes demonstrated substantial remaining prediction uncertainty.

Missing data also represented an important limitation. Flights excluded from the complete-case regression sample experienced substantially higher average arrival delays, suggesting potential selection bias.

Overall, the findings demonstrate that flight and weather characteristics provide useful information for understanding historical arrival delay patterns, but they explain only a limited proportion of total delay variation.

The primary value of this analysis is therefore to support operational awareness, identify higher-risk conditions, and guide improvements in data collection and resource planning rather than to provide precise predictions of individual flight delays.

Future research incorporating more recent data, additional operational variables, improved missing-data methods, and alternative statistical models may provide stronger explanatory and predictive performance.

---

## References

Wickham, H. (n.d.). *nycflights13: Flights that departed NYC in 2013*. https://nycflights13.tidyverse.org/

Bureau of Transportation Statistics. (n.d.). *Airline on-time performance data*. U.S. Department of Transportation. https://www.transtats.bts.gov/

SciPy Developers. (n.d.). *SciPy statistical functions documentation*. https://docs.scipy.org/doc/scipy/reference/stats.html

Statsmodels Developers. (n.d.). *Statsmodels documentation*. https://www.statsmodels.org/stable/index.html

Scikit-learn Developers. (n.d.). *Scikit-learn documentation*. https://scikit-learn.org/stable/

## Reproducibility and Supporting Materials

The data preparation procedures, exploratory analyses, statistical models, diagnostic results, and validation procedures are documented in the project GitHub repository.

**Project Repository:**  
https://github.com/Jade-Jung/BAN5103-Flight-Delay-Analysis

| Supporting Notebook | Purpose |
|---|---|
| 01_data_acquisition.ipynb | Data acquisition |
| 02_data_profiling.ipynb | Initial data profiling |
| 03_data_cleaning.ipynb | Data integration and cleaning |
| 04_summary_statstics.ipynb | Descriptive statistics |
| 05_EDA_Visualization notebooks | Exploratory data analysis and visualization |
| 06_Data_Quality_Documentation.ipynb | Data quality assessment |
| 07_Final_Report_Revised.ipynb | Preliminary analytical report |
| milestone4_statistical_analysis/01_seasonal_anova.ipynb | Seasonal hypothesis testing |
| milestone4_statistical_analysis/02_flight_only_regression.ipynb | Flight-only regression |
| milestone4_statistical_analysis/03_weather_regression.ipynb | Weather-inclusive regression |
| milestone4_statistical_analysis/04_model_validation.ipynb | Sensitivity analysis and model validation |
| results/Regression_Diagnostics.ipynb | Regression assumption assessment and diagnostic plots |