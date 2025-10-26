# USDC Peg Deviation: A Risk Analysis Project

This project provides a quantitative analysis of the **risk** associated with the USDC stablecoin, rather than its price.

## Project Overview

While it is obvious that a stablecoin like USDC will be worth approximately **$1.00**, predicting this price is not a useful challenge.
The real challenge is to model its **risk**. This project analyzes the small price movements (deviations) away from the $1.00 peg to understand when these changes become a threat to its stability.
Using time series models (ARMA-GARCH), this notebook transforms a simple analysis into an **anomaly detection system** for de-pegging risk.

### Key Goals

1.  **Model Deviations, Not Price:** The primary variable for this analysis is not the price itself, but the `Deviation = (USDC Price - 1.00)`.
2.  **Identify Volatility Clustering:** The model confirms that moments of high risk (large deviations) are not random but tend to cluster together.
3.  **Build a Risk Management Tool:** The final output is not a price prediction, but a quantitative tool that signals periods of instability.

## Methodology

The analysis in `USDC_Peg_Deviation_Analysis.ipynb` follows these steps:

1.  **Data Engineering:** A new target variable, `Deviation`, is created to represent the tiny changes from the $1.00 peg.
2.  **Stationarity Test:** An Augmented Dickey-Fuller (ADF) test is used to confirm that the deviation series is stationary (H1: Strong Mean Reversion).
3.  **ARMA Modeling:** An ARMA(p,q) model is fitted to the deviation data to model the autocorrelation found in the small price changes (H3: Deviations Are Not Noise).
4.  **GARCH Modeling:** A GARCH(1,1) model is then applied to the model's residuals to capture **volatility clustering** (H2). This means the model can identify when the *size* of the deviations is becoming larger and more unpredictable.

## Key Outcome: Dynamic Confidence Bands

The main achievement of this project is a model that generates **dynamic confidence bands**.
These bands are not static (like ±1%); they widen during periods of high volatility and tighten during periods of calm. When the USDC price deviation moves outside of these bands, the model objectively signals a moment of high instability.
This system serves as an **anomaly detection tool** for risk management.

## How to Run This Project

### Requirements

You will need the following Python libraries:
* pandas
* numpy
* matplotlib
* seaborn
* statsmodels
* arch

You can install them using:
```bash
pip install pandas numpy matplotlib seaborn statsmodels arch
