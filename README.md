# Auto Insurance Claims: Frequency and Severity Modelling

## Overview

This project explores motor insurance claims data using Python, with the objective of developing statistical models to investigate claim frequency and severity.

The analysis uses the French Motor third-party liability insurance dataset, retrieved through OpenML.

## Project Objectives

- Perform exploratory data analysis to understand the dataset and identify potential risk factors.
- Investigate the distribution of insurance claims.
- Develop Poisson and Negative Binomial Generalized Linear Models (GLMs) to model claim frequency.
- Explore relationships between policyholder and vehicle characteristics and expected claim frequency.
- Extend the analysis to claim severity modelling.

## Project Structure

    auto_claims_frequency_severity_modeling/
    ├── notebooks/
    │   ├── 01_exploratory_data_analysis.ipynb
    │   ├── 02_distribution_analysis.ipynb
    │   └── 03_frequency_glm.ipynb
    ├── README.md
    └── requirements.txt

## Tools and Technologies

- **Python** – Statistical analysis and modelling.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical computing.
- **Matplotlib & Seaborn** – Data visualization.
- **Statsmodels** – Statistical modelling and GLMs.
- **Scikit-learn** – Data analysis and model evaluation utilities.
- **OpenML** – Dataset retrieval.
- **Jupyter Notebook** – Interactive analysis and documentation.

## Project Status

**In Progress**

Current work focuses on exploratory data analysis, distribution analysis, and claim frequency modelling. Claim severity modelling will be explored in a subsequent stage.

## Dataset

The French Motor third-party liability insurance dataset is retrieved programmatically through OpenML.

The dataset contains motor insurance policy information, including claim counts, exposure, driver characteristics, and vehicle characteristics.