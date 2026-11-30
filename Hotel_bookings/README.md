# 🏨 Hotel Booking Cancellation Prediction

## 📌 Project Overview

This project focuses on predicting hotel booking cancellations using Machine Learning classification algorithms. It analyzes historical hotel reservation data to identify patterns and factors that influence whether a customer will cancel a reservation.

The project includes data cleaning, exploratory data analysis (EDA), feature engineering, data preprocessing, model training, model evaluation, and an interactive web application built with Streamlit.

The main objective is to help hotels estimate cancellation risk and make better decisions regarding reservation management.

## 🎯 Project Objectives

- Analyze historical hotel booking data.
- Perform data cleaning and handle missing values and duplicate records.
- Explore relationships between booking features and cancellation behavior.
- Apply feature engineering and preprocessing techniques.
- Train and compare multiple Machine Learning classification models.
- Select the best-performing model based on evaluation results.
- Develop an interactive application for real-time predictions.

## 📊 Dataset Description

The project uses the Hotel Booking Demand dataset, which contains information about hotel reservations.

The dataset includes features related to:

- **Hotel Information:** Hotel type and reserved/assigned room types.
- **Booking Information:** Lead time, arrival date, booking changes, and deposit type.
- **Guest Information:** Number of adults, children, and babies.
- **Stay Information:** Weekend nights and weekday nights.
- **Customer Information:** Country, customer type, and previous bookings.
- **Financial Information:** Average Daily Rate (ADR).
- **Additional Information:** Parking spaces and special requests.

The target variable is `is_canceled`:

- `0`: Booking was not canceled.
- `1`: Booking was canceled.

## 🔍 Data Cleaning and Preprocessing

Several preprocessing steps were performed to prepare the dataset for Machine Learning:

1. Identified and removed duplicate records.
2. Analyzed missing values across dataset columns.
3. Removed the `company` column due to its high percentage of missing values.
4. Removed records with missing values in `children` and `country`.
5. Converted `reservation_status_date` into a datetime format.
6. Extracted year, month, and day as separate features.
7. Applied frequency encoding to the `country` feature.

After removing duplicates, the dataset contained **87,396 rows and 32 columns**.

## ⚙️ Feature Engineering and Preprocessing

A preprocessing pipeline was developed using Scikit-learn.

**Numerical Features:**
- KNN Imputation (`n_neighbors=5`) to handle missing values.
- RobustScaler to scale numerical features and reduce the influence of outliers.

**Categorical Features:**
- SimpleImputer to handle missing categorical values using a constant value.
- OneHotEncoder to convert categorical variables into numerical representations.
- `handle_unknown='ignore'` to handle previously unseen categories.

A `ColumnTransformer` was used to combine numerical and categorical preprocessing into one workflow.

The target variable `is_canceled` and the feature `reservation_status` were excluded from the input features.

## 🤖 Machine Learning Models

Five classification algorithms were trained and evaluated:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Gradient Boosting Classifier
5. K-Nearest Neighbors (KNN)

The dataset was divided into training and testing sets using an 80/20 split, with stratification and `random_state=42`.

## 📈 Model Evaluation

The models were evaluated using accuracy, precision, recall, and F1-score.

### Accuracy Comparison

| Model | Accuracy |
|---|---:|
| Logistic Regression | 78.16% |
| Decision Tree | 79.99% |
| Random Forest | **85.03%** |
| Gradient Boosting | 82.98% |
| K-Nearest Neighbors | 78.78% |

### Best Model: Random Forest

Random Forest achieved the highest accuracy among the evaluated models, with an accuracy of **85.03%**.

Its classification performance for canceled bookings (class 1) was:

| Metric | Score |
|---|---:|
| Precision | 0.77 |
| Recall | 0.65 |
| F1-Score | 0.70 |

Based on these results, Random Forest was selected for the final prediction application.

## 🖥️ Streamlit Web Application

An interactive web application was developed using Streamlit.

The application allows users to enter hotel booking information and receive a prediction about the likelihood of cancellation.

### Application Features

- Interactive booking information inputs.
- Hotel and customer details.
- Reservation and stay information.
- Booking history and deposit information.
- Cancellation prediction.
- Estimated cancellation probability.
- Visual prediction results.

### Prediction Workflow

1. The user enters booking information.
2. The application prepares the input data.
3. The saved Machine Learning pipeline processes the input.
4. The model predicts whether the reservation will be canceled.
5. The application displays the prediction and estimated cancellation probability.

## 🛠️ Technologies and Libraries

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning and preprocessing |
| Joblib | Saving and loading the trained model |
| Streamlit | Interactive web application |
| Jupyter Notebook | Model development and experimentation |

## 📁 Project Structure

```text
Hotel-Booking-Cancellation/
│
├── app.py
├── is_canceled.ipynb
├── hotel_bookings.csv
├── hotel_cancellation_model.pkl
└── README.md
```

| File | Description |
|---|---|
| `app.py` | Streamlit web application |
| `is_canceled.ipynb` | Data analysis, preprocessing, model training, and evaluation |
| `hotel_bookings.csv` | Original hotel booking dataset |
| `hotel_cancellation_model.pkl` | Saved Machine Learning model and preprocessing pipeline |
| `README.md` | Project documentation |

## 🚀 Installation and Usage

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
```

### 2. Navigate to the Project Directory

```bash
cd Hotel-Booking-Cancellation
```

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib streamlit jupyter
```

### 4. Run the Jupyter Notebook

Open `is_canceled.ipynb` to explore the dataset, perform preprocessing, train the models, and generate the saved model artifact.

Make sure `hotel_bookings.csv` is available in the project directory.

### 5. Run the Streamlit Application

```bash
streamlit run app.py
```

The application will start locally, and Streamlit will provide a URL that can be opened in your browser.

**Note:** The trained model artifact `hotel_cancellation_model.pkl` must be available in the same directory as `app.py`.

## 🔮 Future Improvements

- Improve cancellation prediction performance.
- Perform hyperparameter tuning.
- Apply cross-validation for more reliable model evaluation.
- Investigate techniques to improve cancellation-class recall.
- Improve probability calibration and prediction thresholds.
- Enhance the Streamlit interface and user experience.
- Prevent data leakage by ensuring that prediction features are available at booking time.

## 👨‍💻 Author

**Zeyad Mahmoud**

Machine Learning Project

---

⭐ If you find this project interesting, feel free to explore the repository!
