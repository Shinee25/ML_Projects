# Iris Flower Classification

## Project Overview

This project implements a Machine Learning classification system to predict Iris flower species based on four numerical measurements.

The project uses Scikit-Learn to train, evaluate, compare, and optimize multiple classification algorithms.

## Dataset

The Iris dataset contains four features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target classes:
- 0: Setosa
- 1: Versicolor
- 2: Virginica

## Machine Learning Workflow

1. Data loading and preprocessing
2. Exploratory Data Analysis (EDA)
3. Data cleaning and duplicate removal
4. Feature and target separation
5. Train-test splitting
6. Model training
7. Model evaluation
8. Model comparison
9. Hyperparameter tuning using GridSearchCV
10. Model saving and loading using Joblib

## Algorithms Compared

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest

## Results

| Model | Cross-Validation Accuracy |
|---|---:|
| Logistic Regression | 95.83% |
| KNN (default) | 94.17% |
| Decision Tree | 95.00% |
| Random Forest | 95.00% |
| Tuned KNN (K=11) | 96.67% |

**Final Test Accuracy (Tuned KNN): 100%**

Note: Test accuracy was calculated using 30 held-out samples.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn
- Joblib
- Jupyter Notebook

## Project Structure

```text
Iris_Classification/
├── data/
├── notebooks/
├── models/
├── README.md
└── requirements.txt
```

## How to Run

1. Clone this repository.
2. Install dependencies:

   `pip install -r requirements.txt`

3. Open the Jupyter Notebook:

   `notebooks/iris_classification.ipynb`

4. Run the notebook cells.

## Author

Machine Learning Projects Portfolio