# Livestock Weather Risk Assessment and Location Comparison Using Apache Spark

**Business decision-support report | Historical observations, 2000–2025**

**Prepared by:** Ruihan Zhang (rz3373), Gaochang Zhao (gz2448), and Zhiqi Zhao (zz10677)

NYU Tandon School of Engineering — Big Data Final Project

## Executive Summary

A livestock operator comparing Texas, Iowa, and Wisconsin must account for different weather-related operating challenges. We developed a reproducible data engineering and analytics workflow that converts 26 years of NOAA weather observations into historical exposure indicators, seasonal profiles, and a transparent relative location-screening index. The workflow processed **169,067,020 cleaned station-day records** across the 50 U.S. states and the District of Columbia. Fifty states qualified for composite scoring.

**Wisconsin and Iowa should be investigated first under the baseline operating priorities.** Wisconsin scored 26.37 and Iowa 27.82 on the relative exposure index, a difference of only 1.45 points. Texas scored 52.32, driven by its much greater extreme-heat exposure. Texas's summer heat event frequency was 50.07%, while Iowa and Wisconsin experienced winter severe-cold frequencies of 48.82% and 53.87%, respectively. If avoiding severe cold is the dominant business priority, the candidate ranking reverses: Texas becomes the first location to investigate.

The engineering workflow uses PySpark, Spark SQL, and year-partitioned Parquet to transform and analyze the large historical dataset. In a controlled sample benchmark, partitioned Parquet occupied 84.6% less storage than CSV and executed the selected state-level query 4.41 times as fast. These are measured results for a specific sample workload, not end-to-end performance guarantees.

The recommended next step is to shortlist Wisconsin and Iowa for site-level due diligence under baseline priorities, while retaining Texas for a cold-avoidance scenario. The scores are comparative historical weather indicators, not predictions of livestock losses, future climate, or profitability. Investment decisions require local weather, animal-specific exposure, facility design, water availability, and mitigation cost assessments.

## 1. Business Problem and Decision Framework

Livestock facilities are exposed to heat, severe cold, and heavy precipitation, which can create different demands on shelter, ventilation, water systems, drainage, and operating continuity. A prospective operator needs a consistent way to compare historical conditions before committing resources to detailed site investigations.

The case study addresses three questions:

1. Which of Texas, Iowa, and Wisconsin has lower historical exposure to each of the three weather hazards?
2. How do annual variation and seasonal profiles affect the preparations an operator should investigate?
3. Does the preferred candidate change when the business places greater emphasis on a particular hazard?

The three states are illustrative candidates, not a claim that they are the only suitable locations. The national comparison cohort supplies the context for relative scoring. We focus on daily maximum temperature, daily minimum temperature, and precipitation; snowfall, humidity, wind, and livestock outcomes are not included in the final model. The deliverable is a screening and preparedness tool, rather than a farm-level investment valuation.

## 2. Data Sources, Quality, and Engineering

### 2.1 Historical data and quality controls

The input is NOAA National Centers for Environmental Information's [Global Historical Climatology Network–Daily (GHCN-Daily)](https://www.ncei.noaa.gov/pub/data/ghcn/daily/). Annual observation files for 2000–2025 are joined with the [station metadata](https://www.ncei.noaa.gov/pub/data/ghcn/daily/ghcnd-stations.txt) to identify U.S. stations and attach state codes and coordinates. The cleaned dataset includes 169,067,020 station-day records from all 26 calendar years, representing 50 states and DC over the study period.

The PySpark ETL retains TMAX, TMIN, and PRCP observations matched to U.S. stations. It excludes observations with populated NOAA quality flags, missing or invalid values, the missing-value code −9999, or unparseable dates. It converts temperatures from tenths of a degree Celsius and precipitation from tenths of a millimeter to standard units. Measurements are consolidated into one row per station and date; absent variable measurements remain null. Where multiple retained measurements exist for the same station, date, and variable, the aggregation retains the maximum. A separate audit compares group minimum and maximum values; the visible saved audit rows contain zero duplicate or conflicting groups, although these displayed rows alone do not establish that all groups are conflict-free. The subsequent full analytics run checks the uniqueness of the cleaned station-date keys.

**Table 1. Observation network and missingness at the beginning and end of the study period**

| Coverage and quality metric | 2000 | 2025 |
|---|---:|---:|
| Station-day records | 3,554,832 | 8,707,168 |
| Stations with retained observations | 10,554 | 32,896 |
| Station-days missing TMAX | 25.95% | 70.12% |
| Station-days missing TMIN | 26.47% | 70.16% |
| Station-days missing PRCP | 9.19% | 6.72% |

