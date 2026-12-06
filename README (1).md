# UPI Transaction Trends & 2027 Growth Forecast (India)

Analysis and forecasting of India's monthly **UPI (Unified Payments Interface)** transaction volume using data published by **NPCI**.

> **Problem statement:** Using monthly UPI data from 2024 to 2026, understand the trends in transaction volume and forecast how much it will grow in the following year.

**Author:** Mohammad Ali Juber Khan

---

## Key Results

| Scenario | Method | 2026 volume | 2027 volume | Growth |
|---|---|---|---|---|
| Low | Logistic (S-curve) | ~281 bn | ~326 bn | **+15.8%** |
| **Base** | **Damped Holt (ETS)** | ~281 bn | ~327 bn | **+16.2%** |
| High | Log-linear (last 12 months) | ~281 bn | ~339 bn | **+20.4%** |

**Headline:** UPI volume is expected to grow by roughly **16% in 2027** (plausible range ~16-20%), reaching about 327 bn transactions.

2026 volume = Jan-Nov 2026 actuals + forecast for Dec 2026. Figures are rounded.

### Main findings

1. **Strong growth:** monthly volume rose from ~13.9 bn (Jun 2024) to ~24.7 bn (Nov 2026), about +78%.
2. **Growth is slowing:** year-on-year growth in daily volume fell from ~30-35% (mid-2025) to ~21% (Nov 2026). UPI follows a decaying S-curve, not a straight line.
3. **Value grows slower than volume:** average ticket size fell from ~Rs 1,445 to ~Rs 1,260, meaning more small everyday payments.
4. **Seasonality is mild.** Feb dips and Mar jumps in raw monthly totals are mostly caused by the number of days in the month. Using *average daily volume* removes this. A small festive bump appears in October.

---

## Data

- **Source:** [NPCI - UPI Product Statistics](https://www.npci.org.in/) (monthly statistics, published by NPCI)
- **Files used** (one Excel file per financial year):
  - `Product-Statistics-UPI-Upi-monthly-statistics-2024-25-monthly.xlsx`
  - `Product-Statistics-UPI-Upi-monthly-statistics-2025-26-monthly.xlsx`
  - `Product-Statistics-UPI-Upi-monthly-statistics-2026-27-monthly.xlsx`
- **Columns:** Month, Volume (Mn), Avg. Daily Volume (Mn), Value (Cr), Avg. Daily Value (Cr)

### Data issues handled

| Issue | How it is handled |
|---|---|
| Numbers stored as text in the Excel files | Converted to numeric |
| Apr-May 2024 and Apr-May 2025 missing | Apr-May 2025 interpolated in log space and flagged as imputed (Apr-May 2024 fall before the series starts) |
| Dec 2026 is a partial month (~3 days) | Detected via `volume / daily volume` and dropped automatically |
| Different month lengths distort totals | Model **average daily volume**, then multiply by days in month |

---

## Methodology

1. **Clean and merge** the yearly files into one monthly series.
2. **EDA:** volume, daily volume, YoY growth, average ticket size.
3. **Models** (all forecast log of daily volume):
   - Naive baseline (repeat last value)
   - Log-linear trend (all data / last 12 months)
   - **Damped-trend Holt (ETS)**, the main model, because growth is fading
   - Logistic S-curve, which models saturation
4. **Validation:** rolling-origin backtest (train on the first *k* months, predict the next 6, then slide forward). Metric: MAPE.
5. **Forecast** Dec 2026 to Dec 2027 with low / base / high scenarios and an approximate 80% band (bootstrapped residuals).
6. **Growth:** calendar 2027 vs calendar 2026.

### Backtest results (lower is better)

| Model | MAPE % (avg 1-6 months ahead) | MAPE % (6 months ahead) |
|---|---|---|
| **Holt damped** | **1.09** | **1.30** |
| Logistic | 1.27 | 1.59 |
| Log-linear (last 12m) | 1.87 | 2.86 |
| Log-linear (all) | 3.96 | 5.68 |
| Naive | 5.56 | 9.34 |

---

## Repository Structure

```
.
├── README.md
├── UPI_Forecast.ipynb        # main notebook (EDA, models, backtest, forecast)
├── upi_forecast.py           # same pipeline as a command-line script
├── data/                     # put the NPCI .xlsx files here
└── outputs/
    ├── 01_eda.png
    ├── 02_forecast.png
    └── forecast_monthly.csv
```

---

## How to Run

### 1. Install dependencies

```bash
pip install pandas numpy matplotlib scipy statsmodels openpyxl jupyter
```

### 2. Add the data

Download the monthly UPI statistics from NPCI and place the `.xlsx` files in the `data/` folder.

### 3a. Run the notebook

Open `UPI_Forecast.ipynb`, set `DATA_DIR = "data"` in the first code cell, then **Run All**.

### 3b. Or run the script

```bash
python upi_forecast.py --data_dir data --out_dir outputs
```

Outputs (charts and `forecast_monthly.csv`) are saved in `outputs/`.

---

## Limitations

- Only about 28 real monthly data points, so the model choice is limited and the intervals are rough.
- Two interior months (Apr-May 2025) are imputed, which slightly flatters the backtest.
- External factors (regulation, MDR policy, new use cases such as credit on UPI, competition) are not modelled.
- The scenarios are indicative, not guarantees.

## Future Work

- Add NPCI's full monthly history (from 2016) to enable SARIMA / Prophet and a better-grounded saturation estimate.
- Forecast **transaction value** and average ticket size as well as volume.
- Add festive-season and day-of-week features.
- Build a small dashboard (Streamlit) for interactive scenarios.

## Tech Stack

Python, pandas, NumPy, SciPy, statsmodels, Matplotlib, Jupyter

## License

Choose a license for your repo (for example MIT). The data belongs to NPCI and is used here for educational analysis.
