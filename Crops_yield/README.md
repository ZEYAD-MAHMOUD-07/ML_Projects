# 🌾 Crop Yield Prediction (`Tons_per_hectare`)

A data science and machine learning project focused on analyzing agricultural and environmental factors to predict crop yield (`Yield_tons_per_hectare`).

---

## 📋 Overview

Agricultural productivity depends heavily on soil properties, climate conditions, and farming practices. This project explores a structured dataset (`crop_yield.csv`) containing environmental and operational variables across different regions and crop types, preparing the foundation for regression modeling to forecast harvest output in tons per hectare.

---

## 📊 Dataset Description

The dataset (`crop_yield.csv`) consists of **9 input features** (categorical, boolean, and numerical) and **1 continuous target variable**:

| Column Name | Description | Data Type | Role |
| :--- | :--- | :--- | :--- |
| **`Region`** | Geographical region where cultivation occurred (e.g., North, South, West) | Categorical | Feature |
| **`Soil_Type`** | Type of soil used (e.g., Sandy, Clay, Loam, Silt) | Categorical | Feature |
| **`Crop`** | Type of crop planted (e.g., Cotton, Rice, Barley, Soybean, Wheat) | Categorical | Feature |
| **`Rainfall_mm`** | Total rainfall recorded in millimeters | Numerical | Feature |
| **`Temperature_Celsius`** | Average temperature during the growing period (°C) | Numerical | Feature |
| **`Fertilizer_Used`** | Whether fertilizer was applied (`True` / `False`) | Boolean | Feature |
| **`Irrigation_Used`** | Whether irrigation was utilized (`True` / `False`) | Boolean | Feature |
| **`Weather_Condition`** | Dominant weather condition (e.g., Sunny, Cloudy, Rainy) | Categorical | Feature |
| **`Days_to_Harvest`** | Number of days required until crop harvest | Numerical | Feature |
| **`Yield_tons_per_hectare`** | Total crop yield produced in tons per hectare | Numerical | **Target** |

---

## 🛠️ Tech Stack & Libraries

* **Language:** Python 3
* **Data Manipulation:** `numpy`, `pandas`
* **Data Visualization:** `matplotlib`, `seaborn`
* **Machine Learning:** `scikit-learn`
* **Environment:** Jupyter Notebook / JupyterLab

---

To make the crop yield prediction model accessible and interactive, this project includes a **Streamlit** web application (`app.py`). Users can input agricultural and environmental parameters in real time to generate instant yield forecasts (`Yield_tons_per_hectare`).

### ✨ Key App Features
* **Interactive Parameter Controls:** Input fields, dropdown menus, and toggles for `Region`, `Soil_Type`, `Crop`, `Rainfall_mm`, `Temperature_Celsius`, `Fertilizer_Used`, `Irrigation_Used`, `Weather_Condition`, and `Days_to_Harvest`.
* **Real-Time Inference:** Loads the trained regression pipeline/model to compute and display predicted crop yield in tons per hectare immediately upon submission.
* **Input Validation & Clean Layout:** Structured sidebar/main panel layout designed for clear, error-free user interaction.

---

## 🛠️ Tech Stack & Libraries

* **Language:** Python 3
* **Data Manipulation:** `numpy`, `pandas`
* **Data Visualization:** `matplotlib`, `seaborn`
* **Machine Learning:** `scikit-learn`
* **Web Framework:** `streamlit`
* **Environment:** Jupyter Notebook / JupyterLab

---

## 📁 Project Structure

```text
Crops Data/
├── Tons_per_hectare.ipynb   # Main Jupyter Notebook for EDA, preprocessing, and modeling
├── app.py                   # Streamlit web application for interactive predictions
├── model.pkl                # Saved/serialized trained model (update filename if different)
├── crop_yield.csv           # Dataset file
└── README.md                # Project documentation
