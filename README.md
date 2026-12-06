<img width="1672" height="941" alt="Water Quality Prediction and Analysis" src="https://github.com/user-attachments/assets/e5bf9da5-e770-457d-8091-767cb9a22008" />

# Water Quality Prediction and Analysis - VOIS_Major_Project

## Project Overview

This project applies machine learning classification techniques to a water quality dataset to predict whether a water sample is potable or non-potable. The prediction is based on nine measured water quality features. The project covers data inspection, missing value handling, exploratory data analysis, model training, model evaluation, feature importance and sample prediction. Three classification algorithms are compared: Logistic Regression, Decision Tree and Random Forest.

The target column is `Potability`:
- `0` represents non-potable water.
- `1` represents potable water.

## Dataset

The dataset contains 3,276 records and 10 columns. The nine input features are:

- pH
- Hardness
- Solids
- Chloramines
- Sulfate
- Conductivity
- Organic Carbon
- Trihalomethanes
- Turbidity

The target feature is `Potability`.

Missing values are present in pH, Sulfate and Trihalomethanes. The notebook handles missing values with median imputation inside the model pipelines. This allows the imputer to learn median values from the training data rather than from the full dataset.

## Project Workflow

1. Load the water quality dataset.
2. Inspect the dataset structure, missing values, class distribution and duplicate records.
3. Explore the data using summary statistics and visualisations.
4. Separate the input features from the target column.
5. Split the data into training and testing sets using an 80 to 20 split with stratification.
6. Prepare the data using median imputation. Standard scaling is used for Logistic Regression.
7. Train Logistic Regression, Decision Tree and Random Forest classifiers.
8. Evaluate the models using accuracy, precision, recall, F1-score and confusion matrices.
9. Review feature importance for the tree-based models.
10. Run a sample prediction and save the trained model pipelines with Joblib.

## Machine Learning Models

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