*Source: ETL notebook quality audit. Percentages use all cleaned station-day rows for the corresponding year as the denominator.*

The observation network expanded substantially, but valid temperature observations remained near 2.6 million per variable at both endpoints. This is a material design issue: treating a missing temperature reading as a non-event would distort estimates, especially as the network changes. Therefore, the analysis uses variable-specific valid-day denominators and coverage requirements rather than a common station-day denominator.

### 2.2 Architecture and technology selection

The workflow separates the high-volume engineering stage from the compact decision-support outputs:

**NOAA annual CSV and station metadata → PySpark ETL → year-partitioned Parquet → Spark weather analytics → state-level summary tables → relative scoring and business exhibits.**

| Technology | Role and justification |
|---|---|
| PySpark DataFrames | Explicit observation schema, fixed-width metadata parsing, quality filtering, broadcast station lookup, station-date aggregation, and distributed processing of large tables. |
| Parquet | Columnar storage, year-based partitioning, and support for projection of selected columns and pruning of unrelated years. |
| Spark SQL and window functions | State-level trend calculation and hazard-specific regional ranking, with intermediate aggregated results reused by downstream calculations. |
| Pandas and Matplotlib | Tabular exports and visualization of small aggregated results, without collecting the full station-day dataset into Python memory. |
| Jupyter, pytest, and GitHub Actions | Modular notebooks, reusable source code, reproducible outputs, and automated software checks. |

The ETL writes a shared partitioned table containing station ID, state, coordinates, date, year, month, season, and nullable weather variables. The weather analytics runner consumes that table and produces state-level annual, long-term, seasonal, coverage, trend, and sensitivity datasets. The scoring notebook then consumes the long-term state summary, allowing business-priority scenarios to be evaluated without reprocessing raw observations.

### 2.3 Engineering performance

We benchmarked CSV, unpartitioned Parquet, and year-partitioned Parquet using the same deterministic station-hash sample of 1,108,654 station-day records from 2000–2002. Each layout executed the same 2001 query, counting station-day rows and non-null TMAX readings by state. Results were identical across layouts. The layout order was rotated over three timed repetitions in GitHub Codespaces, and median wall-clock time and stored data-file size were recorded.

**Table 2. Storage and query benchmark**

| Storage layout | Size (MiB) | Median query time (s) |
|---|---:|---:|
| CSV | 69.43 | 2.621 |
| Unpartitioned Parquet | 10.75 | 0.614 |
| Year-partitioned Parquet | 10.66 | 0.595 |

*Source: ETL notebook benchmark; same input sample and query for all three layouts.*

Partitioned Parquet reduced storage by approximately 84.6% and executed the query 4.41 times as fast as CSV. Most of the measured improvement came from switching to Parquet. The difference between the two Parquet layouts was only 0.019 seconds, so the experiment does not establish a substantial independent partitioning speedup for all workloads. However, the Spark physical plan confirms a 2001 partition filter and projection of only the state and TMAX fields from data files. This design is appropriate for repeated time-specific analytical queries. The experiment is not a full-dataset scalability or cluster benchmark.

## 3. Analytical Methodology

### 3.1 Exposure definitions and eligibility

**Table 3. Baseline screening indicators**

| Hazard | Event definition | Valid denominator |
|---|---|---|
| Extreme heat | TMAX ≥ 35°C | Observed TMAX days |
| Severe cold | TMIN ≤ −10°C | Observed TMIN days |
| Heavy precipitation | PRCP ≥ 50 mm/day | Observed PRCP days |

These thresholds are transparent, configurable meteorological screening assumptions, not established livestock-specific physiological or economic damage thresholds.

Eligibility is determined separately for each variable. A station must have at least 180 valid observations in a calendar year for its annual hazard rate, or at least 30 in a year-season for seasonal analysis. Missing observations are excluded, not counted as non-events. A group failing the coverage requirement has no estimate for that variable.

For station s, year y, and hazard h, the observed event rate is the number of observations meeting the event definition divided by the number of valid observations. The annual state rate is the arithmetic mean of the eligible station-year rates; the long-term state rate is the arithmetic mean of valid annual state rates. Equal station weighting prevents stations with more recorded days from automatically dominating; equal year weighting avoids overweighting years with a larger observation network. Neither eliminates geographic representativeness limitations.

