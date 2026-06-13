# House Price Prediction using Machine Learning

## Project Overview
This project predicts house prices using a Linear Regression model. The dataset contains information about house features such as bedrooms, bathrooms, living area, lot size, condition, waterfront view, and construction year.

## Objective
The objective of this project is to build a machine learning model that can estimate house prices based on property features.

## Dataset
House Sales Dataset

### Features Used
- Bedrooms
- Bathrooms
- Square Foot Living Area
- Square Foot Lot Area
- Floors
- Waterfront
- View
- Condition
- Square Foot Above Ground
- Square Foot Basement
- Year Renovated
- House Age

### Target Variable
- Price

## Data Preprocessing
- Extracted ZIP dataset
- Loaded dataset using Pandas
- Removed unnecessary columns:
  - Date
  - Street
  - City
  - StateZip
  - Country
- Removed records with zero price values
- Created a new feature:
  - House Age = Current Year - Year Built
- Dropped the original Year Built column

## Exploratory Data Analysis
- Dataset information and structure analysis
- Correlation Heatmap visualization
- Feature correlation analysis with house prices

## Machine Learning Model
Algorithm Used:
- Linear Regression

## Train-Test Split
- Training Data: 80%
- Testing Data: 20%

## Evaluation Metrics
The model was evaluated using:
- RMSE (Root Mean Squared Error)
- R² Score

## Visualizations
- Correlation Heatmap
- Actual vs Predicted Price Scatter Plot
- Actual vs Predicted Price Plot with Perfect Prediction Line

## Model Saving
The trained model was saved using Joblib:

- house_price_model.pkl
- house_price_model_cleaned.pkl
- house_price_model_house_age.pkl

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- Joblib
- Google Colab

## Author
Amina

## Internship
Submitted as part of the Syntecxhub Machine Learning Internship Program.
