# 4. Final Report & Recommendations

## 4.1 Recommendations for Stakeholders

The findings provide several practical insights for airline operations managers and airport management teams. Although the analysis does not establish causal relationships, the observed patterns can help stakeholders identify operational risks and prioritize further investigation.

### Prioritize High-Risk Departure Periods

Flights scheduled later in the day experienced higher average arrival delays. Evening departures averaged 16.27 minutes of delay, compared with -1.78 minutes for morning departures. After adjusting for other flight and weather characteristics, each additional scheduled departure hour was associated with approximately 1.56 additional minutes of arrival delay.

Airline operations managers should consider strengthening operational monitoring during afternoon and evening periods. Potential actions include reviewing aircraft turnaround schedules, staffing availability, and contingency resources during periods with historically higher delay risks.

These measures should be evaluated before implementation because the analysis does not establish that changing departure schedules will directly reduce delays.

### Incorporate Seasonal Risk into Operational Planning

Summer had the highest average arrival delay at 12.99 minutes, while Fall had the lowest at -1.22 minutes. Welch's ANOVA confirmed statistically significant differences across seasons, although season alone accounted for only 1.37% of total arrival delay variation.

Stakeholders should consider seasonal patterns when reviewing staffing plans, schedule buffers, and operational preparedness. Summer operations may warrant additional attention, particularly when combined with later departure periods and adverse weather conditions.

Season should be treated as one risk indicator rather than a standalone explanation of flight delays.

### Strengthen Weather-Based Operational Monitoring

Weather variables provided additional information beyond flight characteristics. In Model 2, a 0.1-inch increase in precipitation was associated with approximately 7.06 additional minutes of arrival delay, while a 10-mph increase in wind speed was associated with approximately 3.89 additional minutes, holding other included predictors constant.

Airlines and airport operators should consider incorporating weather forecasts into operational risk dashboards and contingency planning. Precipitation, wind speed, humidity, and visibility may help identify conditions that warrant closer monitoring.

However, the regression coefficients represent historical associations based on observed weather conditions. Their operational usefulness should be evaluated using weather forecasts available before departure.

### Improve Data Quality and Monitor Severe Delays

The complete-case regression analysis excluded 11.06% of cleaned flights. Excluded flights experienced an average arrival delay of 24.07 minutes, compared with 4.76 minutes among included flights.

Stakeholders should investigate missing weather records and improve the completeness of data integration. Particular attention should be given to whether missing observations are associated with adverse weather or operational disruptions.

In addition, severe delays should be monitored separately rather than relying exclusively on average delay. Recommended performance indicators include:

- Mean and median arrival delay
- Percentage of flights delayed by more than 15 minutes
- Percentage of flights delayed by more than 60 minutes
- Weather-data completeness
- Delay performance by season, airport, and departure period

These indicators can provide a more comprehensive understanding of operational performance and extreme delay risks.

### Use Regression as a Decision-Support Tool

Model 2 performed better than Model 1, but the improvement was modest. Its out-of-sample MAE was 25.39 minutes, RMSE was 42.12 minutes, and test R-squared was 0.0916.

Given these limitations, the model should not be used as a standalone system for predicting individual flight delays or making automated scheduling decisions.

Instead, it can support exploratory risk assessment, identify relevant operational patterns, and guide further investigation alongside operational expertise and additional data.

## 4.2 Generalization and Future Directions

The analysis is based on flights departing from EWR, JFK, and LGA during 2013. Consequently, the findings should not be assumed to represent current airline operations, other airports, or different geographic regions.

Future research should extend the analysis in several directions.

### Expand the Dataset

Additional years and airports should be included to determine whether the observed relationships remain consistent across different operating environments and time periods.

More recent data would also help assess whether changes in airline scheduling, airport infrastructure, and operational practices affect the findings.

### Incorporate Additional Operational Variables

The current models do not capture many factors that may influence flight delays. Future analyses could incorporate:

- Aircraft turnaround and previous-flight delays
- Airport congestion and traffic volume
- Crew availability and scheduling
- Air traffic control restrictions
- Aircraft maintenance and operational disruptions
- Destination-airport weather conditions

These variables may improve explanatory and predictive performance, provided that their availability and timing are appropriate for the intended use of the model.

### Improve Statistical Modeling and Validation

Future research should investigate nonlinear relationships and interactions, particularly between season, departure time, and weather conditions.

Alternative modeling approaches, including quantile regression and models designed to estimate the probability of severe delays, could provide additional insights into extreme delay outcomes.

Missing-data methods and sensitivity analyses should also be explored to assess potential selection bias.

Because flights may share weather and operational conditions, future studies should consider clustered standard errors or other methods that account for dependence between observations.

Chronological validation using later time periods would provide a stronger assessment of future predictive performance than a random date-based train-test split.

## 4.3 Conclusions

This study examined how season, airline, scheduled departure time, flight distance, origin airport, and weather conditions were associated with arrival delays at major New York City airports in 2013.

The descriptive analysis revealed substantial differences in arrival delays across seasons, departure periods, airports, and weather conditions. Welch's ANOVA confirmed statistically significant seasonal differences, although the overall seasonal effect size was small.

Multiple linear regression showed that flight characteristics and weather variables were associated with arrival delays. Adding weather information increased in-sample R-squared from 0.0540 to 0.0797 and modestly improved out-of-sample prediction performance.

Nevertheless, regression diagnostics identified heteroskedasticity and substantial departures from residual normality. Missing data, extreme delays, possible dependence between flights, and unobserved operational factors further limited the reliability and generalizability of the models.

Overall, the findings demonstrate that flight and weather characteristics provide useful information for understanding historical delay patterns, but they explain only a limited proportion of arrival delay variation.

The primary value of this analysis is therefore to support operational awareness, identify areas for further investigation, and guide improvements in data collection and risk monitoring rather than to provide precise predictions of individual flight delays.