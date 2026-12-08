# Weather Exposure: Findings and Business Implications

## Executive findings

The 2000–2025 NOAA historical analysis identifies distinct weather-exposure profiles for three candidate livestock operating locations: Texas, Iowa, and Wisconsin. Texas exhibits substantially greater extreme-heat exposure, whereas Iowa and Wisconsin exhibit greater extreme-cold exposure. Wisconsin has the lowest long-term heavy-precipitation exposure among the three candidates, although its winter cold exposure is the highest. These differences suggest different facility and seasonal preparedness priorities rather than a universally preferable location.

The analysis processed 169,067,020 cleaned station-day records over 26 calendar years, representing 50 states and the District of Columbia across the study period. All three candidate states have valid annual estimates for all 26 years and all three hazards.

## Long-term exposure comparison

| Candidate | Extreme heat (TMAX ≥ 35°C) | Extreme cold (TMIN ≤ −10°C) | Heavy precipitation (PRCP ≥ 50 mm) |
| --- | ---: | ---: | ---: |
| Texas | 16.41% | 0.58% | 0.81% |
| Iowa | 0.93% | 14.15% | 0.54% |
| Wisconsin | 0.27% | 16.27% | 0.37% |

The values are equal-year averages of annual state-level means of eligible station event frequencies. Each event frequency is calculated relative to observed days for its corresponding variable. They are not probabilities of an event occurring anywhere in a state, nor estimates of livestock losses.

Texas's extreme-heat exposure is approximately 17.6 times Iowa's and 61.9 times Wisconsin's. Wisconsin's extreme-cold exposure exceeds Iowa's by 2.12 percentage points, while its heavy-precipitation exposure is 0.17 percentage points lower. A location choice therefore depends on the relative importance and mitigation costs of each weather hazard.

## Annual variation and descriptive trends

![Annual weather exposure, 2000–2025](../figures/weather_analytics_full_2000_2025/annual_exposure.png)

*Figure: Annual observed-day event rates for the three candidate states. Each panel has its own vertical scale.*

Texas recorded its highest annual extreme-heat exposure in 2011 (29.19%), followed by 2023 (24.02%) and 2022 (23.29%). These fluctuations illustrate why a single-year comparison would be inadequate for historical location screening.

| Candidate | Heat (pp/decade) | Cold (pp/decade) | Heavy precipitation (pp/decade) |
| --- | ---: | ---: | ---: |
| Texas | +1.369 | +0.132 | +0.043 |
| Iowa | −0.064 | −0.982 | +0.018 |
| Wisconsin | −0.078 | −1.466 | +0.028 |

The descriptive OLS slopes indicate rising historical extreme-heat exposure in Texas, falling extreme-cold exposure in Iowa and Wisconsin, and small positive heavy-precipitation slopes across all three candidates. The slopes are fitted to 26 annual observations for each candidate and hazard. They do not establish statistical significance, causality, or future changes. Changes in station networks and temporal observation patterns may also influence these estimates.

## Seasonal exposure and operating priorities

![Seasonal exposure by candidate state](../figures/weather_analytics_full_2000_2025/seasonal_exposure.png)

*Figure: Mean eligible station-year-season event frequencies, in percent. DJF combines January, February, and December within the same calendar year. Color scales are hazard-specific.*

Texas's summer (JJA) extreme-heat exposure is 50.07%, compared with 3.15% in Iowa and 0.98% in Wisconsin. Texas also experiences heat exposure outside summer (5.71% in spring and 8.79% in autumn). Heat mitigation should therefore be considered across a broader operating season, including the evaluation of ventilation, shade, water supply, and cooling capacity.

Iowa and Wisconsin exhibit substantial winter (DJF) extreme-cold exposure, at 48.82% and 53.87%, respectively. Both locations warrant evaluation of winter shelter, protection of water infrastructure, and contingency plans for cold-weather operations. Iowa also exhibits the highest summer heavy-precipitation exposure among the three candidates (1.25%), suggesting a need to assess drainage, access, and weather-related operating contingencies. Texas's strongest seasonal precipitation exposure occurs in spring (1.10%); Wisconsin's occurs in summer (0.92%).

These are preliminary weather-informed operating considerations, not engineering specifications or quantified financial recommendations.

## Data coverage and sensitivity

![Station eligibility in 2025](../figures/weather_analytics_full_2000_2025/station_eligibility.png)

*Figure: Share of stations reporting each variable that meet the baseline 180-day observation requirement in 2025.*

In 2025, approximately 95–97% of reporting temperature stations in each candidate state met the baseline observation requirement, versus approximately 67–70% of reporting precipitation stations. Reporting is variable-specific, and the denominator excludes stations without any observation of that variable. The observation network changes over time, particularly for precipitation, so the estimates should not be interpreted as a fixed-panel climate analysis.

Increasing the minimum annual observation requirement from 180 to 330 days preserves the three-candidate ordering for each hazard:

| Candidate | Heat: 180 → 330 days | Cold: 180 → 330 days | Rain: 180 → 330 days |
| --- | ---: | ---: | ---: |
| Texas | 16.41% → 16.07% | 0.58% → 0.61% | 0.81% → 0.78% |
| Iowa | 0.93% → 0.93% | 14.15% → 14.10% | 0.54% → 0.52% |
| Wisconsin | 0.27% → 0.26% | 16.27% → 16.25% | 0.37% → 0.36% |

The stricter requirement reduces the average number of eligible precipitation stations per year from 1,354 to 953 in Texas, 273 to 212 in Iowa, and 368 to 257 in Wisconsin. The relatively small changes in long-term rates support the stability of the candidate comparisons under the tested coverage requirements, subject to the spatial and temporal limitations of the station network.

Varying the heat threshold (32, 35, 38°C), cold threshold (−15, −10, −5°C), and precipitation threshold (40, 50, 60 mm) also preserves each hazard's long-term candidate ordering. Absolute rates remain threshold-dependent: for example, Texas's heat exposure ranges from 4.39% at 38°C to 30.65% at 32°C. Thus the relative candidate profiles are robust to these tested assumptions, but the absolute values should not be interpreted as validated livestock-specific risk probabilities.

## Decision-support handoff and limitations

The long-term state exposure summaries and seasonal profiles provide the empirical inputs for the downstream composite weather-exposure assessment. The decision-support stage must make normalization and hazard weights explicit and evaluate sensitivity to stakeholder priorities. No composite ranking is asserted in this section.

The analysis does not incorporate livestock population distributions, animal characteristics, humidity, local facilities, mitigation expenditures, or financial losses. It should be used for preliminary screening and preparedness discussion, not as a standalone investment decision. DC lacks eligible temperature estimates, and its precipitation coverage is limited; missing values must not be replaced with zero exposure.

**Reproducibility:** Results are drawn from the NOAA production run recorded in `reports/experiments/weather_analytics_full_2000_2025/run_metadata.json` (Spark 4.0.5), with supporting files `state_summary.csv`, `state_annual.csv`, `state_seasonal.csv`, `state_coverage.csv`, `annual_trends.csv`, `coverage_sensitivity.csv`, and `threshold_sensitivity.csv`.
