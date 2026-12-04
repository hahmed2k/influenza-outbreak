# Identifying Influenza Vulnerabilities Across the Contiguous United States

## Project Overview

Influenza-like illness (ILI) activity varies geographically and 
seasonally across the United States. Understanding the socioeconomic 
and environmental factors associated with these variations may help 
identify populations that are particularly vulnerable to outbreaks.

This project investigates influenza-like illness vulnerability 
across the 48 contiguous U.S. states using probabilistic machine 
learning methods. By integrating socioeconomic, meteorological, 
and public health surveillance data, we aim to predict state-level 
vulnerability and identify geographic and socioeconomic patterns 
associated with ILI activity.

## Goals

- Identify states that are particularly vulnerable to 
  influenza-like illness outbreaks.
- Investigate relationships between socioeconomic factors, 
  meteorological conditions, and ILI activity.
- Predict weekly state-level vulnerability using Bayesian 
  Logistic Regression.
- Identify groups of states with similar socioeconomic 
  characteristics through probabilistic clustering.
- Examine spatial and seasonal patterns in ILI vulnerability.

## Data Sources

This project integrates data from four publicly available 
government sources.

| Source | Dataset | Variables |
| --- | --- | --- |
| American Community Survey (ACS) | 2020 ACS 5-Year Estimates | Household income, household size, poverty, health insurance coverage, education, and age distributions |
| National Oceanic and Atmospheric Administration (NOAA) | Climate Divisional Database (nClimDiv) | Temperature and precipitation |
| National Aeronautics and Space Administration (NASA) | Prediction of Worldwide Energy Resources (POWER) | Humidity and UV index |
| Centers for Disease Control and Prevention (CDC) | FluView | Weekly influenza-like illness activity |

Meteorological data span 2010–2026. Weather variables are 
expressed as anomalies to account for seasonal variation.

**Note:** Influenza-like illness (ILI) does not necessarily 
represent laboratory-confirmed influenza, as other respiratory 
infections may produce similar symptoms.

## Methodology

### 1. Data Preprocessing and Exploratory Data Analysis

- Clean and integrate data from multiple sources.
- Align datasets across geographic and temporal resolutions.
- Standardize socioeconomic predictors.
- Calculate meteorological anomalies.
- Explore geographic and seasonal patterns using 
  choropleth maps and statistical visualizations.

### 2. Bayesian Logistic Regression (BLR)

Bayesian Logistic Regression is used to predict state-level 
ILI vulnerability for the following week. The Bayesian 
framework incorporates prior distributions over model 
parameters and enables uncertainty quantification through 
posterior inference.

### 3. Probabilistic Clustering

Expectation-Maximization (EM) is used to optimize clustering 
of states based on standardized socioeconomic characteristics.

The resulting clusters are analyzed to investigate whether 
states with similar socioeconomic profiles exhibit similar 
ILI activity and seasonal patterns.

### 4. Spatial Autocorrelation Analysis

Moran plots are used to examine spatial relationships in 
predicted vulnerability and investigate whether neighboring 
states exhibit similar vulnerability patterns.

## Experimental Evaluation

Model performance is evaluated using a chronological 
train-test split, reserving the final complete influenza 
season for testing.

Predictions are compared against a persistence baseline, 
which uses the current week's vulnerability to predict 
the following week's vulnerability.

Evaluation focuses on:

- Predictive performance relative to the persistence baseline.
- Reliability of uncertainty estimates.
- Interpretability of geographic and socioeconomic patterns.

## Repository Structure

```text
.
├── data/              # Raw & processed datasets
├── figures/           # Visualizations & model results
├── notebooks/         # EDA, preprocessing, & modeling
├── report/            # Documentation & reports
├── requirements.txt   # Python dependencies
├── .gitignore
└── README.md
```

## Installation

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

## Team Members

- Rachie Yim
- Sebastian Birouty
- Haroon Ahmed
- Daniel Birouty
- Ayaan Khan
