\# Canadian Recession Probability Model



\## Overview

A machine learning model that estimates the monthly probability of a Canadian 

recession using yield curve spreads and labour market indicators. Features 

live data retrieval via the FRED API, logistic regression with class-balanced 

weighting, and a real-time risk assessment updated each month.



\## Key Questions

\- Can yield curve and unemployment data predict Canadian recessions?

\- What is the current estimated probability of a Canadian recession?

\- How well does the model identify historical recession periods?



\## Data Sources

| Series | FRED ID | Description |

|--------|---------|-------------|

| 10yr GoC Bond Yield | IRLTLT01CAM156N | Long-term government bond yield |

| Canadian Prime Rate | MPRIME | Chartered bank prime lending rate |

| Unemployment Rate | LRUNTTTTCAM156S | Total unemployment rate, monthly |



All data retrieved live via the FRED API (Federal Reserve Bank of St. Louis).



\## Recession Dates

Canadian recession periods per C.D. Howe Institute Business Cycle Council:

\- 1990-04 to 1992-04 — Early 1990s recession

\- 2008-10 to 2009-05 — Global financial crisis

\- 2015-01 to 2015-06 — Oil price shock (technical recession)

\- 2020-03 to 2020-08 — COVID-19



\## Model

\*\*Logistic Regression with balanced class weights\*\*



Features (all lagged 6 months as leading indicators):

\- Yield spread (10yr GoC minus prime rate)

\- 3-month rolling average of unemployment rate change

\- Month-over-month change in yield spread



\## Model Performance

| Metric | Value |

|--------|-------|

| ROC-AUC | 0.716 |

| Recession Recall | 59% |

| Recession Precision | 15% |

| Overall Accuracy | 66% |



Note: Low precision reflects the inherent class imbalance (recession months 

are rare — 39 of 429 total months). Balanced class weighting prioritizes 

recession detection over false positive minimization.



\## Current Risk Assessment (June 2026)

| Indicator | Value |

|-----------|-------|

| 10yr-Prime Spread | -3.33pp (inverted) |

| Unemployment Rate | 6.5% |

| Recession Probability | 33.8% |

| Signal | MODERATE RISK |



\## Charts

| File | Description |

|------|-------------|

| 01\_yield\_spread.png | Yield spread with recession shading |

| 02\_unemployment\_recessions.png | Unemployment rate with recession periods |

| 03\_recession\_probability.png | Estimated recession probability over time |

| 04\_roc\_curve.png | ROC curve with AUC score |



\## Methodology

Features engineered from raw series: yield spread, 3-month rolling 

unemployment change, and spread change. All features lagged 6 months to 

reflect leading indicator properties. Logistic regression fitted with 

balanced class weights to address recession rarity. Model evaluated using 

ROC-AUC and classification report. Data pulled live from FRED at runtime.



\## Limitations

\- Small recession sample (39 months) limits statistical power

\- Logistic regression assumes linear decision boundary

\- No out-of-sample validation (walk-forward testing not implemented)

\- Prime rate used as short-end proxy — T-bill rate preferred but 

&#x20; unavailable at monthly frequency on FRED for recent periods



\## Tools

Python 3.11 | pandas | scikit-learn | matplotlib | seaborn | fredapi | Jupyter



\## Reproducing This Project

1\. Register for a free FRED API key at https://fred.stlouisfed.org/docs/api/api\_key.html

2\. Replace the API key in Cell 2

3\. Run `notebooks/07\_recession\_model.ipynb` top to bottom

