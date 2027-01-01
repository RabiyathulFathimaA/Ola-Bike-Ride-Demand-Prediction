# Ola Bike Ride Demand Prediction Using Machine Learning

## Project Overview

This project focuses on analyzing bike rental demand and applying Machine Learning techniques to understand and predict bike rental patterns.

The project includes Exploratory Data Analysis (EDA), Feature Engineering, Demand Classification, Regression Models, and Model Evaluation.

## Objectives

- Analyze bike rental demand patterns.
- Understand the relationship between weather and bike rentals.
- Perform data preprocessing and feature engineering.
- Classify bike demand into Low, Medium, and High categories.
- Build and compare multiple regression models.
- Evaluate model performance using appropriate metrics.

## Dataset Information

- **Dataset file:** `ola.csv`
- **Total records:** 10,886
- **Original features:** 9
- **Date range:** January 1, 2011 – March 29, 2012
- **Regression target variable:** `count`
- **Classification target variable:** `demand_level`

### Original Dataset Columns

- `datetime`
- `season`
- `weather`
- `temp`
- `humidity`
- `windspeed`
- `casual`
- `registered`
- `count`

**Note:** This dataset is used for educational and machine learning practice purposes. Its original source has not been independently verified.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data Loading
2. Data Understanding
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis
5. Feature Engineering
6. Bike Demand Classification
7. Regression Model Development
8. Model Evaluation
9. Model Comparison

## Feature Engineering

The following features were created:

- Hour
- Day of the Week
- Month
- Year
- Weekend Indicator
- Peak Hour Indicator
- Hour Sine and Cosine
- Month Sine and Cosine

The final processed dataset contains **10,886 records and 20 columns**.

## Exploratory Data Analysis

The project includes the following visualizations:

- Average Bike Demand by Hour
- Bike Demand Distribution
- Average Daily Bike Demand
- Weekday vs Weekend Demand
- Feature Correlation Heatmap
- Actual vs Predicted Bike Demand
- Feature Importance
- Confusion Matrix

## Classification Model

**Algorithm:** Random Forest Classifier

Bike demand was classified into three categories:

- Low
- Medium
- High

**Classification Accuracy:** 31.04%

The classification results indicate limited predictive performance with the selected features.

## Regression Models

Three regression algorithms were implemented:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

A Baseline Model using `DummyRegressor` was also implemented for comparison.

### Final Model Comparison

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Baseline | 51.765 | 60.298 | -0.000 |
| Linear Regression | 51.802 | 60.365 | -0.002 |
| Random Forest | 52.502 | 61.631 | -0.045 |
| Decision Tree | 69.505 | 84.844 | -0.980 |

### Model Evaluation

- The Baseline Model achieved the lowest MAE of **51.765**.
- Linear Regression achieved an MAE of **51.802**.
- Random Forest achieved an MAE of **52.502**.
- Decision Tree performed comparatively worse with an MAE of **69.505**.

The near-zero and negative R² scores indicate that the regression models did not explain the variation in bike rental demand effectively.

The results demonstrate the importance of selecting informative features and evaluating machine learning models against a baseline.

## Project Structure

```text
Ola-Bike-Ride-Demand-Prediction/
│
├── Ola_Bike_Demand_Prediction.ipynb
├── ola.csv
├── README.md
└── requirements.txt
```

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/RabiyathulFathimaA/Ola-Bike-Ride-Demand-Prediction.git
```

### 2. Navigate to the Project Folder

```bash
cd Ola-Bike-Ride-Demand-Prediction
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Ola_Bike_Demand_Prediction.ipynb` and run the notebook cells.

## Project Files

- **Ola_Bike_Demand_Prediction.ipynb** – Complete Python implementation, data analysis, visualizations, and model evaluation.
- **ola.csv** – Dataset used for the project.
- **requirements.txt** – Required Python libraries.
- **README.md** – Project documentation.

## Conclusion

This project provided practical experience in data preprocessing, exploratory data analysis, feature engineering, classification, regression, and model evaluation.

Comparing different regression models with a baseline helped identify the limitations of the selected features and understand the importance of model evaluation.

The project also demonstrated that model performance should be evaluated objectively rather than assuming that a more complex algorithm will always produce better results.
