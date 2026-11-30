
# Crop Yield Prediction 🌾

## Overview
A Machine Learning project that predicts crop yield (tons per hectare) based on agricultural, environmental, and farming-related factors.

The project explores different regression algorithms and deploys an optimized XGBoost model through an interactive Streamlit web application.

## Dataset
The dataset contains agricultural information covering the following features:

- Region
- Soil Type
- Crop Type
- Rainfall
- Temperature
- Fertilizer Usage
- Irrigation Usage
- Weather Condition
- Days to Harvest

**Target Variable:** `Yield_tons_per_hectare`

## Methodology

The project follows these main steps:

1. Data Exploration and Analysis
2. Data Cleaning and Preprocessing
3. Feature Encoding and Scaling
4. Train-Test Split (75% Training / 25% Testing)
5. Model Training and Comparison
6. Model Evaluation
7. Model Deployment

## Machine Learning Models

Several regression algorithms were implemented and evaluated:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- K-Nearest Neighbors (KNN)
- Gradient Boosting Regressor
- AdaBoost Regressor
- XGBoost Regressor

**Evaluation Metrics:**
- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)

**Selected Model:** XGBoost Regressor

## Web Application

The project includes an interactive web application built with Streamlit.

Users can enter agricultural and environmental parameters to obtain an estimated crop yield.

### Application Features
- Select region, soil type, and crop.
- Enter rainfall and temperature values.
- Specify weather conditions.
- Select fertilizer and irrigation usage.
- Enter the expected days to harvest.
- Generate an instant crop yield prediction.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Streamlit
- Joblib

## Project Structure

```text
Crop-Yield-Prediction/
│
├── app.py
├── Tons_per_hectare.ipynb
├── xgb_pipeline.pkl
├── crop_yield.csv
└── README.md
```

## Installation and Usage

### 1. Clone the Repository

```bash
git clone <repository-url>
cd Crop-Yield-Prediction
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost streamlit joblib
```

### 3. Run the Application

Make sure `xgb_pipeline.pkl` is in the same directory as `app.py`.

```bash
streamlit run app.py
```

## Project Goal

To demonstrate how Machine Learning can be applied to agricultural data to estimate crop productivity and support data-driven farming decisions.