The displayed percentages represent mean observed station-level event frequencies, not the probability of an event occurring anywhere in a state.

### 3.2 Seasonal, temporal, and robustness analysis

The four seasons are DJF (winter), MAM (spring), JJA (summer), and SON (autumn). The implementation groups January, February, and December of the same calendar year for DJF, rather than constructing winters across two years. Seasonal profiles average eligible station-year-season rates, so their contributing station sets may differ from those used for annual results.

Descriptive ordinary least squares (OLS) slopes are fitted to qualifying annual state rates, using Spark SQL covariance divided by year variance. A minimum of ten valid years and nonzero year variance is required. Slopes are reported in percentage points per decade: a slope of a fractional rate per year is multiplied by 1,000. These are descriptive historical slopes, not forecasts, statistical significance tests, or causal conclusions. Hazard-specific state-year rankings use dense ranking, with lower rates ranked first and unavailable rates unranked.

Robustness experiments compare annual minimum observation requirements of 180, 270, and 330 days and alternative event thresholds (heat: 32, 35, 38°C; cold: −15, −10, −5°C; precipitation: 40, 50, 60 mm). For each hazard, the relevant threshold is changed while coverage rules remain fixed. Experiments retain station eligibility counts alongside exposure rates. The default sensitivity scope is the three candidate states.

## 4. Historical Weather Findings

### 4.1 Candidate exposure profiles

All three candidates have valid annual exposure estimates for all 26 years and all three hazards.

**Table 4. Long-term mean historical exposure, 2000–2025**

| Candidate | Extreme heat | Severe cold | Heavy precipitation |
|---|---:|---:|---:|
| Texas | 16.41% | 0.58% | 0.81% |
| Iowa | 0.93% | 14.15% | 0.54% |
| Wisconsin | 0.27% | 16.27% | 0.37% |

*Source: production state_summary.csv. Rates use the baseline thresholds and variable-specific eligibility rules.*

Texas experiences substantially greater extreme-heat exposure, while Iowa and Wisconsin face greater severe-cold exposure. Wisconsin has the lowest heavy-precipitation rate but the highest cold rate. Iowa's lower cold exposure than Wisconsin may be attractive when winter protection is more costly. The trade-off supports evaluating multiple hazards rather than selecting a location on temperature alone.

### 4.2 Annual variation and long-term trends

![Annual weather exposure, 2000–2025](figures/weather_analytics_full_2000_2025/annual_exposure.png)

*Figure 1. Annual observed-day event rates for the three candidates. Vertical scales differ by hazard.*

Texas's highest annual heat exposure was in 2011 (29.19%), followed by 2023 (24.02%) and 2022 (23.29%). These peaks show why a single-year comparison is inadequate for long-term screening.

**Table 5. Descriptive change in annual exposure (percentage points per decade)**

| Candidate | Heat | Cold | Heavy precipitation |
|---|---:|---:|---:|
| Texas | +1.369 | +0.132 | +0.043 |
| Iowa | −0.064 | −0.982 | +0.018 |
| Wisconsin | −0.078 | −1.466 | +0.028 |

*Source: production annual_trends.csv; 26 valid years per candidate and hazard.*

The positive heat slope in Texas reinforces the relevance of evaluating heat mitigation capacity. Cold exposure declined descriptively in Iowa and Wisconsin, but both remain highly exposed during winter. The small positive precipitation slopes across all three states should not be treated as statistically established changes. Station-network composition and reporting patterns may also influence the slopes.

### 4.3 Seasonal operating priorities

![Seasonal exposure by candidate state](figures/weather_analytics_full_2000_2025/seasonal_exposure.png)

*Figure 2. Mean eligible station-year-season event frequencies (%). Color scales are hazard-specific; DJF uses the same-calendar-year convention.*

Texas's summer heat frequency reaches 50.07%, compared with 3.15% in Iowa and 0.98% in Wisconsin. Texas also experiences heat exposure in spring (5.71%) and autumn (8.79%), suggesting that preparedness should extend beyond summer.

Iowa and Wisconsin have winter severe-cold frequencies of 48.82% and 53.87%, respectively. Iowa has the highest summer heavy-precipitation exposure among the candidates (1.25%). Texas's greatest seasonal precipitation exposure occurs in spring (1.10%), while Wisconsin's occurs in summer (0.92%). These patterns inform the timing of facility and operational checks; precipitation frequency alone does not measure flood probability.

### 4.4 Coverage and sensitivity

![Station eligibility in 2025](figures/weather_analytics_full_2000_2025/station_eligibility.png)

