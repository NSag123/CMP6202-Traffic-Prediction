# CMP6202-Traffic-Prediction 

CMP6202 Artificial Intelligence and Machine Learning Project 
Traffic Volume Prediction using Machine Learning 

This project was completed as part of the CMP6202 Artificial Intelligence and Machine Learning module. 
The aim of the project is to predict traffic volume on Interstate I-94 using weather date and time based information. Machine Learning models were developed and compared to identify the most effective approach for predicting traffic volume. 
The project uses the Metro Interstate Traffic Volume dataset obtained from the UCI Machine Learning Repository. 

This is a regression problem because the goal is to predict a numerical value.
Target variable 
traffic_volume 

The Dataset name is : 
Metro Interstate Traffic Volume 

Source 
UCI Machine Learning Repository 

Dataset size 48,204 records 

Records after cleaning 
48,187 

License 
CC BY 4.0

Data Cleaning and Feature Engineering 
Several steps were carried out to prepare the data before building the machine learning models:
17 duplicate records were removed
The dataset was checked for missing values 
The date_time column was converted into a date and time format 
New time based features were created from the date_time column

These new features included:
Hour 
Day 
Month 
year 
Weekend

These features were added because traffic volume changes depending on the time and day. Creating these extra features helped the models learn traffic patterns more effectively and improve prediction accuracy.


Machine Learning models used :
Linear Regression was used  as a  starting model  because it is a simple and is commonly used for regression problems. It provides a  good starting point for comparing the performance of advanced machine learning models against a simple model.
Random Forest Regressor was used because it can handle more  complex patterns and relationships  in the data. It is suitable for traffic prediction because traffic volume is influenced by many factors  and does not always follow  a simple straight line relationship. 

Features used:

Input features:
temp
rain_1h
snow_1h
clouds_all
hour
day
month
year
weekend
Target Variable:
traffic_volume

Model Evaluation
The models were evaluated using :
Mean Absolute Error (MAE)
Root Mean Squared Error (RMSE)
R-Squared (R²)
The Random Forest model was also evaluated using 5 Fold Cross Validation

Results 
Linear Regression 
MAE: 1656.96
RMSE: 6459.03
R²: -9.44

Random Forest
MAE: 210.07
RMSE: 393.09
R²: 0.961

5 Fold Cross Validation
Scores:
0.9308
0.9244
0.9084
0.9492
0.9232

Average R²: 0.927
Standard Deviation: 0.013
The random Forest model significantly outperformed Linear Regression and was selected as the final model.

Feature Importance 
The Random Forest model identified the following most important features:

Feature 	Importance 
Hour	82.45%
Day	6.11%
Weekend	5.07%
Temperature 	3.33%
Month	1.12%

The results show that the hour of the day was the most important feature  for predicting  traffic volume 

Repository Contents 
README.md
CMP6202_Traffic_Volume_Prediction_Assignment.ipynb
Metro_Interstate_Traffic_Volume.csv
CMP6202 Individual Report Template 2026-2027(6).pdf

Software and Libraries 
The project was developed using 
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn 

How to run the project 

1.	Download or clone the repository 
git  clone https://github.com/NSag123/CMP6202-Traffic-Prediction.git

2.	install required libraries 
pip install pandas numpty matplotlib seaborn skikit-learn

3.	Open the notebook 
CMP6202_Traffic_Volume_Prediction_Assignment.ipynb
4.	Run all cells to view the results 

The project showed that machine learning can be used to predict traffic volume using weather and time based features.

The Random Forest model produced the best performance with:
R² = 0.961

Cross-validation showed that the model was reliable because it produced consistent results with an average R² score of 0.927.

The results showed that time based factors in particular the hour of the day were the most important predictors of traffic volume.

Author
Student ID 22159488
Module CMP6202 Artificial Intelligence and Machine Learning 


