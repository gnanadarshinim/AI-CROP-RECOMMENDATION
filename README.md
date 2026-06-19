# Crop Recommendation System using Machine Learning

## Overview

This project uses Machine Learning techniques to recommend the most suitable crop based on environmental and soil conditions.

The recommendation is generated using key agricultural parameters such as:

- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- Temperature
- Humidity
- Soil pH
- Rainfall

The goal is to help farmers make data-driven decisions that improve crop yield and resource utilization.

---

## Problem Statement

Selecting the right crop for a given soil and climate condition is critical for maximizing agricultural productivity.

Traditional crop selection methods often depend on experience and local knowledge. This project leverages Machine Learning algorithms to provide accurate crop recommendations based on scientific data.

---

## Dataset Features

The dataset contains the following parameters:

| Feature | Description |
|----------|------------|
| N | Nitrogen Content |
| P | Phosphorus Content |
| K | Potassium Content |
| Temperature | Temperature in °C |
| Humidity | Relative Humidity (%) |
| pH | Soil pH Value |
| Rainfall | Rainfall (mm) |
| Label | Recommended Crop |

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- LightGBM
- Jupyter Notebook

---

## Machine Learning Models

The following classification algorithms were implemented and evaluated:

- LightGBM Classifier
- Decision Tree Classifier
- Random Forest Classifier
- Logistic Regression

Model performance was evaluated using:

- Accuracy Score
- Confusion Matrix
- Classification Report

---

## Project Workflow

### 1. Data Collection
Agricultural dataset containing soil and weather parameters.

### 2. Data Preprocessing
- Missing value analysis
- Duplicate removal
- Feature exploration

### 3. Exploratory Data Analysis
- Distribution analysis
- Box plots
- Crop-wise nutrient comparison
- Environmental factor analysis

### 4. Model Training
Training multiple machine learning algorithms for crop prediction.

### 5. Model Evaluation
Comparing models using accuracy and classification metrics.

### 6. Crop Recommendation
Predicting the most suitable crop based on user inputs.

---

## Sample Input

```text
Nitrogen: 90
Phosphorus: 42
Potassium: 43
Temperature: 20.8
Humidity: 82
pH: 6.5
Rainfall: 202
