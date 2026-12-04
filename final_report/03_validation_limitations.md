# 3. Model Validation and Limitations

## 3.1 Missing Data and Potential Selection Bias

The original dataset contained 336,776 flights. After excluding 9,430 flights with missing arrival delay, 327,346 observations remained in the cleaned dataset.

For the comparison between the flight-only model and the flight-plus-weather model, a complete-case approach was used. This required non-missing values for all variables included in the analysis. The resulting sample contained 291,140 flights, meaning 36,206 observations (11.06%) were excluded.

Missing weather information was the main reason for this reduction. Pressure had 36,142 missing observations, while the other weather variables generally had approximately 1,500 to 1,600 missing values each. Because missing values can overlap across variables, these counts should not be added together.

The excluded flights differed noticeably from those retained in the analysis:

| Measure | Included Flights | Excluded Flights |
|---|---:|---:|
| Average arrival delay | 4.76 min | 24.07 min |
| Median arrival delay | -6 min | 5 min |
| Late arrival rate (>15 min) | 21.82% | 38.99% |

A Welch t-test found a statistically significant difference in arrival delays between the two groups (p < 0.001). The standardized mean difference was 0.3756, indicating a moderate difference between the groups.

These results suggest potential selection bias. Flights with missing information were more likely to experience longer delays, meaning the complete-case sample may underrepresent more delayed flights. This could affect how well the results represent all cleaned flights. The complete-case approach was retained so both regression models could be compared using the same observations, but this limitation should be considered when interpreting the findings.

## 3.2 Outlier Sensitivity

An IQR-based sensitivity analysis was conducted to evaluate how extreme arrival delays influenced the regression results. Using the complete-case sample, 23,997 observations (8.24%) were identified as outliers.

After removing these observations, the average arrival delay changed from 4.76 to -4.88 minutes, while the residual standard deviation decreased from 40.25 to 19.24 minutes. This shows that extreme delays have a substantial influence on the distribution of arrival delays and the variability of the regression residuals.

The direction of all 11 selected regression coefficients remained consistent after removing the outliers, although most coefficient magnitudes decreased. For example, the scheduled-hour coefficient decreased from 1.56 to 0.51, while the precipitation coefficient decreased from 70.58 to 31.26. Spring also became statistically significant in the filtered analysis, even though it was not statistically significant in the original analysis.

A separate threshold-based sensitivity analysis examined the effect of excluding increasingly large positive delays on the overall average arrival delay. This analysis used all cleaned flights rather than the complete-case regression sample.

| Scenario | Flights Retained | Mean Arrival Delay |
|---|---:|---:|
| All cleaned flights | 327,346 | 6.90 min |
| Excluding delays >180 min | 323,503 | 4.02 min |
| Excluding delays >120 min | 317,312 | 1.26 min |
| Excluding delays >60 min | 299,557 | -3.71 min |

Both analyses demonstrate that extreme positive delays influence the results. The IQR analysis shows changes in regression coefficients and residual variability, while the threshold analysis shows how extreme delays affect the overall mean.

Extreme delays were retained in the main analysis because they represent actual flight outcomes. The filtered results were used as sensitivity checks rather than as replacements for the original data.

## 3.3 Out-of-Sample Model Performance

Out-of-sample performance was evaluated using an 80/20 train-test split grouped by calendar date. This approach ensured that flights departing on the same date were not divided between the training and test sets.

The complete-case sample was divided into 233,332 training flights and 57,808 test flights. Both models were evaluated using the same test observations.

| Model | MAE (minutes) | RMSE (minutes) | Test R-squared |
|---|---:|---:|---:|
| Mean Baseline | 26.5317 | 44.3440 | -0.0068 |
| Model 1: Flight Only | 25.9331 | 43.0092 | 0.0529 |
| Model 2: Flight + Weather | 25.3880 | 42.1217 | 0.0916 |

Both regression models performed better than the mean baseline, with lower MAE and RMSE values and higher test R-squared values.

Adding weather variables improved performance modestly. Compared with Model 1, Model 2 reduced MAE by 2.10% and RMSE by 2.06%. Its test R-squared also increased from 0.0529 to 0.0916.

Although the weather variables provided additional predictive value, the improvement was relatively small. Both models explained less than 10% of the variation in arrival delays on the test data. This indicates that the selected flight and weather characteristics alone do not capture many of the factors influencing arrival delays.

## 3.4 Overall Limitations

Several limitations should be considered when interpreting the findings:

- **Missing data and selection bias:** The complete-case analysis excluded 11.06% of cleaned flights. Since excluded flights had higher average delays and late arrival rates, the analyzed sample may not fully represent all flights.
- **Sensitivity to extreme delays:** Outlier analyses showed that extreme positive delays substantially influence average arrival delays, residual variability, and the magnitude of some regression coefficients.
- **Limited explanatory power:** Both models had relatively low test R-squared values, suggesting that many factors affecting arrival delays were not captured by the selected variables.
- **Modest contribution of weather variables:** Adding weather information improved test performance, but the reduction in prediction errors was relatively small.
- **Limited time period:** The analysis uses flights departing from New York City airports during 2013. The results may not generalize to other years, airports, or operating conditions.
- **Validation approach:** The test set was created through a random date-based split rather than a chronological split. Therefore, the evaluation does not establish how well the models would perform when predicting flights in a future year.
- **Unobserved factors:** Operational factors such as airport congestion, aircraft availability, crew scheduling, and air traffic restrictions were not included. These factors may also influence arrival delays.
- **Statistical interpretation:** The regression results identify associations, not causal relationships. Additionally, HC3 robust standard errors address heteroskedasticity but do not account for possible dependence between flights sharing dates, weather conditions, or operational disruptions.

Overall, the models provide useful information about general patterns associated with flight delays. However, their limited explanatory power and the sensitivity of some results indicate that they should be interpreted as tools for understanding delay patterns rather than as highly accurate predictors of individual flight delays.