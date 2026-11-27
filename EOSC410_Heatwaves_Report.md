**EOSC 410 Data Project**

**Group Members:** Darren A. Hartono, Saman Atiq

# ENSO and Summer Heatwaves in British Columbia

## 1. Introduction

In this project, we define a heatwave as at least three consecutive days that are unusually hot for a particular location and time of year. El Niño and La Niña are the warm and cool phases of the El Niño–Southern Oscillation (ENSO) in the tropical Pacific Ocean.

The heatwave in June 2021 brought record temperatures to BC and other parts of the Pacific Northwest (Philip et al., 2022). Being able to predict summers with more heatwaves could help communities prepare for extreme heat. We chose ENSO because its winter and spring conditions are known before summer and previous studies have shown that it affects winter temperatures in Canada (Shabbar & Khandekar, 1996). However, summer heatwaves in the Pacific Northwest are often associated with persistent high pressure ridges (Bumbaco et al., 2013). We wanted to see whether ENSO also has a noticeable effect during summer.

We wanted to answer three questions:

1. What are the main spatial patterns of summer heatwaves across British Columbia (BC)?
2. How are the frequency, duration, intensity and spatial patterns of summer heatwaves in BC related to ENSO in winter, spring and summer?
3. Can winter and spring ENSO conditions help us predict the average number of summer heatwave days in BC?

We used daily maximum air temperature (Tmax, °C) from the NOAA CPC Global Unified Temperature dataset (NOAA Physical Sciences Laboratory, n.d.). The data have a spatial resolution of 0.5° and cover May 23 to September 9 of each year from 1979 to 2025. The BC grid extends from 48.75°N to 59.75°N and 138.25°W to 114.75°W. After removing two incomplete grid cells and the summers of 1985 and 1992 due to missing data, we were left with 528 grid cells and 45 summers.

![Daily maximum temperature across BC and near Kamloops in 2021](figures/raw-temperature.png)

*Figure 1.* Daily maximum temperature (°C) across BC on June 29, 2021 (a), and daily temperatures at a grid cell near Kamloops in 2021 (b). The red line shows the local threshold and the shaded areas show heatwave days.

