# Ola Bike Ride Demand Prediction Using Machine Learning

## Project Overview

This project focuses on analyzing bike ride demand data and predicting bike rental demand using Machine Learning techniques.

The project uses historical bike rental data to understand demand patterns based on weather conditions, temperature, humidity, time, and other factors.

Both classification and regression techniques are explored to understand and evaluate bike demand prediction.

## Objectives

- Analyze historical bike rental demand data.
- Understand the relationship between weather conditions and bike demand.
- Perform Exploratory Data Analysis (EDA).
- Create useful features from date and time information.
- Classify bike demand into Low, Medium, and High categories.
- Predict bike rental count using regression models.
- Compare different machine learning models.
- Evaluate model performance using appropriate metrics.

## Dataset Information

- **Dataset File:** `ola.csv`
- **Total Records:** 10,886
- **Original Features:** 9
- **Date Range:** January 1, 2011 – March 29, 2012
- **Regression Target:** `count`
- **Classification Target:** `demand_level`
  
Dataset Note: This dataset is used for educational and machine learning practice purposes. Its original source has not been independently verified.

### Original Dataset Columns

| Column | Description |
|---|---|
| datetime | Date and time of bike rental |
| season | Season information |
| weather | Weather condition |
| temp | Temperature |
| humidity | Humidity level |
| windspeed | Wind speed |
| casual | Casual user rentals |
| registered | Registered user rentals |
| count | Total bike rentals |

**Dataset Note:** This dataset is used for educational and machine learning practice purposes. Its original source has not been independently verified.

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
3. Data Cleaning
4. Exploratory Data Analysis (EDA)
5. Feature Engineering
6. Demand Classification
7. Bike Rental Count Prediction
8. Model Evaluation
9. Model Comparison

## Feature Engineering

The following features were created from the original dataset:

- `hour` – Extracted hour from datetime.
- `day_of_week` – Day of the week.
- `month` – Month of the year.
- `year` – Year information.
- `is_weekend` – Identifies weekend days.
- `is_peak_hour` – Identifies peak demand hours.
- `hour_sin` and `hour_cos` – Cyclical hour features.
- `month_sin` and `month_cos` – Cyclical month features.
- `demand_level` – Categorizes demand into Low, Medium, and High.

**Final Dataset Shape:** 10,886 rows × 20 columns.

## Exploratory Data Analysis (EDA)

The following visualizations were performed:

- Bike rental demand distribution.
- Average bike demand by hour.
- Daily demand analysis.
- Weekday and weekend demand comparison.
- Correlation heatmap.
- Actual vs Predicted bike rental demand.

These visualizations help understand demand patterns and relationships between different features.

## Classification Model

A Random Forest Classifier was used to classify bike demand into three categories:

- Low
- Medium
- High

The `demand_level` column was used as the target variable.

Features that directly contribute to calculating the target (`casual`, `registered`, and `count`) were excluded from the classification input to avoid target leakage.

**Classification Accuracy: 31.04%**

The classification model showed limited predictive performance, indicating that further feature improvements and model tuning may be required.

## Regression Models

Regression models were used to predict the total bike rental count.

The following models were evaluated:

1. Dummy Regressor (Baseline)
2. Linear Regression
3. Decision Tree Regressor
4. Random Forest Regressor

### Model Evaluation Metrics

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted values.
- **RMSE (Root Mean Squared Error):** Measures prediction error while giving more weight to larger errors.
- **R² Score:** Measures how well the model explains variations in the target variable.

### Final Model Comparison

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Baseline | 51.765 | 60.298 | -0.000 |
| Linear Regression | 51.802 | 60.365 | -0.002 |
| Random Forest | 52.502 | 61.631 | -0.045 |
| Decision Tree | 69.505 | 84.844 | -0.980 |

## Model Evaluation

The regression models were compared using MAE, RMSE, and R² score.

- The Baseline model achieved the lowest MAE and RMSE.
- Linear Regression and Random Forest performed slightly worse than the baseline.
- Decision Tree showed higher prediction errors.
- The negative R² scores indicate that the regression models did not explain the variation in bike rental demand effectively.

The results show that the evaluated models need further improvement to achieve better prediction performance.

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

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

Open `Ola_Bike_Demand_Prediction.ipynb` and run the notebook cells.

## Project Files

- **Ola_Bike_Demand_Prediction.ipynb:** Contains data analysis, feature engineering, visualizations, model training, and evaluation.
- **ola.csv:** Dataset used for the project.
- **requirements.txt:** Contains the required Python libraries.
- **README.md:** Project documentation.

## Conclusion

This project demonstrates the application of Machine Learning techniques for bike rental demand analysis and prediction.

Through data preprocessing, feature engineering, visualization, classification, and regression, different approaches to understanding bike demand were explored.

The model comparison highlighted the importance of evaluating machine learning models against a baseline before selecting a suitable model.
