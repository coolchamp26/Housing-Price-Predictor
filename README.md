# California Housing Price Prediction

This notebook demonstrates a simple machine learning workflow for predicting California housing prices using a Decision Tree Regressor.

## Project Overview

The goal of this project is to predict the `median_house_value` based on features from the California housing dataset, including `total_rooms`, `total_bedrooms`, `population`, `households`, `median_income`, `housing_median_age`, `latitude`, and `longitude`. We use a Decision Tree Regressor for this task and evaluate its performance using common regression metrics.

## Dataset

The project uses the California Housing dataset, which is loaded from CSV files named `california_housing_train.csv` (used for both training and testing in this example). The dataset contains various housing-related features.

## Setup and Installation

No special installation steps are required beyond a standard Python environment with the following libraries:

*   `pandas` (for data manipulation)
*   `scikit-learn` (for machine learning models and metrics)

These can typically be installed using pip:

```bash
pip install pandas scikit-learn
