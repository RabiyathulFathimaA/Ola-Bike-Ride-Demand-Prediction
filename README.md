# Ola Bike Ride Demand Prediction Using Machine Learning

## Project Overview

This project explores bike rental demand using Machine Learning techniques. It focuses on understanding demand patterns, performing data analysis, engineering useful features, and comparing different machine learning models.

## Objectives

- Analyze bike rental demand data.
- Perform data cleaning and preprocessing.
- Extract useful features from date and time.
- Visualize demand patterns.
- Build and compare machine learning models.
- Evaluate model performance using standard metrics.

## Dataset

- **Total Records:** 10,886
- **Original Features:** 9
- **Target Variable (Regression):** `count`
- **Target Variable (Classification):** `demand_level`
- **Dataset File:** `ola.csv`

The dataset contains the following information:

- Datetime
- Season
- Weather
- Temperature
- Humidity
- Windspeed
- Casual users
- Registered users
- Total rental count

**Note:** The dataset was provided as `ola.csv`, but its original source has not been independently verified. Therefore, it is not confirmed as official Ola company data.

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
2. Data Understanding and Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Demand Classification
6. Regression Model Development
7. Model Evaluation
8. Model Comparison

## Feature Engineering

The following features were created from the existing dataset:

- Hour
- Day of the week
- Month
- Year
- Weekend indicator
- Peak hour indicator
- Hour sine and cosine features
- Month sine and cosine features

These features help represent date and time information for machine learning experiments.

## Machine Learning Models

### Classification

- Random Forest Classifier

The ride demand was classified into three categories:

- Low Demand
- Medium Demand
- High Demand

### Regression

- Baseline Model
- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

## Classification Results

The Random Forest Classifier was used to classify bike rental demand into three categories: Low, Medium and High.

The model achieved approximately **31% classification accuracy**.

This indicates that the classification model had limited predictive performance.

## Regression Model Results

The regression models were evaluated using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R² Score.

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Baseline | 51.765 | 60.298 | -0.000 |
| Linear Regression | 51.802 | 60.365 | -0.002 |
| Random Forest | 52.502 | 61.631 | -0.045 |
| Decision Tree | 69.505 | 84.844 | -0.980 |

## Key Findings

- The dataset contains 10,886 records.
- Date and time features were extracted through feature engineering.
- Demand was divided into Low, Medium and High categories.
- A Random Forest Classifier achieved approximately 31% accuracy.
- Four regression approaches were evaluated.
- The baseline model achieved the lowest MAE.
- The regression models did not outperform the baseline model.
- The results indicate that the selected features provided limited predictive information for estimating ride demand.

## Project Files

- `Ola_Bike_Demand_Prediction.ipynb` – Jupyter Notebook containing data analysis, feature engineering and model development.
- `ola.csv` – Dataset used in the project.
- `requirements.txt` – Python libraries required to run the project.
- `README.md` – Project documentation.

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/RabiyathulFathimaA/Ola-Bike-Ride-Demand-Prediction.git
```

### 2. Navigate to the Project Folder

```bash
cd Ola-Bike-Ride-Demand-Prediction
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Open Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the Notebook

Open `Ola_Bike_Demand_Prediction.ipynb` and execute the cells sequentially.

Make sure `ola.csv` is available in the same project folder.

## Conclusion

This project provided practical experience in data preprocessing, exploratory data analysis, feature engineering, classification, regression and model evaluation.

It also demonstrated the importance of comparing machine learning models against a baseline and understanding model limitations.
