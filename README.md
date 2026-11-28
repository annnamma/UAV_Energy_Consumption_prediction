# UAV Energy Consumption Prediction Using Linear Regression and Decision Tree

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/annnamma/UAV_Energy_Consumption_prediction/blob/main/UAV_Energy_Consumption_prediction2.ipynb)

## Project Overview

This project applies machine learning techniques to predict the energy consumption of Unmanned Aerial Vehicles (UAVs) using real-world flight data collected from a DJI Matrice 100 quadcopter.

Two machine learning models are implemented:

- **Linear Regression:** Predicts continuous energy consumption in watt-hours (Wh).
- **Decision Tree Classifier:** Predicts energy consumption categories as Low, Medium, or High.

## Objectives

- Predict UAV flight energy consumption using mission parameters.
- Calculate flight-level energy consumption from battery telemetry.
- Categorize UAV energy consumption into three classes.
- Evaluate and compare regression and classification models.
- Support energy-aware UAV mission planning.

## Dataset

The project uses a publicly available DJI Matrice 100 flight dataset.

- Raw telemetry records: 257,896
- Original flights: 209
- Valid flights after preprocessing: 193
- Training flights: 154
- Testing flights: 39

Dataset source: https://doi.org/10.1184/R1/12683453

## Input Features

| Feature | Unit |
|---|---|
| Flight speed | m/s |
| Flight altitude | m |
| Payload weight | g |

## Methodology

1. Load and inspect the raw flight dataset.
2. Perform data cleaning and validation.
3. Calculate flight-level energy using battery voltage, current, and timestamps.
4. Perform exploratory data analysis.
5. Split the dataset into training and testing sets.
6. Train the Linear Regression model.
7. Generate energy categories using training-set quantiles.
8. Train and tune the Decision Tree Classifier using five-fold cross-validation.
9. Evaluate model performance.
10. Predict energy consumption for new mission configurations.

## Experimental Results

### Linear Regression

| Metric | Value |
|---|---:|
| MAE | 1.2919 Wh |
| MSE | 2.6918 Wh² |
| RMSE | 1.6407 Wh |
| R² | 0.8847 |

### Decision Tree Classifier

| Metric | Value |
|---|---:|
| Accuracy | 92.31% |
| Macro Precision | 92.65% |
| Macro Recall | 93.06% |
| Macro F1-score | 92.55% |

The Decision Tree correctly classified 36 out of 39 test flights.

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Google Colab
- Jupyter Notebook

## How to Run

1. Open the notebook using the Open in Colab link.
2. Download `flights.csv` from the dataset repository.
3. Upload the dataset to Google Colab when prompted.
4. Execute all notebook cells.
5. Examine the evaluation results and visualizations.
6. Enter mission parameters in the prediction section.

## Limitations

- The dataset represents a specific UAV platform.
- Environmental conditions are not included in the final prediction features.
- Similar flight configurations may occur in training and testing data.
- Energy categories represent relative consumption levels rather than operational battery safety limits.

## Future Scope

- Incorporating ambient wind and weather parameters.
- Evaluating additional UAV platforms.
- Validation on unseen mission configurations.
- Integration with UAV mission-planning systems.

## Academic Information

M.Tech Computer Science and Engineering — Artificial Intelligence

College of Engineering Trivandrum

Fundamentals of Artificial Intelligence Microproject
