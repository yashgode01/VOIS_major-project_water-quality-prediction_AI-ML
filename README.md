<img width="1672" height="941" alt="Water Quality Prediction and Analysis" src="https://github.com/user-attachments/assets/e5bf9da5-e770-457d-8091-767cb9a22008" /># Water Quality Prediction and Analysis

<img width="1672" height="941" alt="Water Quality Prediction and Analysis" src="https://github.com/user-attachments/assets/c44d7447-5c67-4f11-b2bb-d4e32ca0d170" />

## Project Overview

This project applies machine learning classification techniques to a water quality dataset to predict whether a water sample is potable or non-potable. The prediction is based on nine measured water quality features.

The project covers data inspection, missing value handling, exploratory data analysis, model training, model evaluation, feature importance and sample prediction. Three classification algorithms are compared: Logistic Regression, Decision Tree and Random Forest.

The target column is `Potability`:
- `0` represents non-potable water.
- `1` represents potable water.

This project is intended for learning and preliminary analysis. A model prediction is not a laboratory test and must not be treated as confirmation that water is safe to drink.

## Dataset

The supplied dataset contains 3,276 records and 10 columns. The nine input features are:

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

## Model Results

The models were evaluated on the held-out test set. The recorded results are:

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.6098 | 0.0000 | 0.0000 | 0.0000 |
| Decision Tree | 0.5960 | 0.4813 | 0.4531 | 0.4668 |
| Random Forest | 0.6631 | 0.6378 | 0.3164 | 0.4230 |

Random Forest achieved the highest accuracy of 0.6631. Decision Tree achieved the highest F1-score of 0.4668. The results show why model performance should be reviewed using more than accuracy alone, especially when the target classes are not balanced.

These scores describe performance on this dataset and test split. They do not guarantee the same performance on other water samples.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib

## Repository Files

| File | Description |
|---|---|
| `Water_Quality_Prediction_and_Analysis.ipynb` | Main notebook containing code, analysis, visualisations and model evaluation |
| `water_potability.csv` | Dataset used in the project |
| `model_comparison.csv` | Saved comparison of model evaluation results |
| `logistic_regression_model.joblib` | Saved Logistic Regression pipeline |
| `decision_tree_model.joblib` | Saved Decision Tree pipeline |
| `random_forest_model.joblib` | Saved Random Forest pipeline |
| `cover.png` | Project banner image for this README |
| `YashGode_Major_Project_Submission.pptx` | Project presentation |

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/water-quality-prediction-ml.git
cd water-quality-prediction-ml
```

Replace `YOUR-USERNAME` with your GitHub username.

### 2. Install the required libraries

```bash
pip install pandas numpy matplotlib scikit-learn joblib jupyter
```

### 3. Start Jupyter Notebook

```bash
jupyter notebook
```

Open `Water_Quality_Prediction_and_Analysis.ipynb` and run the cells from top to bottom. Keep the dataset CSV file in the same folder as the notebook.

## Loading a Saved Model

The trained pipelines can be loaded with Joblib. For example:

```python
import joblib

model = joblib.load("random_forest_model.joblib")
```

To make a prediction, provide a pandas DataFrame containing the same nine input feature columns used during training, in the same feature format.

## Important Note

This project is an academic machine learning exercise. It is not a certified water testing system. Potability predictions should not be used as the only basis for drinking water decisions. Water safety must be confirmed through appropriate laboratory testing and applicable drinking water standards.

## Author

Yash Gode

## Project Type

Academic Major Project in Artificial Intelligence and Machine Learning
