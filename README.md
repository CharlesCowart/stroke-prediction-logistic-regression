# Stroke Prediction with Logistic Regression

**Authors:** Charles Cowart and Marceli Okonski

## Overview

Can we predict whether someone will have a stroke based on their medical and demographic information?

Some relationships are well known, such as hypertension raising stroke risk. This project goes further and uses logistic regression to estimate stroke likelihood for an individual and to see which factors carry the most weight.

## Dataset

[Stroke Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/stroke-prediction-dataset) from Kaggle: 5,110 individuals.

| Feature | Description |
|---|---|
| `gender` | Gender of the patient |
| `age` | Age of the patient |
| `hypertension` | Whether the patient has hypertension (0/1) |
| `heart_disease` | Whether the patient has heart disease (0/1) |
| `ever_married` | Marital status |
| `work_type` | Type of employment |
| `Residence_type` | Urban or rural residence |
| `avg_glucose_level` | Average blood glucose level |
| `bmi` | Body mass index |
| `smoking_status` | Smoking history |
| `stroke` | Whether the patient had a stroke (0/1, target) |

## Approach

1. Explore and clean the data (including missing BMI values)
2. Encode categorical features and scale numeric ones
3. Address class imbalance
4. Train a logistic regression classifier
5. Evaluate performance and interpret coefficients