We used the Relative Oceanic Niño Index (RONI, °C), which adjusts sea surface temperature anomalies in the Niño 3.4 region for changes in the tropical mean temperature (L'Heureux et al., 2024). We used three seasonal values: December to February (DJF), March to May (MAM) and June to August (JJA). December belongs to the previous calendar year. We kept the DJF and MAM values from the course file and used the added JJA values in our project CSV (NOAA Climate Prediction Center, n.d.). The supplied values are not identical to the rounded values in NOAA's current online table, so we used the same file throughout the analysis.

![Seasonal RONI from 1979 to 2025](figures/raw-roni.png)

*Figure 2.* Seasonal RONI (°C) from 1979 to 2025. Red and blue bars indicate El Niño and La Niña winters, respectively. Dashed lines show the ±0.5 °C thresholds and grey bands show the two excluded summers.

## 2. Methodology

For each grid cell, we calculated the 90th percentile of daily maximum temperature using the 1981 to 2005 reference period and a centred window of 15 days. Using a local threshold allows us to compare regions with different climates. We counted runs of at least three consecutive days above the threshold, using May 30 to September 2 to capture events crossing the summer boundaries. Only JJA days were counted. Frequency was the total number of heatwave days, duration was the longest event within JJA, and intensity was the mean temperature above the threshold during heatwave days. We weighted BC averages by the cosine of latitude. Cells with no events had zero frequency and duration but were excluded from the intensity average.

We used principal component analysis (PCA) to reduce the 528 grid cells to a few main patterns of heatwave variability. We then used a self-organizing map (SOM) to group summers with similar spatial patterns. Both are unsupervised methods. We removed the linear trend from each grid cell's heatwave-day series, standardized it and multiplied it by the square root of its latitude weight. This lets us focus on differences between summers rather than the overall increase. We used North's rule of thumb to estimate sampling uncertainty, assuming 45 independent summers (North et al., 1982). The first three PCs explained 71.8% of the processed variance and were used to train a 2 × 2 SOM for 150 passes. The learning rate decreased from 0.4 to 0.05 and the neighbourhood radius from 1.2 to 0.3. Four nodes keep the groups reasonably large.

We used correlation analysis to compare heatwave activity with RONI in each season. We also compared summers following El Niño and La Niña winters to see how large the differences were. We classified winters with DJF RONI ≥ 0.5 °C as El Niño, ≤ −0.5 °C as La Niña and the remaining winters as neutral. These are our study labels, not the official NOAA episode list. We tested the relationship between winter phase and SOM node by randomly shuffling the phase labels 10,000 times and comparing chi-square statistics. We also used Fisher's exact test for Node 3. We calculated Pearson correlations between the detrended BC metrics or PC scores and RONI for all three seasons. We adjusted the effective sample size for lag-1 autocorrelation (Bretherton et al., 1999) and applied false discovery rate (FDR) correction to the 18 correlations (Benjamini & Hochberg, 1995). For the phase comparisons, we used Welch's t-test and 95% bootstrap confidence intervals. We used FDR at 0.10 for each grid cell map (Wilks, 2016). Finally, we checked the frequency results without detrending, using Spearman correlation, excluding 2021 and using a 95th percentile threshold.

To test whether winter and spring ENSO could predict summer heatwave days, we used a supervised neural network with one hidden layer and two tanh units, since only 25 summers were available for training (1979 to 2005). The inputs were DJF and MAM RONI. We used four chronological cross-validation splits to choose the regularization strength (α = 0.1, 1 or 10), and tested the model on the 20 summers from 2006 to 2025. We compared it with climatology, which was the mean number of heatwave days in the training period. After examining the test results, we also fitted three linear regressions using ENSO only, year only and both together. These extra comparisons are exploratory. We used root mean squared error (RMSE) and MSE skill (1 minus model MSE divided by climatology MSE) to evaluate performance.

## 3. Results

PCs 1, 2 and 3 explained 51.9%, 11.3% and 8.6% of the variance in the processed heatwave data, respectively. Based on North's rule, PC1 (51.9 ± 10.9%) is well separated, while the estimated uncertainty ranges of PC2 (11.3 ± 2.4%) and PC3 (8.6 ± 1.8%) overlap. We should therefore be more cautious when interpreting PC2. In Figure 3, PC1 has positive correlations across most of BC, meaning that summers with more heatwave days in one area generally also have more in other areas. PC2 shows a contrast between northwestern and southern BC. The signs of the PCs are arbitrary, so it is the spatial pattern that matters.

The SOM separated the summers into four groups. Node 2 (12 summers) shows fewer heatwave days than usual across most of BC, while Node 3 (11 summers) shows the opposite. Node 1 has negative anomalies in the northwest and positive anomalies in parts of the south and southeast. Node 4 shows roughly the reverse pattern. This tells us that not every summer has the same pattern across the province.

*Table 1.* Number of summers in each SOM node, by the ENSO phase of the preceding winter.

Winter phase Node 1 Node 2 Node 3 Node 4 Total El Niño 5 5 2 3 15 La Niña 5 5 6 2 18 Neutral 4 2 3 3 12 Node 3 occurred after 6 of the 18 La Niña winters (33%) and 2 of the 15 El Niño winters (13%). Although the difference is noticeable, all three ENSO phases occurred in every node. Neither the overall phase and node association (p = 0.83) nor the Node 3 comparison (p = 0.24) was statistically significant.

![PCA correlation maps and SOM heatwave anomaly maps](figures/spatial-patterns.png)

*Figure 3.* Correlations between detrended heatwave days and PC1 and PC2 (top), and mean detrended heatwave-day anomalies for the four SOM nodes (bottom). The number of summers assigned to each node is shown in the panel titles.

Across BC, the mean summer frequency was 6.9 heatwave days, the mean of the longest event at each cell was 3.8 days and the mean intensity was 2.3 °C above the threshold. These increased by 2.4 days, 1.0 day and 0.21 °C per decade, respectively. After detrending, none of the 18 correlations was significant (Figure 4a). The strongest individual correlation was about 0.21, for summer RONI and duration or frequency. This corresponds to only about 4.4% of the variance in the individual response. The smallest adjusted q value was 0.85. None of the grid cells was significant after FDR correction.

Summers following El Niño winters had, on average, 1.6 fewer heatwave days than those following La Niña winters (a difference of −23% of the historical mean, 95% interval −57% to +12%, p = 0.23). The longest event was 0.4 days shorter (p = 0.48), while intensity was 0.16 °C higher (p = 0.45). As Figure 4b shows, all three confidence intervals include zero.

![ENSO correlations and phase comparison confidence intervals](figures/enso-association.png)

*Figure 4.* (a) Pearson correlations between seasonal RONI and detrended BC heatwave metrics or PC scores. (b) Differences between summers after El Niño and La Niña winters, as a percentage of each historical mean, with 95% bootstrap confidence intervals.

The frequency sensitivity checks did not produce significant results at the 5% level. With the 95th percentile threshold, the mean frequency decreased to 3.3 days but the ENSO relationship was still not significant. Without detrending, the difference between El Niño and La Niña summers increased to −46% (p = 0.08). Four of the five summers with the most heatwave days followed La Niña winters, including 2021, 2022 and 2023.

Several recent hot summers followed La Niña winters. Without detrending, some of the increase in heatwave days may therefore be mistaken for an ENSO effect.

The weak ENSO relationship is reasonable given its known influence on Canadian winter temperatures (Shabbar & Khandekar, 1996) and the association of summer heatwaves with high pressure ridges (Bumbaco et al., 2013). We did not test atmospheric circulation directly. Summer RONI had slightly higher correlations with frequency and duration, but it was not significant and would not be available in spring.

*Table 2.* RMSE (heatwave days) on the 20 test summers, 2006–2025.

Model RMSE (days) Climatology (training mean) 7.80 Neural network (DJF, MAM RONI) 7.80 Linear regression (DJF, MAM RONI) 7.88 Linear regression (year) 5.51 Linear regression (year, DJF, MAM RONI) 5.61

The neural network selected α = 10, the highest regularization strength tested, and predicted about 4.28 days each year. This was essentially the same as climatology (MSE skill = 0.000). The mean heatwave frequency increased from 4.28 days in training to 10.25 days in testing, which explains much of the underprediction in Figure 5. The regression using year alone had the lowest RMSE (5.51 days). Adding ENSO to year did not improve this result.

The flat neural network forecast suggests that the two ENSO inputs did not provide useful predictive information to this model. Year alone performed better, but a linear trend may not continue indefinitely.

![Observed summer heatwave days and model predictions](figures/forecast.png)

*Figure 5.* (a) Observed BC average heatwave days from 1979 to 2025, with the training mean and train/test split. (b) Observations and model predictions from 2006 to 2025. The neural network and climatology lines overlap.

## 4. Conclusions

PC1 explained 51.9% of the processed variance and showed that heatwave activity tends to vary together across BC. The SOM identified two broadly hot or cool patterns and two patterns with regional differences. We did not find a significant relationship between ENSO and heatwave frequency, duration, intensity or spatial patterns. The largest individual squared correlation was about 4.4%, and the SOM phase association was not significant (p = 0.83). The neural network did not improve predictions over climatology (RMSE = 7.80 days). The exploratory regression using year alone performed better (RMSE = 5.51 days), and adding ENSO did not improve it.

PCA helped us reduce 528 grid cells to a few main patterns, and the SOM made it easier to compare summers across ENSO phases. With only 45 summers, correlations below about 0.29 in magnitude are not nominally significant at the 5% level if summers are independent, so weaker relationships may have been missed. The phase tests and bootstrap intervals also assume independent summers. We did not test SOM stability, and the 0.5° grid may miss local extremes. Our forecasting experiment was retrospective, using historical RONI and a fixed temperature threshold. We learned that removing trends and comparing models with a simple baseline are important, especially when the training dataset is small.

## References

Benjamini, Y., & Hochberg, Y. (1995). Controlling the false discovery rate: A practical and powerful approach to multiple testing. Journal of the Royal Statistical Society: Series B (Methodological), 57(1), 289–300. <https://doi.org/10.1111/j.2517-6161.1995.tb02031.x>

Bretherton, C. S., Widmann, M., Dymnikov, V. P., Wallace, J. M., & Bladé, I. (1999). The effective number of spatial degrees of freedom of a time-varying field. Journal of Climate, 12(7), 1990–2009. <https://doi.org/10.1175/1520-0442%281999%29012%3C1990%3ATENOSD%3E2.0.CO%3B2>

Bumbaco, K. A., Dello, K. D., & Bond, N. A. (2013). History of Pacific Northwest heat waves: Synoptic pattern and trends. Journal of Applied Meteorology and Climatology, 52(7), 1618–1631. <https://doi.org/10.1175/JAMC-D-12-094.1>

L’Heureux, M. L., Tippett, M. K., Wheeler, M. C., Nguyen, H., Narsey, S., Johnson, N., Hu, Z.-Z., Watkins, A. B., Lucas, C., Ganter, C., Becker, E., Wang, W., & Di Liberto, T. (2024). A relative sea surface temperature index for classifying ENSO events in a changing climate. Journal of Climate, 37(4), 1197–1211. <https://doi.org/10.1175/JCLI-D-23-0406.1>

NOAA Climate Prediction Center. (n.d.). Relative Oceanic Niño Index (RONI). <https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/enso/roni/>

NOAA Physical Sciences Laboratory. (n.d.). CPC Global Unified Temperature. <https://psl.noaa.gov/data/gridded/data.cpc.globaltemp.html>

North, G. R., Bell, T. L., Cahalan, R. F., & Moeng, F. J. (1982). Sampling errors in the estimation of empirical orthogonal functions. Monthly Weather Review, 110(7), 699–706. <https://doi.org/10.1175/1520-0493%281982%29110%3C0699%3ASEITEO%3E2.0.CO%3B2>

Philip, S. Y., Kew, S. F., van Oldenborgh, G. J., Anslow, F. S., Seneviratne, S. I., Vautard, R., Coumou, D., Ebi, K. L., Arrighi, J., Singh, R., van Aalst, M., Pereira Marghidan, C., Wehner, M., Yang, W., Li, S., Schumacher, D. L., Hauser, M., Bonnet, R., Luu, L. N., … Otto, F. E. L. (2022). Rapid attribution analysis of the extraordinary heat wave on the Pacific coast of the US and Canada in June 2021. Earth System Dynamics, 13(4), 1689–1713. <https://doi.org/10.5194/esd-13-1689-2022>

Shabbar, A., & Khandekar, M. (1996). The impact of El Niño–Southern Oscillation on the temperature field over Canada: Research note. Atmosphere-Ocean, 34(2), 401–416. <https://doi.org/10.1080/07055900.1996.9649570>

Wilks, D. S. (2016). “The stippling shows statistically significant grid points”: How research results are routinely overstated and overinterpreted, and what to do about it. Bulletin of the American Meteorological Society, 97(12), 2263–2273. <https://doi.org/10.1175/BAMS-D-15-00267.1>
