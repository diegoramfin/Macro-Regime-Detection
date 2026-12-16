# Macro Regime Detection

Cluster US macro conditions into four regimes with KMeans and a Gaussian hidden Markov model, then compare SPY returns across regimes.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Macro-Regime-Detection/blob/main/macro_regime_detection.ipynb)

## Data

Monthly, 2000 to 2024: unemployment, CPI, 10y and 2y Treasury yields and WTI crude from FRED; SPY from Yahoo Finance.

## What is inside

- Five standardised features: unemployment, CPI inflation (YoY), 10y yield, oil price and the 10y-2y term spread
- KMeans and a full-covariance Gaussian HMM, four regimes each
- Regime counts, mean SPY return by regime and a heatmap of each regime's macro profile
- SPY growth of $1 shaded by HMM regime

## Results from the saved run

| HMM regime | Months | Mean monthly SPY return | Profile |
| --- | --- | --- | --- |
| 2 | 92 | 1.14% | High unemployment, steep curve (recoveries) |
| 1 | 69 | 0.82% | High inflation, high yields, inverted curve |
| 0 | 78 | 0.77% | Low yields, low unemployment |
| 3 | 49 | 0.02% | High yields, cheap oil |

## Running it

Open the notebook in Colab and run all cells; the first cell installs what it needs (yfinance, hmmlearn, scikit-learn, seaborn). Locally, install the same packages with pip and run it in Jupyter. Data downloads need an internet connection and no API key.

## Known limitations

- Regimes are fitted on the full sample and describe history; they are not real-time signals.
- Macro data is used as of month-end with no publication lag, and later revisions are included.
- Four regimes on about 290 months leaves the smallest regime with around 50 observations.

## License

MIT
