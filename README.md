# Multi-Asset Pairs Trading

Research framework for multi-asset pairs trading using rolling walk-forward optimisation, volatility-adjusted signals, and out-of-sample statistical arbitrage evaluation.

This repository contains research developed as part of the Master of Financial Mathematics program at UNSW Sydney, focusing on statistical arbitrage and multi-asset pairs trading frameworks.

## Overview

This project explores systematic pairs trading strategies across multiple equity pairs using:
- Cointegration-based spread construction
- Rolling hedge ratio estimation
- Z-score mean reversion signals
- Volatility-adjusted thresholds
- Walk-forward out-of-sample backtesting
- Ensemble signal frameworks
- Multi-asset portfolio construction

The framework was developed to investigate the robustness and scalability of statistical arbitrage models under realistic out-of-sample evaluation settings.

## Files

### `PairsTrading.ipynb`
Baseline single-pair trading framework using rolling spread normalisation and walk-forward evaluation.

### `MultiAssetPairsTrading.ipynb`
Extension to multi-pair portfolio construction and cross-asset evaluation.

### `UpgradedMultiModel.ipynb`
Enhanced modelling framework with additional optimisation and signal generation techniques.

### `CreatingFinalAlgorithmWithLargeUniverse.ipynb`
Large-universe asset selection framework integrating portfolio construction, filtering, and final model evaluation.

## Methodology

The project uses rolling walk-forward evaluation to avoid data leakage and ensure all results are strictly out-of-sample.

Core modelling components include:
- OLS hedge ratio estimation
- Spread normalisation using rolling z-scores
- EWMA volatility estimation
- Dynamic signal thresholding
- Portfolio-level signal aggregation
- Transaction cost modelling
- Multi-period optimisation
- Performance evaluation using Sharpe ratio, return, and drawdown metrics

## Technologies

- Python
- pandas
- numpy
- statsmodels
- matplotlib
- yfinance

## Disclaimer

This repository is intended for research and educational purposes only and does not constitute financial advice.
