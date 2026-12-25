# Diabetes Health Indicators – Multiclass Classification

An academic machine learning project completed during my M.S. in Computer Science at Clarkson University.

## Objective

Compare machine learning models to classify diabetes status into three categories: No Diabetes, Pre-diabetes, and Diabetes.

## Dataset

- CDC BRFSS 2015 Diabetes Health Indicators
- 253,680 original records
- 229,781 records after cleaning
- 21 input features

[Download Dataset](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset)

Download `diabetes_012_health_indicators_BRFSS2015.csv` and rename it to `HW01_DiabetesHealthIndicator_Dataset.csv`.

## Methodology

- Exploratory data analysis and preprocessing
- Stratified 70/10/20 train-validation-test split
- Hyperparameter tuning and cross-validation
- Class-weighted neural network training
- Model evaluation using macro F1-score

## Results

| Model | Test Macro F1 |
|---|---:|
| Neural Network | 0.4084 |
| Decision Tree (Tuned) | 0.3946 |
| Decision Tree (Default) | 0.3946 |
| Logistic Regression | 0.3920 |
| Gradient Boosting | 0.3919 |
| Random Forest | 0.3917 |
| LinearSVC | 0.3550 |

The neural network achieved 0.4258 in the original academic experiment and 0.4084 during local reproduction.

## Feature Importance

![Random Forest Feature Importance](rf_feature_importance.png)

## Technologies

Python, Pandas, NumPy, Scikit-learn, TensorFlow/Keras,
Matplotlib, Seaborn, Jupyter Notebook.

## Run Locally

Requires Python 3.13.

```bash
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Place the downloaded CSV in the project folder, open
the notebook in VS Code with the Jupyter extension,
select the virtual environment, and run all cells.

## Limitations

The dataset has significant class imbalance.
This project is intended for academic experimentation,
not clinical diagnosis.