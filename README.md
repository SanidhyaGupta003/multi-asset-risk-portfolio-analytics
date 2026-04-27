# Multi-Asset Quantitative Risk & Portfolio Analytics System

This project implements a multi-asset financial analytics system designed to analyse risk, return, correlation, and portfolio behaviour using Python and Power BI.

## Overview

Traditional dashboards focus primarily on price movements.  
This project adopts a quantitative perspective, focusing on:

- Risk (volatility)
- Return behaviour
- Correlation structure
- Portfolio-level analysis

## Methodology

- Normalised price series for relative performance comparison
- Daily return and volatility estimation
- Correlation matrix to analyse inter-asset relationships
- Portfolio risk approximation using aggregated returns

## Key Insights

- Higher risk does not consistently imply higher returns  
- Diversification reduces portfolio volatility  
- Correlation between assets increases during market stress  
- Portfolio behaviour depends on inter-asset relationships  

## Tech Stack

- Python (yfinance, pandas)
- Power BI

## Project Structure

- `data/` → datasets used in analysis  
- `notebooks/` → data collection and preprocessing  
- `dashboard/` → Power BI file  
- `images/` → dashboard snapshots

## Dashboard Link(Live)

Published the report from power bi desktop. It could be accessed using the following link: https://app.powerbi.com/view?r=eyJrIjoiODRlYWFkZGItMWM5MS00ZDdiLWJmNzctZTVmNmFjMmIyYjg5IiwidCI6ImUxNGU3M2ViLTUyNTEtNDM4OC04ZDY3LThmOWYyZTJkNWE0NiIsImMiOjEwfQ%3D%3D&embedImagePlaceholder=true&pageName=c13216356d69d0917c83

## Limitations

Portfolio volatility is approximated and does not fully incorporate covariance between assets.  
Future work includes covariance-based modelling and portfolio optimisation.

## Screenshots

### Market Overview
![Market Overview](images/01_market_overview.png)

### Risk vs Return
![Risk vs Return](images/02_risk_vs_return.png)

### Correlation Heatmap
![Correlation](images/03_correlation_heatmap.png)

### Portfolio Analytics
![Portfolio](images/04_portfolio_analytics.png)
