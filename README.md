# boston-flight-delay-prediction
# Predicting Flight Delays at Boston Logan Airport

## Project Summary

This project uses predictive analytics and machine learning to identify flights departing Boston Logan International Airport (BOS) that are at risk of arriving at least 15 minutes late.

The goal is to help airline operations managers prioritize their daily workload by identifying the 20 highest-risk flights for additional review before departure.

## Project Objectives

- Analyze historical flight performance data for Boston Logan departures.
- Develop a model to predict whether a flight will arrive at least 15 minutes late.
- Compare logistic regression and XGBoost models.
- Tune model hyperparameters using chronological cross-validation.
- Evaluate and calibrate predicted probabilities.
- Use SHAP to explain individual predictions.
- Analyze model errors across airlines, destinations, and days of the week.
- Assess whether a daily top-20 flight review policy could support operational decisions.

## Dataset

The project uses 2025 U.S. flight performance data obtained through Kaggle:

**Dataset:** [U.S. Flight Delays 2025 – BTS On-Time Performance](https://www.kaggle.com/datasets/a7madmostafa/us-flight-delays-2025-bts-on-time-performance)

The original dataset contains approximately 7 million flight records. After filtering for Boston Logan departures and removing canceled, diverted, and incomplete records, the final modeling dataset contains 140,092 flights.

**Prediction target:** `ArrDel15`

- 1 = Flight arrived at least 15 minutes late.
- 0 = Flight did not arrive at least 15 minutes late.

The analysis uses pre-departure information, including airline, destination, scheduled departure and arrival times, distance, and day of the week.

## Tools and Technologies

- Python
- Google Colab
- Pandas and NumPy
- Scikit-learn
- XGBoost
- SHAP
- Matplotlib and Seaborn
- GitHub

## Notebook

The complete project notebook includes data preparation, exploratory analysis, chronological splitting, baseline evaluation, logistic regression, XGBoost tuning, probability calibration, SHAP interpretation, and error analysis.

**Open the notebook in Google Colab:**  
[Insert your Google Colab notebook link here]

**View the notebook on GitHub:**  
[Insert your GitHub notebook link here]

## Visualizations

The `visualizations/` folder contains the main project figures, including:

- SHAP waterfall plots for three individual flight predictions.
- Model calibration curve.
- Feature importance visualization.
- Model error analysis.

## How to Run

1. Open the project notebook using the Google Colab link above.
2. Connect to a Google Colab runtime.
3. Install any required packages listed in the notebook.
4. Download or access the dataset using the instructions provided in the notebook.
5. Run the notebook cells in order, from data preparation through model evaluation.

The dataset is not included in this repository. Follow the dataset instructions in the notebook to access it.

## Key Findings

The tuned XGBoost model was evaluated using a daily limit of 20 flight reviews across 73 days.

- 1,460 flights were selected for additional review.
- 650 selected flights actually arrived at least 15 minutes late.
- Precision was approximately 44.5%.
- Recall was approximately 9.1%.

The results suggest that the model can prioritize flights with a higher concentration of delays, although it misses many delayed flights under the limited daily review capacity.

## Business Recommendation

The project recommends piloting the model as a supplementary decision-support tool for Boston Logan operations managers. A limited pilot would help determine whether reviewing the highest-risk flights improves operational decisions enough to justify the associated staff time and costs.

## Decision Brief

The accompanying decision brief is available in the `memo/` folder.

## AI Use Disclosure

ChatGPT was used as an assistive tool to help develop and troubleshoot Python code, explain predictive modeling concepts, and improve the organization and clarity of written explanations. The project analysis, interpretation of results, and final decisions were reviewed by the student.
