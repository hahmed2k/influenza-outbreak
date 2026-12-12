# Mapping Influenza Vulnerability: A Probabilistic Modeling Approach Across the Contiguous United States

## Project Overview

Influenza-like illness (ILI) activity varies geographically and seasonally across the United States. Understanding the socioeconomic and environmental factors, and spatial factors associated with these variations may help identify populations that are particularly vulnerable to influenza-like illnesses (ILI).

This project investigates influenza-like illness vulnerability across the 48 contiguous U.S. states using probabilistic machine learning and spatial statistical methods. By integrating socioeconomic, meteorological, and public health surveillance data, we aim to predict state-level vulnerability and identify underlying geographic, socioeconomic, and seasonal patterns associated with ILI activity.

## Goals

- Identify states that are particularly vulnerable to influenza-like illnesses.
- Investigate relationships between socioeconomic factors, meteorological conditions, and ILI activity.
- Predict weekly state-level vulnerability using Bayesian Logistic Regression and Besag-York-Mollié (BYM2) models.
- Identify groups of states with similar historical vulnerability profiles through dimensionality reduction and hierarchical clustering.
- Examine spatial autocorrelation and seasonal patterns in ILI vulnerability.
- Identify geographic hotspots and coldspots of ILI vulnerability.

## Data Sources

This project integrates data from four publicly available government sources.

| Source | Dataset | Variables |
| --- | --- | --- |
| American Community Survey (ACS) | ACS 1-year estimates (2011-2025) | Household income, household size, poverty, health insurance coverage, education, and age distributions |
| National Oceanic and Atmospheric Administration (NOAA) | Climate Divisional Database (nClimDiv) | Temperature and precipitation |
| National Aeronautics and Space Administration (NASA) | Prediction of Worldwide Energy Resources (POWER) | Humidity and UV index |
| Centers for Disease Control and Prevention (CDC) | FluView | Weekly influenza-like illness activity |

Meteorological data span 2010–2026. 

**Note:** Influenza-like illness (ILI) does not necessarily represent laboratory-confirmed influenza, as other respiratory infections may produce similar symptoms.

## Repository Structure

All essential project files, including the final dataset, analysis notebooks, saved model outputs, and Python dependencies, are located in the `Data Analysis UPDATED/` directory. This directory serves as the primary workspace for reproducing the analyses and results presented in our final report.

```text
├── Data Analysis UPDATED/                  # Primary project directory
│   ├── tl_2026_us_state/                   # U.S. state geographic boundary data
│   ├── .gitignore
│   ├── Analysis.ipynb                      # Main analysis & modeling
|   ├── DataCombinerintoOneDataset.ipynb    # Integrates Datasets into One
|   ├── DataGetter.ipynb                    # Gets the Datasets
│   ├── Spatial_rachie.ipynb                # Spatial statistical analysis
│   ├── VisualizationsAndClustering.ipynb   # Visualizations, PCA, & clustering
│   ├── final_dataset.csv                   # Final integrated dataset
│   ├── requirements.txt                    # Python dependencies
│   └── spatial_fit_bym2_season.npz         # Saved BYM2 model output
├── EDA/                                    # Exploratory Data Analysis files
├── data/                                   # ACS, NOAA, NASA, CDC cleaned datasets
├── figures/                                # Supplementary visualizations
├── report/                                 # Final project report
│   └── Data 275P Final Report.pdf                           
├── .gitignore
└── README.md
```

**Note:** The `Data Analysis UPDATED/` directory contains the complete set of files relevant to the final project. Other directories and files contain preliminary analyses, intermediate datasets, and supplementary materials.

## Methodology

### 1. Data Preprocessing & Exploratory Data Analysis

- Clean and integrate data from multiple sources.
- Align datasets across geographic and temporal resolutions.
- Calculate state-level weekly ILI vulnerability as the proportion of doctor visits involving influenza-like symptoms.
- Standardize model predictors.
- Explore geographic and seasonal patterns using choropleth maps and statistical visualizations.

### 2. Bayesian Logistic Regression (BLR)

Bayesian Logistic Regression serves as the baseline regression model for predicting weekly state-level ILI vulnerability. The model utilizes a binomial likelihood and logit link function. The Bayesian framework incorporates prior distributions over model parameters and enables uncertainty quantification through posterior inference.

### 3. Besag-York-Mollié (BYM2) Models

The BYM2 model extends Bayesian Logistic Regression by incorporating spatially structured and independent state-level random effects to account for geographic variation in ILI vulnerability.

The following model specifications were investigated:

- Binomial BYM2
- Beta-Binomial BYM2
- Beta-Binomial BYM2 with logit-transformed lagged vulnerability
- Seasonality-adjusted Beta-Binomial BYM2

The beta-binomial likelihood accounts for overdispersion, while logit-transformed lagged vulnerability and seasonal indicators are incorporated to improve predictive performance.

### 4. Principal Component Analysis (PCA) & Hierarchical Clustering

Historical vulnerability profiles were constructed for each state using over 500 statistical features, including seasonal means, variance, skewness, kurtosis, coefficients of variation, and regression coefficients.

Principal Component Analysis (PCA) was applied to reduce these high-dimensional vulnerability profiles to six principal components. Hierarchical clustering was subsequently performed on the resulting embeddings, identifying five distinct groups of states with similar historical vulnerability profiles.

### 5. Spatial Autocorrelation Analysis

Global Moran's I and Local Moran's I (LISA) are used to examine spatial relationships in ILI vulnerability and investigate whether neighboring states exhibit similar vulnerability patterns.

These methods are also used to identify geographic hotspots and coldspots, examine seasonal differences in spatial autocorrelation, and assess whether unexplained spatial patterns remain in model prediction errors.

## Experimental Evaluation

Model performance is evaluated using the 2024–2025 influenza validation season. Predictions are compared against a persistence baseline, which uses the current week's vulnerability to predict the following week's vulnerability.

Evaluation focuses on:

- Predictive performance relative to the persistence baseline.
- Predictive uncertainty and overdispersion.
- Interpretability of geographic and seasonal patterns.
- Spatial autocorrelation of model prediction errors.

The seasonality-adjusted Beta-Binomial BYM2 model achieved a Mean Absolute Error (MAE) of 0.355 percentage points, compared to 0.390 percentage points for the persistence baseline, representing an approximately 9% reduction in MAE.

## Key Findings

- ILI vulnerability exhibits significant positive spatial autocorrelation across the contiguous United States (Moran's I = 0.422, p = 0.001).
- Significant geographic hotspots were identified across the South and Gulf Coast.
- ILI vulnerability is generally higher during fall and winter than during spring and summer.
- PCA and hierarchical clustering identified five distinct historical vulnerability profiles across the 48 contiguous states.
- The seasonality-adjusted Beta-Binomial BYM2 model outperformed the persistence baseline in terms of Mean Absolute Error.
- Residual spatial autocorrelation suggests that some geographic patterns remain unexplained by the final model.

## Installation

Navigate to the primary project directory:

```bash
cd "Data Analysis UPDATED"
```

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

## Team Members

- Rachie Yim
- Sebastian Prestia
- Daniel Birouty
- Ayaan Khan
- Haroon Ahmed