*Figure 3. Percentage of reporting stations meeting the baseline 180-day requirement in 2025; stations with no observation of the variable are excluded from the denominator.*

In 2025, approximately 95–97% of reporting temperature stations in each candidate state satisfied the annual requirement, versus 67–70% of reporting precipitation stations. Tightening eligibility from 180 to 330 valid days preserves each hazard's candidate order.

**Table 6. Exposure sensitivity to annual coverage requirements**

| Candidate | Heat: 180 → 330 days | Cold: 180 → 330 days | Rain: 180 → 330 days |
|---|---:|---:|---:|
| Texas | 16.41% → 16.07% | 0.58% → 0.61% | 0.81% → 0.78% |
| Iowa | 0.93% → 0.93% | 14.15% → 14.10% | 0.54% → 0.52% |
| Wisconsin | 0.27% → 0.26% | 16.27% → 16.25% | 0.37% → 0.36% |

*Source: production coverage_sensitivity.csv.*

Stricter coverage reduces the average eligible precipitation stations per year from 1,354 to 953 in Texas, 273 to 212 in Iowa, and 368 to 257 in Wisconsin. Despite that reduction, the rates change relatively little. Alternative weather thresholds also preserve each individual hazard's long-term candidate order. Absolute rates are threshold-dependent: Texas heat exposure ranges from 4.39% at 38°C to 30.65% at 32°C. Thus the individual hazard comparisons are stable under the tested assumptions; the composite ranking remains conditional on stakeholder weights.

## 5. Relative Weather-Exposure Index and Decision Support

### 5.1 Scoring design

A state must have at least ten valid years for each of the three weather indicators to qualify. Fifty states meet the requirement; DC lacks qualifying temperature estimates and is excluded rather than assigned zero exposure.

For each hazard, min–max normalization across the eligible national cohort converts the long-term rate to a 0–100 component score: 100 × (state rate − cohort minimum) / (cohort maximum − cohort minimum). Higher values denote greater relative exposure. The baseline composite is:

**Overall score = 0.40 × heat score + 0.35 × cold score + 0.25 × precipitation score.**

Weights are illustrative operating priorities, not estimated loss coefficients. The scorer rounds overall scores to two decimal places and uses state code to break ties; the published ranks follow that convention. A low score is preferable under the chosen weights; a component score of 100 means the highest observed rate in the eligible cohort, not 100% probability or risk.

### 5.2 Baseline comparison

**Table 7. Relative exposure scores and national ranks**

| Candidate | Heat | Cold | Precipitation | Overall | National rank (of 50) |
|---|---:|---:|---:|---:|---:|
| Wisconsin | 1.59 | 59.08 | 20.22 | **26.37** | 25 |
| Iowa | 5.65 | 51.38 | 30.32 | **27.82** | 31 |
| Texas | 100.00 | 2.10 | 46.33 | **52.32** | 50 |

*Source: production candidate_scores.csv and state_ranking.csv.*

![Baseline relative exposure scores](experiments/risk_assessment_full_2000_2025/candidate_scores.png)

*Figure 4. Candidate composite scores, 2000–2025. Lower scores indicate lower relative exposure under baseline weights.*

Wisconsin's lower heat and heavy-precipitation scores offset its higher severe-cold score relative to Iowa. The difference is small, so the baseline results do not justify excluding Iowa. Texas's much larger heat contribution makes it the highest-scoring of the three candidates.

### 5.3 Sensitivity to business priorities

**Table 8. Composite scores under four business-priority scenarios (lower is preferable)**

| Scenario (heat / cold / rain weights) | WI | IA | TX | Candidate order |
|---|---:|---:|---:|---|
| Baseline (40% / 35% / 25%) | 26.37 | 27.82 | 52.32 | WI → IA → TX |
| Heat priority (70% / 20% / 10%) | 14.95 | 17.26 | 75.05 | WI → IA → TX |
| Cold priority (20% / 70% / 10%) | 43.70 | 40.13 | 26.10 | TX → IA → WI |
| Precipitation priority (15% / 15% / 70%) | 23.26 | 29.78 | 47.74 | WI → IA → TX |

*Source: production weight_sensitivity.csv. Normalized component scores and the eligible cohort are held fixed.*

Wisconsin leads in three of the four tested scenarios, while Texas leads when severe cold receives 70% of the total weight. This reversal is decision-relevant: weather exposure is multidimensional, and no universal location ranking should be asserted independently of the operator's priorities. The approach makes those assumptions visible rather than hiding them inside a single opaque risk model.

