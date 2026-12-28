# Road Traffic Accident Severity Prediction Using ANN

## Project Overview

Road traffic accidents are a major public safety concern, often resulting in injuries, loss of life, and economic consequences. This project focuses on predicting accident severity using an Artificial Neural Network (ANN) based on accident-related factors.

The project includes data understanding, exploratory data analysis, data preprocessing, feature engineering, and ANN model development to classify accident severity.

## Dataset Description

### Road Traffic Accident Dataset

This project uses the **Road Traffic Accident Dataset** from Kaggle.

## Dataset Source

Kaggle – Road Traffic Accident Dataset

https://www.kaggle.com/datasets/saurabhshahane/road-traffic-accidents

The dataset was collected from the Addis Ababa Sub-city Police Department and covers road traffic accidents recorded between 2017 and 2020.

**Dataset Details:**
- Total records: 12,316
- Total columns: 32
- Input features: 31
- Target variable: `Accident_severity`

**Target Classes:**
- Slight Injury
- Serious Injury
- Fatal Injury

## Project Objectives

- Understand and analyze road traffic accident data.
- Perform Exploratory Data Analysis (EDA).
- Identify and handle missing values and duplicate records.
- Perform data cleaning and preprocessing.
- Apply suitable encoding techniques.
- Handle class imbalance.
- Build an Artificial Neural Network (ANN) model.
- Evaluate model performance using classification metrics.
- Predict accident severity based on accident-related features.

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras

## Project Workflow

### Module 1 – Data Understanding and Exploratory Data Analysis (EDA)

- Import required libraries and dataset.
- Understand the dataset structure and features.
- Analyze numerical and categorical variables.
- Identify missing values and duplicate records.
- Visualize accident patterns and severity distribution.
- Perform initial data cleaning.

### Module 2 – Feature Separation and Train-Test Split

- Separate independent features (X) and target variable (y).
- Identify the target column `Accident_severity`.
- Separate numerical and categorical features.
- Perform stratified train-test splitting.
- Prepare training and testing datasets.

### Module 3 – Numerical Preprocessing

- Handle missing numerical values.
- Apply suitable scaling techniques.
- Perform standardization and normalization where required.
- Prepare numerical features for ANN model training.

### Module 4 – Categorical Encoding

- Identify categorical features.
- Apply suitable encoding techniques.
- Convert categorical values into numerical representations.
- Prepare encoded features for ANN model training.

### Module 5 – ANN Model Development and Evaluation

- Handle class imbalance using suitable techniques.
- Build an Artificial Neural Network using TensorFlow and Keras.
- Define input, hidden, and output layers.
- Select suitable activation functions and optimizer.
- Train the ANN model.
- Evaluate model performance using classification metrics.
- Analyze confusion matrix and classification report.
- Save the trained model for future predictions.

## Data Preprocessing

The following preprocessing techniques are applied:

- Handling missing values.
- Removing duplicate records.
- Separating independent and target variables.
- Identifying numerical and categorical features.
- Encoding categorical variables.
- Scaling numerical features.
- Splitting the dataset into training and testing sets.
- Handling class imbalance where required.

## ANN Model Evaluation

The Artificial Neural Network is evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

These metrics help understand how effectively the model predicts the different accident severity classes.

## Model Saving and Prediction

The trained ANN model is saved using the appropriate model-saving format and can be loaded later to predict accident severity for new input data.

## Team Members and Module Contributions

| Module | Member Name | Contribution |
|---|---|---|
| Module 1 | Harisanker S Paleri | Data preparation and exploratory analysis |
| Module 2 | Ashmi Fathima S | Base neural network creation and training |
| Module 3 | Arya R.B | Model experimentation (hidden layers, neurons, loss functions, activation functions) |
| Module 4 | Mahadevan M | Evaluation analysis and data visualization |
| Module 5 | Gokul R.S | Model persistence and GitHub integration |

## Expected Outcome

The project aims to develop an Artificial Neural Network model capable of classifying road traffic accidents into slight, serious, and fatal injury categories based on accident-related features.

## Conclusion

This project demonstrates the application of deep learning techniques in road traffic accident severity prediction. It covers the complete workflow, from data understanding and preprocessing to ANN model development and evaluation.

