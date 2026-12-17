# Rationalizing the Paycheck: NBA Player Contract Valuation

### University of Chicago | MS in Applied Data Science | Autumn 2026

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Statistics](https://img.shields.io/badge/Statistical_Modeling-2E5984?style=flat-square)
![Finance](https://img.shields.io/badge/Financial_Analytics-228B22?style=flat-square)

## Project Overview

How well does an NBA player's prior-season performance explain the value of their next contract?

Our team developed a statistical framework to benchmark NBA player compensation using historical contract data, player performance metrics, and salary-cap information.

The objective was to provide NBA front offices and player agents with a transparent, data-driven starting point for contract negotiations and identifying contracts that deviate from historical market compensation patterns.

## Project Highlights

| Metric | Result |
|---|---:|
| Raw contract records | 9,999 |
| Player-seasons in source statistics | 7,411 |
| Final modeling sample | 1,894 contracts |
| Training observations | 1,630 |
| Held-out test observations | 264 |
| Training R² | 0.647 |
| Out-of-sample R² | 0.679 |

The final model explained approximately two-thirds of the variation in log-transformed salary-cap share, including on previously unseen contracts.

## Project Resources

- [Final Presentation](docs/NBA_Player_Contracts_Presentation.pdf)
- [Complete Statistical Analysis](NBA_Contracts.ipynb)
- [Project Datasets](data/)

## Business Problem

NBA teams operate under salary-cap constraints, making player compensation decisions critical to roster construction and long-term financial flexibility.

Contract negotiations involve both measurable performance and subjective assessments of player value. Our analysis addresses three questions:

- Which prior-season performance metrics best explain player compensation?
- Can historical compensation patterns provide a reliable benchmark for future contracts?
- Which contracts deviate substantially from model-implied market compensation?

## Data Sources

The analysis combines three primary data sources:

| Source | Description |
|---|---|
| [NBA.com](https://www.nba.com/stats/players/traditional) | Traditional and advanced player performance statistics |
| [Spotrac](https://www.spotrac.com/nba/contracts) | Historical player contract information |
| [Basketball Reference](https://www.basketball-reference.com/contracts/salary-cap-history.html) | Historical NBA salary caps |

Player statistics span the 2012–13 through 2025–26 seasons, with contract start years spanning 2013–2026.

### Data Availability

Historical player contract data was obtained through purchased access to Spotrac for academic research. The original contract dataset is not distributed in this repository due to potential licensing restrictions.

Users wishing to reproduce the analysis must obtain the necessary contract data independently and place it in the `data/` directory.

The repository provides the statistical methodology, analysis code, model results, and project documentation for educational and portfolio purposes.

## Data Preparation

- Cleaned and standardized historical contract records.
- Removed duplicate observations and anomalous contract records.
- Matched contracts to prior-season player performance.
- Applied minimum playing-time and availability thresholds.
- Excluded below-minimum contracts and flagged early extensions.
- Normalized annual contract value by the applicable salary cap.
- Applied a logarithmic transformation to reduce response-variable skewness.

Salary-cap normalization allows contracts from different years to be compared despite substantial growth in the NBA salary cap.

## Statistical Methodology

The final model uses multiple linear regression (OLS) with player-clustered standard errors.

### Response Variable

Logarithm of annual average contract value as a percentage of the salary cap.

### Explanatory Variables

| Variable | Interpretation |
|---|---|
| Minutes per game (MPG) | Player role and playing time |
| Points per game (PPG) | Scoring production |
| True shooting percentage (TS%) | Scoring efficiency |
| Games played (GP) | Availability and durability |
| Player Impact Estimate (PIE) | Overall player impact |
| Age and age squared | Nonlinear career progression |
| Position | Differences across player roles |

### Model Selection and Validation

- Compared eight domain-driven regression specifications.
- Evaluated adjusted R², AIC, BIC and validation RMSE.
- Examined correlation and variance inflation factors (VIF).
- Used expanding-window validation to evaluate temporal generalization.
- Applied player-clustered standard errors to account for repeated player observations.
- Conducted robustness and sensitivity checks.
- Applied Duan's smearing estimator when converting predictions back to monetary values.

## Model Performance

| Dataset | Contract Start Years | Observations | R² |
|---|---|---:|---:|
| Training | 2013–2024 | 1,630 | 0.647 |
| Testing | 2025–2026 | 264 | 0.679 |

The chronological holdout evaluates how well historical compensation patterns generalize to more recent contracts.

## Key Findings

- Prior-season playing time, overall impact, availability and scoring provide meaningful information about contract compensation.
- Salary-cap normalization enables more meaningful comparisons across different contract years.
- Reducing redundant performance variables improves model interpretability and mitigates multicollinearity.
- Historical compensation patterns demonstrate meaningful out-of-time explanatory power.
- Model residuals can identify contracts that warrant additional investigation.

## Statistical Visualizations

### Impact of Player Performance on Compensation

![Predictor Effects](images/predictor-effects.png)

Playing time, overall player impact and availability are among the strongest predictors of contract compensation. Estimated effects represent statistical associations, holding other model predictors constant.

### Out-of-Sample Model Performance

![Model Performance](images/holdout-performance.png)

The model achieves an out-of-sample R² of 0.679 on unseen 2025–2026 contracts, demonstrating its ability to generalize across contract years.

### Sensitivity Analysis

![Sensitivity Analysis](images/sensitivity-analysis.png)

Estimated compensation varies substantially across player profiles, illustrating the financial implications of performance differences under salary-cap constraints.

## Business Applications

### Contract Negotiation

Provide a transparent compensation benchmark based on what the market has historically paid for comparable player performance.

### Roster and Salary-Cap Planning

Support discussions about resource allocation and financial flexibility under salary-cap constraints.

### Contract Screening

Identify contracts that differ substantially from model-implied compensation for further qualitative evaluation.

## Limitations

- Historical compensation does not necessarily represent a player's intrinsic value.
- The model captures statistical associations rather than causal relationships.
- Contract timing, injuries, future potential, team-specific needs and negotiation dynamics may not be fully captured.
- Results apply to the filtered modeling population.
- Model estimates should supplement, rather than replace, professional scouting and financial judgment.

## Repository Structure

    nba-salary-rationalization/
    ├── data/
    │   ├── salary_cap_history.csv
    │   ├── nba-contracts-contracts.csv
    │   ├── nba_player_advanced_totals_2012_13_to_2025_26.csv
    │   └── nba_player_base_totals_2012_13_to_2025_26.csv
    ├── docs/
    │   └── NBA_Player_Contracts_Presentation.pdf
    ├── NBA_Contracts.ipynb
    ├── .gitignore
    └── README.md

## My Contributions

My primary focus was statistical model development, variable selection, and the interpretation of model results.

- Developed the Ordinary Least Squares (OLS) regression model to estimate NBA player compensation based on prior-season performance.
- Evaluated and selected explanatory variables, balancing statistical relevance, model interpretability, and basketball-specific context.
- Contributed to the interpretation of regression coefficients, statistical findings, and model predictions.
- Helped translate predicted contract values into practical insights for player compensation benchmarking and contract negotiations.

Through this project, I strengthened my ability to develop interpretable statistical models and translate quantitative findings into actionable financial and business insights.

## Team & Academic Context

**Team:** Varun Nair Rajeev · Eddie Huang · Dokyong Ryoo

**Course:** ADSP 31014 — Statistical Models for Data Science

**Institution:** University of Chicago

**Quarter:** Autumn 2026

This repository showcases a collaborative graduate-level statistical modeling project. The analysis, methodology and results represent the collective work of the project team.

Original references and AI-use disclosures are retained in the submitted analysis notebook.

## Skills Demonstrated

- Statistical modeling and regression analysis
- Financial and compensation analytics
- Exploratory data analysis
- Feature engineering and data preparation
- Model selection and validation
- Statistical inference and diagnostic testing
- Business problem framing
- Data-driven decision support