## 6. Business Recommendations

| Candidate | Screening recommendation | Due-diligence focus |
|---|---|---|
| Wisconsin | Investigate first under baseline, heat-priority and precipitation-priority scenarios. | Winter shelter, water-line freeze protection, access and contingency planning. |
| Iowa | Keep on the baseline shortlist; its score is close to Wisconsin's and cold exposure is lower. | Winter protection, drainage and access during summer precipitation events. |
| Texas | Investigate first if avoiding severe cold dominates; otherwise evaluate as a heat-sensitive alternative. | Shade, ventilation, cooling capacity, reliable water supply and heat contingency planning from spring through autumn. |

Before selecting a site, the operator should (1) confirm the relative importance of each hazard based on species, production system, and facility design; (2) compare specific candidate sites with local station or spatially representative observations; and (3) estimate mitigation costs and assess water, infrastructure, land, and market constraints. Recompute the exposure index when priorities change. The existing aggregate tables allow new weight scenarios to be tested without repeating the high-volume ETL.

## 7. Limitations, Applicability, and Next Steps

- **Representativeness:** Station density and reporting change across space and time. Equal weighting does not correct spatial clustering or reflect livestock populations; statewide averages can mask local conditions.
- **Hazard definitions:** Daily temperature and precipitation omit humidity, wind, duration of events, compound hazards, and animal-specific vulnerability. Heavy precipitation is not a direct measure of flood risk. Thresholds and weights are assumptions, and composite scores are relative to the eligible cohort.
- **Temporal inference:** Historical OLS slopes are descriptive; no causal, significance, or future-climate claims are made. Coverage requirements improve consistency but do not eliminate missingness or seasonal selection bias.
- **Engineering evidence:** The storage benchmark is a three-repeat sample experiment on one environment. Further evaluation on the full dataset, larger resources, and diverse query patterns would be required to quantify scale-out behavior.
- **Economic decision:** No livestock loss, farm productivity, mitigation-cost, or profitability data were included. A follow-up study should connect local weather indicators with livestock distribution, facility characteristics, and observed outcomes before estimating economic risk.

The project's practical contribution is the integration of a repeatable big-data workflow with a transparent business scenario analysis. Its modular outputs enable comparison and sensitivity testing while keeping high-volume computation separate from presentation. The prototype supports evidence-based preliminary location screening, not a definitive investment recommendation.

## 8. Reproducibility and References

The production analytics ran on Spark 4.0.5 with local[2] and the baseline configuration in [config/settings.json](../config/settings.json). The recorded input contains 169,067,020 station-day records for 2000–2025; [run metadata](experiments/weather_analytics_full_2000_2025/run_metadata.json) documents the source label, period, thresholds, coverage requirements and runtime. The one-year pilot and synthetic smoke test were used for development and validation; neither supplies the empirical conclusions in this report.

- NOAA National Centers for Environmental Information. [GHCN-Daily annual observation files](https://www.ncei.noaa.gov/pub/data/ghcn/daily/by_year/); [station metadata](https://www.ncei.noaa.gov/pub/data/ghcn/daily/ghcnd-stations.txt); [record and quality-flag documentation](https://www.ncei.noaa.gov/pub/data/ghcn/daily/readme.txt).
- [Project source repository and execution instructions](https://github.com/TeachMeCodePleaz/livestock-weather-risk); [cleaned dataset release](https://github.com/TeachMeCodePleaz/livestock-weather-risk/releases/tag/noaa-data-2000-2025).
- Data engineering: [ETL notebook](../notebooks/01_data_processing.ipynb), [ETL module](../src/livestock_weather/etl.py), and [engineering section](sections/data_engineering.md).
- Weather analytics: [production runner](../scripts/run_weather_analytics.py), [analysis notebook](../notebooks/02_weather_analysis.ipynb), [methodology](sections/analytical_methodology.md), [findings](sections/weather_analytics_findings.md), and [production CSV results](experiments/weather_analytics_full_2000_2025/).
- Decision support: [scoring notebook](../notebooks/03_risk_assessment.ipynb), [scoring module](../src/livestock_weather/scoring.py), [ranking and scenario outputs](experiments/risk_assessment_full_2000_2025/), and [decision-support section](sections/risk_assessment_and_decision_support.md).
- [Integrated final demonstration](../notebooks/final_demo.ipynb), which presents the published NOAA results without requiring full data reprocessing.
