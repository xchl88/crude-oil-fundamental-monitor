# Inventories, curve structure and the Brent–WTI spread

Weekly sample 2010-01-08 – 2024-03-29 (743 WPSR weeks). Prices taken at the Wednesday WPSR release date (prior trading day if a holiday). Inventory variables are **actual** weekly changes; without consensus forecasts these are not surprises, and the results are associations, not causal estimates.

## 1. Stock levels vs curve structure

**WTI M1–M2 ($/bbl) on stock deviation from 5-yr same-week mean (million bbl)** (n = 743, R² = 0.364, Newey-West SE, 4 lags)

| Variable | Coef. | t-stat | p-value |
|---|---:|---:|---:|
| const | -0.0142 | -0.20 | 0.839 |
| cushing_stocks_dev | -0.0295 | -6.31 | 0.000 |
| crude_stocks_dev | -0.0028 | -1.95 | 0.051 |

WTI M1–M2 by quartile of Cushing stocks vs 5-yr norm:

| cushing_stocks_dev   |   count |   mean |   median |   share backwardated |
|:---------------------|--------:|-------:|---------:|---------------------:|
| Q1 (tightest)        |     186 |   0.65 |     0.47 |                 0.82 |
| Q2                   |     186 |  -0.05 |    -0.06 |                 0.41 |
| Q3                   |     185 |  -0.58 |    -0.38 |                 0.07 |
| Q4 (loosest)         |     186 |  -0.65 |    -0.53 |                 0.01 |

## 2. Weekly changes

**Weekly change in WTI M1–M2 ($/bbl) on weekly stock changes (million bbl)** (n = 743, R² = 0.026, Newey-West SE, 4 lags)

| Variable | Coef. | t-stat | p-value |
|---|---:|---:|---:|
| const | 0.0029 | 0.22 | 0.828 |
| crude_stocks_chg_mb | -0.0029 | -1.11 | 0.268 |
| cushing_stocks_chg_mb | -0.0312 | -2.49 | 0.013 |
| gasoline_stocks_chg_mb | -0.0134 | -1.38 | 0.169 |
| distillate_stocks_chg_mb | 0.0065 | 0.56 | 0.578 |

**Weekly WTI front-month log return (%) on weekly stock changes (million bbl)** (n = 743, R² = 0.028, Newey-West SE, 4 lags)

| Variable | Coef. | t-stat | p-value |
|---|---:|---:|---:|
| const | 0.0259 | 0.13 | 0.900 |
| crude_stocks_chg_mb | -0.1191 | -2.65 | 0.008 |
| cushing_stocks_chg_mb | -0.4056 | -2.57 | 0.010 |
| gasoline_stocks_chg_mb | -0.1325 | -1.20 | 0.230 |
| distillate_stocks_chg_mb | -0.0169 | -0.11 | 0.915 |

## 3. Regimes: tight vs well-supplied Cushing

**Δ M1–M2 on Cushing change, interacted with a tight-Cushing dummy (stocks below 5-yr norm)** (n = 743, R² = 0.022, Newey-West SE, 4 lags)

| Variable | Coef. | t-stat | p-value |
|---|---:|---:|---:|
| const | 0.0180 | 1.08 | 0.281 |
| cushing_stocks_chg_mb | -0.0190 | -1.11 | 0.267 |
| cush_x_tight | -0.0320 | -1.32 | 0.187 |
| tight | -0.0399 | -1.51 | 0.130 |

## 4. Brent–WTI spot spread (2016+, after the US export ban was lifted)

**Brent–WTI spot ($/bbl) on Cushing deviation (million bbl) and US crude exports (mb/d)** (n = 431, R² = 0.243, Newey-West SE, 4 lags)

| Variable | Coef. | t-stat | p-value |
|---|---:|---:|---:|
| const | 3.0307 | 6.35 | 0.000 |
| cushing_stocks_dev | -0.0703 | -3.63 | 0.000 |
| exports_mbd | 0.3672 | 2.23 | 0.026 |

## 5. Robustness of the level regression (section 1)

**Residual diagnostics**

| Test | Result | Reading |
|---|---:|---|
| Durbin-Watson | 0.26 | strong positive autocorrelation (2 = none) |
| Residual autocorrelation, lag 1 / 4 / 13 weeks | 0.87 / 0.48 / 0.13 | residual persistence fades over about a quarter |
| Ljung-Box p, 4 / 13 / 52 lags | 0.000 / 0.000 / 0.000 | no white-noise residuals at any horizon |
| Breusch-Pagan p | 0.25 | no evidence of heteroskedasticity |
| Skewness / kurtosis | -2.9 / 26 | fat left tail (April 2020) |
| ADF p on residuals | 0.000 | residuals stationary: not a spurious levels regression |

**Standard errors under longer Newey-West windows** (4 lags is the section 1 default; with residual autocorrelation this persistent, longer windows are the safer reading)

