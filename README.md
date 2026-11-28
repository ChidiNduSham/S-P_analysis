# AnalystLab Africa — Week 6, Track B: Data Science

## Project
**Statistical Analysis and Time-Series Investigation of S&P 500 Stock Performance**

This project analyses the supplied S&P 500 daily stock-price dataset (2014–2017) for five selected securities: AAPL, MSFT, AMZN, GOOGL and JPM.

## Folder contents
- `AnalystLab_Week6_Track_B_Data_Science.ipynb` — completed Jupyter notebook with executed outputs and interactive Plotly charts.
- `data/S&P 500 Stock Prices 2014-2017.csv` — original supplied dataset, preserved unchanged.
- `Data_Science_Report.pdf` — written report with research design, statistical results and limitations.
- `Implementation_Guide.docx` — implementation and reproduction guide.
- `requirements.txt` — Python dependencies.

## Setup
Use Python 3.10 or later. From this folder:

```bash
python -m venv .venv
```

Activate the environment:

**Windows**
```bash
.venv\Scripts\activate
```

**macOS/Linux**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter lab
```

Open `AnalystLab_Week6_Track_B_Data_Science.ipynb` and run all cells from top to bottom.

## Analysis scope
The notebook covers:
1. Research questions and stock selection.
2. Dataset dimensions, symbols, date coverage, types, missing values, duplicates, incomplete histories and OHLC consistency checks.
3. Chronological preparation and daily percentage-return calculation.
4. Exploratory analysis and Plotly visualisations.
5. Descriptive price, return and volatility statistics.
6. Three hypothesis tests using SciPy (one-sample t-tests with Holm adjustment, Spearman correlations and Friedman test).
7. Statsmodels time-series analysis (rolling measures, STL decomposition, ACF and Ljung–Box diagnostics).
8. Pearson/Spearman correlation analysis.
9. Year-by-year closing-price comparisons.
10. Conclusions, recommendations and limitations.

## Key findings
- AMZN had the highest mean daily return (0.1244%) and highest annualised historical volatility (29.60%) among the selected stocks.
- No selected stock had a mean daily return significantly different from zero after Holm adjustment at the 5% level.
- Trading volume was not significantly associated with signed daily returns; it was moderately positively associated with absolute daily returns for all five stocks.
- The Friedman test did not find statistically significant differences among the five matched daily-return series (p = 0.3898).
- Pairwise daily-return Pearson correlations were positive and moderate (approximately 0.282–0.574).

## Important limitations
- Dataset coverage is historical (2014–2017), not current.
- The five stocks are a purposive sample and do not represent the full S&P 500.
- The supplied file does not document adjusted-close, dividend or corporate-action treatment.
- Daily returns can be heavy-tailed, heteroskedastic and serially dependent.
- Correlation does not imply causation; no fundamentals, macroeconomic data, news or transaction costs are modelled.
- Results are not investment advice or predictions of future prices.

## Reproducibility notes
- The original CSV is not overwritten.
- Returns are calculated separately by ticker after sorting by date.
- The first return per ticker is undefined and excluded from return-based tests.
- No values are imputed for the selected stocks because their OHLCV records are complete.
- Outlier flags are retained for review rather than automatically deleted.
