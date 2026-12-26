# Next-Hour Chicago Beach Air Temperature Forecast

## Executive Summary

In the test dataset, we compared the Foster Weather Station and Oak Street Weather Station during the test period July–December 2024 using the ridge and persistence models. The ridge MAE was 0.438°C, compared to a 0.506°C for the persistence forecast, which was lower by 0.0684°C. Ridge also had a lower RMSE and a higher R², and therefore performing better than persistence in the test.



## Data and Cleaning

Overall, I was able to keep 50,889 rows. Foster Weather Station had 96.59% coverage with 25,407 observed hours and 897 missing hours. The Oak Street Weather Station had 96.88% coverage with 25,482 observed hours, and 822 missing hours. Both shared the longest gap of 104 hours. Six rows overall were removed due to the station names not being Foster or Oak Street. There were 3 out-of-range rain & wind values that were changed to missing, and 5,044 negative solar radiation readings were set to zero. Any missing hours were left as gaps. With any hours that had no observations from the stations, they remained as gaps and were separated from the missing sensor values.
![Release exploration](output/q1_visualizations.png)

## Patterns

Within the training period, Oak Street was slightly warmer than Foster. The monthly mean temperatures were highest in the month of July (22.8 °C at Foster and 23.8 °C at Oak Street), and their lowest was in January (-2.9 °C at Foster and -1.7 °C at Oak Street). In a daily pattern, both stations were coolest around 6:00–7:00 AM (8.8 °C at Foster; 10.4 °C at Oak Street at hour 6) and warmest at 3:00 PM (12.2 °C at Foster; 13.2 °C at Oak Street).
The strongest same-hour correlation with air_temperature_c_t is solar_radiation_w_m2_t (+0.270), informing us that hours with more sunlight tend to be slightly warmer, which makes sense. However, what remains uncertain is whether sunlight impacts next-hour temperature changes.


![Training patterns](output/q5_patterns.png)

## Forecast Design

At the forecast cutoff, persistence_baseline used current temperature (air_temperature_c_t) for prediction of the next hour. The student_model (Ridge, alpha=1000) used the current temperature, recent temperature history (1, 24, and 168 hour lags), as well as the hour of day and the day of year known at target.
To prevent future information from coming out into the comparisons, I ensured the predictors had information avaiable at or before the forecast cutoff, and then split the data to use earlier dates for training and then later dates for the validation and testing.
I chose to use the Ridge alpha=1000 model because it yieled the lowest MAE validation compared to other models, with a value of 0.563°C.



## Model Results


| Evaluation set | Model | MAE | RMSE | R2 | n |
| --- | --- | --- | --- | --- | --- |
| Validation | persistence_baseline | 0.617 | 1.037 | 0.989 | 8293 |
| Validation | student_model | 0.563 | 0.980 | 0.990 | 8293 |
| Test | persistence_baseline | 0.506 | 0.780 | 0.993 | 8279 |
| Test | student_model | 0.438 | 0.701 | 0.995 | 8279 | 
On the validation set, Ridge student_model was lower than the persistence model by 0.054 °C in MAE (0.563 vs. 0.617) and 0.057 °C in RMSE (0.980 vs. 1.037), with a higher R2 (0.990 vs. 0.989). Both models had lower errors on the test set, and student_model had a 0.0684 °C difference in MAE (0.438 vs. 0.506) and 0.079 °C in RMSE (0.701 vs. 0.780).
The overall test improvement was reflected across both of the stations.
Student_model had a lower MAE by 0.083 °C at Foster (0.437 vs. 0.520) and by 0.054 °C at Oak Street (0.439 vs. 0.493). Ridge was below persistence in all 6 months, with the biggest gap in October (~0.51 °C vs. ~0.63 °C MAE) and the lowest errors overall in November (~0.35 °C vs. ~0.41 °C).
The smallest improvement in MAE for Ridge was in the month of September, at 0.416°C, compared to 0.450°C for the persistence model, with a difference of 0.034°C


![Final model results](output/q8_final_visualizations.png)

## Limitations

A limitation that can be noted from this analysis is that while the datasets included covered the time period of 2022 through 2024, and the final test period data was limited to just the months July through December 2024. While honing in on a particular time period can be helpful for convenience, it would be helpful next time to be able to include the entire year's weather reports to see how the model performs during different seasons of the year. It is also a limitation that the time period itself is only 2 years, where as several years of data could help produce a better, more generalized analysis. Adding to that, having only two beach town stations may also be a limitation, as more representation from other beach sensor stations would be helpful.
