# Expected Total Bases (xTB) and Expected Batting Average (xBA) Models

## Overview

This project implements machine learning models to predict baseball outcomes using Trackman pitch tracking data. The models predict:

- **xTB (Expected Total Bases)**: The expected number of bases a ball in play will result in (0-4 bases, 0 being an out, 1 being a single, 2 being a double, etc.)
- **xBA (Expected Batting Average)**: Whether a ball in play will result in a hit (binary: 0 = out, 1 = hit)

## Features

The models use two key features from Trackman data:
- **Exit Velocity**: Ball exit velocity in mph
- **Launch Angle**: Launch angle in degrees

## Data Sources

Training data is sourced from **Private** Division I NCAA Trackman databases across multiple seasons:
- 2025 NCAA Trackman 
- 2024 NCAA Trackman  
- 2023 NCAA Trackman
- 2022 NCAA Trackman

## Model Architecture

- **K-Nearest Neighbors (KNN) Classifier**
- Uses cross-validation for robust evaluation
- Hyperparameter optimization via Optuna



### Prerequisites

Required Python packages:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn optuna mysql-connector-python joblib
```

## Model Outputs

### xTB Model
- **Output**: Integer 0-4
- **0**: Out
- **1**: Single
- **2**: Double  
- **3**: Triple
- **4**: Home Run

### xBA Model
- **Output**: Binary 0 or 1
- **0**: Out
- **1**: Hit

