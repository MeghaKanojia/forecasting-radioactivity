# ☢️ Forecasting Monthly Atmospheric Radioactivity — Czech Republic

A comparative time-series forecasting study evaluating **SARIMA, ETS, and TBATS** models on monthly atmospheric radioactivity data from the Czech Republic (2012–2020), achieving a best out-of-sample **RMSE of 22.26** with SARIMA.

---

## 📌 Table of Contents
- [Problem Statement](#problem-statement)
- [Results Summary](#results-summary)
- [Why the Czech Republic](#why-the-czech-republic)
- [Dataset](#dataset)
- [Methodology](#methodology)
- [Model Comparison](#model-comparison)
- [Key Findings](#key-findings)
- [Project Structure](#project-structure)
- [How to Run](#how-to-run)
- [Tech Stack](#tech-stack)

---

## Problem Statement

Environmental radioactivity is continuously monitored across Europe to detect abnormal radiation trends and identify potential contamination events. This project builds a robust time-series forecasting pipeline that predicts **monthly atmospheric radioactivity levels** for the Czech Republic using historical measurements from 2012–2020.

Accurate forecasting is critical for:
- Early detection of abnormal radiation increases
- Assessing baseline environmental exposure
- Helping regulatory agencies plan monitoring strategies
- Understanding long-term environmental stability

**Metric:** Root Mean Squared Error (RMSE) on a held-out test set — chosen because large forecast errors in a public health context are disproportionately dangerous.

---

## Results Summary

| Model | In-Sample RMSE | In-Sample MAE | **Test RMSE** | **Test MAE** | **Test MASE** |
|---|---|---|---|---|---|
| SARIMA | 42.84 | 33.45 | **22.26** | **18.87** | **0.434** |
| ETS | 41.04 | 30.35 | 26.02 | 19.67 | 0.453 |
| TBATS | 49.54 | 34.26 | 24.17 | 20.24 | 0.466 |

**Key inversion:** ETS had the best in-sample fit but SARIMA won decisively on the test set — lower RMSE, MAE, and MASE across the board. SARIMA generalised better because `auto.arima()` selected a simpler, more robust model structure that avoided overfitting the training seasonality.

---

## Why the Czech Republic

Out of all EU countries in the EURDEP dataset, the Czech Republic was selected through data-driven EDA because it showed:

- **Strong, consistent annual seasonality** — clear winter peaks, spring dips, autumn rises, statistically significant across all years
- **Stable long-term trend** — smooth multi-year behaviour with limited measurement crashes and no erratic spikes
- **Excellent statistical diagnostics** — ADF & KPSS indicate near-stationarity, STL decomposition reveals clean seasonality + smooth trend, Ljung–Box test confirms SARIMA residuals behave as white noise
- **Environmental justification** — Czech Republic has some of the highest natural radon levels in Europe (granite geology), two major nuclear power plants (Temelín and Dukovany), and legacy uranium mining regions (Jáchymov, Příbram) — producing stable, seasonally-driven background radiation that forecasting models can exploit

Countries like Romania and Bulgaria were ruled out due to high noise, erratic spikes, and absence of stable seasonality.

---

## Dataset

| Source | Description |
|---|---|
| **EURDEP** (European Radiological Data Exchange Platform) | Near-real-time environmental radiation measurements across Europe |
| **Primary source** | [JRC Data Catalogue — European Commission](https://data.jrc.ec.europa.eu/dataset/f6ab493b-9381-4b39-98f9-b6ac1ade73ca) ← recommended |
| **Alternative** | [Google Drive](https://drive.google.com/drive/folders/1TVWzf29E9BD0Y8DMFIUeaw07p4lIadv2?usp=drive_link) (pre-processed year files ready to use) |

> ⚠️ **Data not included in this repository** — individual year files exceed 25 MB each and cannot be hosted on GitHub. Download instructions are in the [How to Run](#how-to-run) section below.

**Raw data fields:** `SAM_BEGINDATETIME`, `SAM_ENDDATETIME`, `COUNTRY_NAME`, `MEA_STANDARDACTIVITYVALUE`

**Final time series:** `ts_czech` — monthly mean atmospheric radioactivity, Czech Republic, 2012–2020 (96 observations)

**Files needed:** `year_2012.csv` through `year_2020.csv` (one CSV per year, merged in preprocessing)

### Statistical Characteristics

| Property | Result |
|---|---|
| ADF test | p = 0.09116 — does not reject non-stationarity |
| KPSS test | p = 0.1 — does not reject stationarity |
| Interpretation | Likely trend-stationary |
| Seasonality | Strong annual cycle — ACF spikes at lags 12 and 24 |
| Missing values | None after monthly aggregation (na.rm = TRUE) |

---

## Methodology

### Data Preprocessing (R)

1. Load 9 year-wise CSVs (`year_2012.csv` → `year_2020.csv`) and row-bind into a single data frame
2. Filter top 15 countries by record count, select Czech Republic
3. Parse `SAM_BEGINDATETIME` as POSIXct (UTC)
4. Floor timestamps to month start → group by month → compute `mean(MEA_STANDARDACTIVITYVALUE)`
5. Convert to formal `ts` object with `frequency = 12`

### Time Series Decomposition

The STL decomposition below breaks the series into its trend, seasonal, and remainder components — confirming strong annual seasonality and a smooth underlying trend suitable for SARIMA modelling.

![Time Series Components](images/timeSeries_components.png)

### Stationarity & Autocorrelation

The ACF plot shows slow decay with clear spikes at lags 12 and 24, confirming strong annual seasonality. The PACF cuts off sharply after lag 1, guiding the autoregressive order selection in `auto.arima()`.

![ACF Plot](images/acf_czech.png)

![PACF Plot](images/pacf_czech.png)

### Train / Test Split

| Set | Period | Observations |
|---|---|---|
| Training | Jan 2012 – Dec 2019 | 96 months |
| Test | Jan 2020 – Dec 2020 | 12 months |

Models were fit on training data only. Forecasts generated for a 12-month horizon and compared to held-out test actuals.

### Models

**1. SARIMA** — Seasonal ARIMA (Box & Jenkins, 1970). Handles non-seasonal (p, d, q) and seasonal (P, D, Q) autocorrelation and differencing. `auto.arima()` used for automated order selection.

**2. ETS** — Error, Trend, Seasonality state-space model (Hyndman et al., 2008). Models error, trend, and seasonality as additive or multiplicative components. `ets()` performs automated model selection.

**3. TBATS** — Trigonometric, Box-Cox, ARMA errors, Trend, Seasonality (De Livera et al., 2011). Uses Fourier-based trigonometric functions to represent complex or multiple seasonal cycles without requiring integer frequencies.

---

## Model Comparison

### In-Sample vs Out-of-Sample

The most important finding is the **inversion between in-sample and out-of-sample performance**:

- ETS and TBATS overfit training seasonality — they modelled a multiplicative seasonal pattern that proved more volatile than the 2020 test period, inflating prediction errors
- SARIMA underfitted slightly in training but generalised best — `auto.arima()` selected a simpler, more robust model specification that captured the essential structure without memorising noise

### Actual vs Forecast — Test Set (2020)

The plot below overlays all three model forecasts against actual 2020 observations. SARIMA tracks the actual series most closely throughout the year.

![Actual vs Forecast](images/actual_vs_forecast_test.png)

### Per-Month Absolute Forecast Errors

SARIMA (green) consistently achieves the lowest absolute error across all 12 test months. The advantage is most pronounced in February and December — the most volatile months.

![Absolute Forecast Errors](images/abs_forecast_err.png)

---

## Key Findings

- **Simpler models generalise better on this task** — SARIMA's best test RMSE (22.26) beat ETS (26.02) and TBATS (24.17) despite ETS winning on in-sample fit
- **In-sample accuracy is not a reliable proxy for forecast quality** — rankings inverted completely between training and test evaluation
- **Strong seasonality + near-stationarity = SARIMA's sweet spot** — the Czech data structure played to SARIMA's strengths
- **Ethical dimension** — minimising RMSE on unseen data is not just a technical choice but a public health responsibility; under-forecasting radiation is a Type II error with real-world consequences

### Limitations

The model is univariate — it forecasts future values using past values only, with no sensitivity to external drivers (meteorological events, thermal inversions, industrial incidents). Future extensions could use SARIMAX with exogenous variables (precipitation, wind direction), multivariate VAR models across neighbouring countries (Germany, Poland), or LSTM networks to capture non-linear dynamics.

---

## Project Structure

```
forecasting-radioactivity/
├── radioactivityPrediction_mk.Rmd    # Full R Markdown — preprocessing, modelling, forecasting
├── images/
│   ├── timeSeries_components.png     # STL decomposition plot
│   ├── acf_czech.png                 # Autocorrelation function plot
│   ├── pacf_czech.png                # Partial autocorrelation function plot
│   ├── actual_vs_forecast_test.png   # All 3 model forecasts vs actuals (2020)
│   └── abs_forecast_err.png          # Per-month absolute errors comparison
├── dataset/                          # ⚠️ NOT included — download separately (see How to Run)
│   ├── year_2012.csv
│   ├── ...
│   └── year_2020.csv
└── README.md
```

---

## How to Run

### Prerequisites

Install required R packages:
```r
install.packages(c("readr", "tidyverse", "dplyr", "forecast", "tseries", "ggplot2"))
```

### Steps

1. Clone the repo
2. **Download the dataset** — files are too large for GitHub (each year file exceeds 25 MB). Two options:

   **Option A — JRC Data Catalogue (recommended, original source):**
   - Go to [JRC Data Catalogue — European Commission](https://data.jrc.ec.europa.eu/dataset/f6ab493b-9381-4b39-98f9-b6ac1ade73ca)
   - Download data for each year individually: 2012, 2013, 2014, 2015, 2016, 2017, 2018, 2019, 2020
   - Rename each downloaded file to match: `year_2012.csv`, `year_2013.csv`, ... `year_2020.csv`

   **Option B — Google Drive (pre-processed, ready to use):**
   - Download all files directly from [this Google Drive folder]([https://drive.google.com/drive/folders/1TVWzf29E9BD0Y8DMFIUeaw07p4lIadv2?usp=drive_link](https://drive.google.com/drive/folders/1TVWzf29E9BD0Y8DMFIUeaw07p4lIadv2?usp=sharing))
   - Files are already named and formatted correctly

   In both cases, place all downloaded files inside a `dataset/` folder in the same directory as the `.Rmd` file.

4. **Update the file paths** in the data loading section of `radioactivityPrediction_mk.Rmd` to match where you saved the `dataset/` folder on your machine:

```r
# Change these paths to match your local directory structure
df_2012 <- read_csv("dataset/year_2012.csv")
df_2013 <- read_csv("dataset/year_2013.csv")
df_2014 <- read_csv("dataset/year_2014.csv")
df_2015 <- read_csv("dataset/year_2015.csv")
df_2016 <- read_csv("dataset/year_2016.csv")
df_2017 <- read_csv("dataset/year_2017.csv")
df_2018 <- read_csv("dataset/year_2018.csv")
df_2019 <- read_csv("dataset/year_2019.csv")
df_2020 <- read_csv("dataset/year_2020.csv")
```

> **Tip:** The simplest approach is to place the `dataset/` folder in the same directory as the `.Rmd` file and use relative paths as shown above. If you store it elsewhere, use the full absolute path (e.g. `"C:/Users/YourName/Documents/dataset/year_2012.csv"` on Windows or `"/home/yourname/dataset/year_2012.csv"` on Mac/Linux).

5. Open `radioactivityPrediction_mk.Rmd` in RStudio
6. Click **Knit** to run the full pipeline and generate the output report

---

## Tech Stack

| Tool | Role |
|---|---|
| **R / RStudio** | Primary analysis environment |
| **forecast** | SARIMA (`auto.arima`), ETS (`ets`), TBATS (`tbats`) |
| **tseries** | ADF stationarity test |
| **tidyverse / dplyr** | Data wrangling and aggregation |
| **ggplot2** | Visualisations |
| **R Markdown** | Reproducible report generation |

---

## Author

**Megha Kanojia**