| Lags | t (Cushing) | t (US crude) | p (US crude) |
|---:|---:|---:|---:|
| 4 | -6.31 | -1.95 | 0.051 |
| 13 | -4.79 | -1.40 | 0.161 |
| 26 | -4.16 | -1.20 | 0.232 |
| 52 | -3.60 | -1.05 | 0.295 |

**Alternative specifications** (Newey-West SE, 13 lags)

| Specification | n | R² | Cushing coef. | t (Cushing) |
|---|---:|---:|---:|---:|
| Section 1 as estimated | 743 | 0.364 | -0.0295 | -4.79 |
| Cushing deviation only | 743 | 0.356 | -0.0364 | -7.65 |
| Excluding 2020-03 to 2020-06 | 726 | 0.491 | -0.0314 | -5.07 |
| 2010–2014 only | 260 | 0.336 | -0.0399 | -4.77 |
| 2015–2019 only | 261 | 0.526 | -0.0159 | -1.86 |
| 2020–2024 only | 222 | 0.313 | -0.0309 | -1.90 |
| Weekly first differences (all variables) | 742 | 0.010 | -0.0251 | -2.71 |

## 6. Out-of-sample check of the level regression

Stocks and the spread are observed in the same WPSR week, so this tests whether the relationship holds on data the model has not seen, as a fair-value estimate; it is not a forecast. OOS R² compares the model with the training-sample mean of M1–M2 and uses no test-period information.

**Fixed split**

| Estimated on | Tested on | Weeks (train / test) | OOS R² | R² around test-period mean | Correlation |
|---|---|---:|---:|---:|---:|
| 2010–2016 | 2017–2024 | 365 / 378 | 0.44 | 0.23 | 0.48 |
| 2010–2018 | 2019–2024 | 469 / 274 | 0.38 | 0.22 | 0.53 |
| 2010–2020 | 2021–2024 | 573 / 170 | 0.57 | 0.02 | 0.63 |

**Expanding window:** re-estimated every week from Jan 2015, each week predicted with coefficients from earlier weeks only (n = 483).

| Measure | Model | Benchmark |
|---|---:|---|
| OOS R² | 0.37 | historical mean of M1–M2 (scores 0 by construction) |
| OOS R², excluding 2020-03 to 2020-06 | 0.55 | historical mean (scores 0) |
| Correlation with actual | 0.61 | |
| Sign right (backwardation vs contango) | 82% | 62%: historical majority sign |
| RMSE ($/bbl) | 0.78 | 0.37: last week's spread |

The fixed-split R² around the test-period mean is low for 2021–2024: the model separates contango years from backwardation years better than it tracks moves within one period. Last week's spread tracks this week's more closely than the model does, so the relationship describes where the spread sits relative to stocks, not where it goes next.

## Key findings
1. **Stock levels explain curve structure; weekly changes barely do.** Deviations of Cushing and total US crude stocks from seasonal norms (5-yr same-week mean) explain 36% of the variation in WTI M1–M2 in sample (OLS, weekly 2010–2024). Cushing carries the result: alone it accounts for 35.6 of the 36.4 percentage points, and total US crude stocks lose significance once the standard errors allow for the persistent residuals (p = 0.16 at 13 Newey-West lags). Each 1 mb of Cushing below normal goes with ~$0.029/bbl more backwardation, and the tightest Cushing quartile was backwardated 82% of the time vs 1% in the loosest.
2. **The level relationship holds out of sample, as fair value rather than forecast.** Re-estimated weekly from 2015 with past data only, it explains 37% of M1–M2 variation against the historical mean (55% excluding the 2020 super-contango) and gets backwardation vs contango right 82% of the time (62% for the historical majority sign). Last week's spread is the closer guide to this week's (RMSE $0.37 vs $0.78), and in first differences the fit drops to R² 0.01: stocks and the spread move together over months, not week to week.
3. **Weekly inventory changes have the expected sign but little explanatory power** (R² 0.03 for the spread, 0.03 for returns). A 1 mb Cushing draw goes with ~$0.031/bbl spread tightening; headline crude changes are not significant for the spread. Without consensus data, these are actual changes, not surprises.
4. **No significant evidence that Cushing changes matter more when Cushing is tight** (interaction p = 0.19). The point estimate has the expected sign, but the data do not support claiming a regime difference.
5. **Brent–WTI is wider when Cushing is tight and US exports are high** (2016+), consistent with WTI pricing as the export barrel that has to move overseas; this is an association.

## Reading the results
- Coefficients are associations over 2010–2024; regimes shift (the 2020 super-contango, the 2022 war premium), so treat magnitudes as indicative.
- The level regression's residuals are highly persistent (week-to-week autocorrelation 0.87), so its 743 weeks carry much less independent information than the count suggests; read its t-statistics with the longer Newey-West windows in section 5.
- Within 2015–2019 and 2020–2024 alone, the Cushing coefficient keeps its sign but is not significant at 13 lags (t = -1.86 and -1.90); the full-sample estimate leans on the contrast between contango and backwardation regimes.
- The 2026 Hormuz disruption is far outside this sample; the current Brent–WTI and time-spread levels are driven by a seaborne supply shock that US inventory data cannot capture on its own.
