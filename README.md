\# Ola Bike Ride Demand Prediction Using Machine Learning



\## Project Overview



This project explores bike rental demand using Machine Learning techniques. It focuses on understanding demand patterns, performing data analysis, engineering useful features, and comparing different machine learning models.



\## Objectives



\- Analyze bike rental demand data.

\- Perform data cleaning and preprocessing.

\- Extract useful features from date and time.

\- Visualize demand patterns.

\- Build and compare machine learning models.

\- Evaluate model performance using standard metrics.



\## Dataset



\- Total records: 10,886

\- Original features: 9

\- Target variable: `count`

\- Dataset file: `ola.csv`



The dataset contains datetime, season, weather, temperature, humidity, windspeed, casual users, registered users, and total rental count.



Note: The original dataset's source has not been independently verified.



\## Technologies Used



\- Python

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Scikit-learn

\- Jupyter Notebook



\## Project Workflow



1\. Data Loading

2\. Data Cleaning

3\. Exploratory Data Analysis

4\. Feature Engineering

5\. Demand Classification

6\. Regression Model Development

7\. Model Evaluation

8\. Model Comparison



\## Machine Learning Models



\### Classification

\- Random Forest Classifier



\### Regression

\- Linear Regression

\- Decision Tree Regressor

\- Random Forest Regressor

\- Baseline Model



\## Regression Model Results



| Model | MAE | RMSE | R² Score |

|---|---:|---:|---:|

| Baseline | 51.765 | 60.298 | -0.000 |

| Linear Regression | 51.802 | 60.365 | -0.002 |

| Random Forest | 52.502 | 61.631 | -0.045 |

| Decision Tree | 69.505 | 84.844 | -0.980 |



\## Key Findings



\- The dataset contains 10,886 records.

\- Feature engineering was performed using date and time information.

\- Four regression approaches were evaluated.

\- The baseline model achieved the lowest MAE.

\- The regression models did not outperform the baseline model.

\- The results indicate weak predictive relationships between the available features and rental demand.



\## Project Files



\- `Ola\_Bike\_Demand\_Prediction.ipynb` – Jupyter Notebook containing analysis and model development.

\- `ola.csv` – Dataset used in the project.

\- `README.md` – Project documentation.



\## How to Run



1\. Clone or download this repository.

2\. Install the required libraries.

3\. Open the Jupyter Notebook.

4\. Run the notebook cells sequentially.



Install dependencies:



```bash

pip install pandas numpy matplotlib seaborn scikit-learn jupyter

```



\## Conclusion



This project provided practical experience in data preprocessing, exploratory data analysis, feature engineering, machine learning model development, and model evaluation.



It also demonstrated the importance of evaluating machine learning models against a baseline and understanding dataset limitations.

