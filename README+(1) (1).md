# Demand Modeling for Shared Bikes (BoomBikes Case Study)

This project builds a Multiple Linear Regression model to predict the demand for shared bikes based on meteorological and seasonal factors. The objective is to help BoomBikes understand demand patterns and optimize business strategy post-pandemic.

---

## Table of Contents
* [General Info](#general-information)
* [Technologies Used](#technologies-used)
* [Model Evaluation](#model-evaluation)
* [Conclusions](#conclusions)
* [Acknowledgements](#acknowledgements)

---

## General Information

### Background
BoomBikes, a US-based bike-sharing provider, experienced significant revenue decline during the COVID-19 pandemic. To recover and grow post-lockdown, the company wants to understand the factors that influence bike rental demand.

### Business Problem
The goal of this project is to:
- Identify the key variables affecting shared bike demand.
- Build a Multiple Linear Regression model to predict demand.
- Evaluate model performance using R² score.
- Provide actionable business insights for strategic decision-making.

### Dataset
The dataset contains daily bike rental information across the American market. It includes:

- Meteorological variables (temperature, humidity, windspeed)
- Seasonal indicators (season, month, weekday)
- Weather conditions
- Year indicator (2018/2019)
- Total rental count (`cnt`) – Target variable

The target variable used for modeling is:
> **cnt** – Total number of bike rentals (casual + registered)

---

## Model Evaluation

- Data cleaning and preprocessing performed
- Categorical variables converted and dummy variables created
- Multicollinearity checked using VIF
- Feature scaling applied using MinMaxScaler
- Residual analysis conducted to validate regression assumptions
- Final model evaluated using R² score on the test dataset

The model achieved strong explanatory power and successfully identified significant demand drivers.

---

## Conclusions

- **Temperature** is the strongest predictor of bike demand.
- Demand significantly increased in 2019 compared to 2018.
- Clear weather conditions positively impact bike rentals.
- Fall and summer seasons show higher rental activity.
- Humidity and adverse weather conditions negatively impact demand.

These insights can help BoomBikes:
- Optimize bike distribution across seasons.
- Prepare inventory based on weather forecasts.
- Strategically plan expansion in growing markets.

---

## Technologies Used

- Python 3.9
- pandas 1.5
- numpy 1.23
- matplotlib 3.6
- seaborn 0.12
- statsmodels 0.13
- scikit-learn 1.2

---

## Acknowledgements

- Dataset provided as part of academic coursework.
- Regression concepts inspired by standard statistical modeling techniques.
- Special thanks to instructors and learning resources that guided this analysis.

---

## Contact

Created by **[@yourgithubusername]**  
Feel free to connect or reach out for discussion!