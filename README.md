# EUR/USD Quantitative Trading & Dynamic Risk Management with FinBERT & XGBoost

Pilot study for the Master's Program in Finance (Data Science Track), Department of Information Management and Finance, National Yang Ming Chiao Tung University (NYCU).

## Overview
- **Macro & Rate Data**: Federal Reserve Economic Data (`DEXUSEU`, `DFF`, `ECBDFR`)
- **NLP Sentiment Extraction**: `ProsusAI/finbert` applied to FOMC, CPI, NFP, and ECB policy statements
- **Multi-Factor Modeling & Explainability**: Walk-Forward Out-of-Sample `XGBoost` classifier with `SHAP` feature attribution
- **Risk Control**: Target-volatility position sizing with transaction cost & slippage adjustment

## Key Results
![FinBERT Sentiment](chart1_finbert_sentiment.png)
![SHAP Feature Importance](chart2_shap_importance.png)
![Walk-Forward Backtest](chart3_oos_backtest.png)
