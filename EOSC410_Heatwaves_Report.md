# ENSO and Summer Heatwaves in British Columbia

**Darren A. Hartono and Saman Atiq**

EOSC 410 Data Project | University of British Columbia

## Abstract

This study examined how summer heatwave days varied across British Columbia (BC) and whether winter and spring El Niño–Southern Oscillation (ENSO) conditions helped predict the provincial average. The analysis used 45 summers from 1979 to 2025. The first principal component explained 51.9% of the variance in the processed heatwave fields and had positive correlations across most of BC. A self-organizing map grouped summers into four patterns. The pattern with broadly above-average heatwave days appeared after 6 of 18 La Niña winters and 2 of 15 El Niño winters. On 20 held-out summers, the neural network and a historical-average forecast both had a root mean squared error of 7.80 days. The ENSO inputs provided no measurable forecast improvement in this experiment.

## Introduction

The June 2021 heatwave in western Canada and the Pacific Northwest illustrates why advance information about extreme heat matters (Philip et al., 2022). ENSO describes recurring changes in the tropical Pacific ocean and atmosphere. Since its winter and spring conditions are known before summer, they are candidates for seasonal prediction. The analysis addresses three questions.

1. Which patterns of summer heatwave activity recur across BC?

2. How often does each pattern occur after El Niño, La Niña, or neutral winters?

3. Does knowing winter and spring ENSO conditions improve forecasts of the BC-wide average number of summer heatwave days?

## Data

Daily maximum surface air temperature (°C) came from the NOAA Climate Prediction Center (CPC) Global Unified Temperature dataset on a 0.5° latitude–longitude grid. The project subset covered parts of each year from 1979 to 2025. The analysis retained 528 of 530 BC grid cells and excluded the summers of 1985 and 1992 because of missing temperatures.

ENSO was represented by NOAA CPC’s Relative Oceanic Niño Index (RONI), a sea surface temperature index in °C that accounts for tropical-average temperature anomalies. December–February (DJF) and March–May (MAM) values were aligned with the following June–August (JJA) summer.

![Raw winter (DJF) and spring (MAM) RONI values in °C for the first five years displayed in the input file. Seasons are labelled by the year of the following summer.](figures/raw-roni.png)

**Figure 1a.** Raw winter (DJF) and spring (MAM) RONI values in °C for the first five years displayed in the input file. Seasons are labelled by the year of the following summer.

## Methodology

**Heatwave days.** At each grid cell, a heatwave was a run of at least three consecutive days above the local calendar-day 90th percentile of daily maximum temperature. Thresholds used available observations from 1981 to 2005 within a centered 15-day window. Two days on either side of JJA were included when detecting runs across the seasonal boundaries. Only JJA days counted toward the summer total. The provincial mean weighted grid cells by the cosine of latitude to account for their differing areas.

**Spatial analysis.** Principal component analysis (PCA) identified patterns shared across the 528 grid cells. Each cell’s summer heatwave-day series was linearly detrended and standardized, then multiplied by the square root of its latitude weight. A 2 × 2 self-organizing map (SOM) grouped the 45 summers using their first three PC scores so summers with similar spatial patterns could be compared by ENSO phase. Each node map shows the mean detrended heatwave-day anomaly for its assigned summers. For the phase comparison, DJF RONI values of at least +0.5 °C were labelled El Niño, values of at most −0.5 °C La Niña, and intermediate values neutral.

**Forecast evaluation.** A neural network with two hidden units predicted the area-weighted summer heatwave-day count from DJF and MAM RONI. The two-unit architecture allowed a nonlinear response while keeping the model small for the 25 available training summers. Four chronological cross-validation splits within the training years selected its regularization strength. The final model was trained on the available years through 2005 and evaluated on 2006–2025. The climatology forecast was the mean of the training targets. Forecasts were compared using root mean squared error (RMSE) and an MSE skill score defined as one minus the model-to-climatology MSE ratio.

![Raw NOAA CPC daily maximum surface air temperature on June 29, 2021 (0.5° grid).](figures/raw-temperature.png)

**Figure 1b.** Raw NOAA CPC daily maximum surface air temperature on June 29, 2021 (0.5° grid).

## Spatial Results

The first three PCs explained 51.9%, 11.3%, and 8.6% of the variance, respectively, or 71.8% in total. PC1 was positively correlated with detrended heatwave days across most of BC, indicating that many parts of the province tended to have more or fewer heatwave days together. PC2 captured a secondary contrast between northwestern BC and the south and southeast. The sign of a PC can be reversed without changing the pattern.

![Correlation of detrended summer heatwave days with the first two PC scores, 1979–2025. The color scale shows unitless correlations.](figures/pca-patterns.png)

**Figure 2.** Correlation of detrended summer heatwave days with the first two PC scores, 1979–2025. The color scale shows unitless correlations.

![Average detrended heatwave-day anomalies for the four SOM nodes, 1979–2025. Node 2 shows widespread negative anomalies and Node 3 shows widespread positive anomalies.](figures/som-patterns.png)

**Figure 3.** Average detrended heatwave-day anomalies for the four SOM nodes, 1979–2025. Node 2 shows widespread negative anomalies and Node 3 shows widespread positive anomalies.

Node 3 was more frequent following La Niña than following El Niño in this sample. All winter phases appeared in every node, and no formal significance test was performed on the phase counts.

**Table 1.** Number of summers by preceding winter ENSO phase and SOM node.

| Winter phase | Node 1 | Node 2 | Node 3 | Node 4 | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| El Niño | 5 | 5 | 2 | 3 | 15 |
| La Niña | 5 | 5 | 6 | 2 | 18 |
| Neutral | 4 | 2 | 3 | 3 | 12 |

## Forecast Results

![Observed and predicted BC-average summer heatwave days for 2006–2025. The neural network and climatology forecasts overlap at the scale of the plot.](figures/forecast.png)

**Figure 4.** Observed and predicted BC-average summer heatwave days for 2006–2025. The neural network and climatology forecasts overlap at the scale of the plot.

On the 20 held-out summers, both forecasts had an RMSE of 7.80 days, and the MSE skill score was 0.000 at the reported precision. The neural network predicted about four heatwave days each summer and changed little from year to year. It missed the high observed counts in several late test years.

## Conclusions

The strongest spatial result was a broadly shared BC heatwave pattern, which explained 51.9% of variance in the processed data. Winter ENSO phase showed a descriptive difference for the widespread positive-anomaly pattern, which occurred after 33% of La Niña winters and 13% of El Niño winters. The forecasting test found no measurable benefit from using winter and spring RONI to predict the provincial average.

PCA summarized shared variability across hundreds of cells, and the SOM made it possible to compare recurring spatial patterns by phase. The phase counts remain exploratory because each group contained few summers and the stability of the four-node grouping was not tested. The forecast target retained long-term variation, so a fixed training-period mean and an ENSO-only model could both miss shifts in the overall level of summer heat. The held-out test establishes performance for this model, baseline, and heatwave definition. Regional forecast skill and uncertainty in the skill estimate were outside the analysis.

## References

NOAA Climate Prediction Center. Global Unified Temperature. [Dataset catalog](https://developers.google.com/earth-engine/datasets/catalog/NOAA_CPC_Temperature).

NOAA Climate Prediction Center. Relative Oceanic Niño Index (RONI). [Index description](https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso/roni/).

Philip, S. Y., et al. (2022). Rapid attribution analysis of the extraordinary heat wave on the Pacific coast of the US and Canada in June 2021. Earth System Dynamics, 13, 1689–1713. https://doi.org/10.5194/esd-13-1689-2022.
