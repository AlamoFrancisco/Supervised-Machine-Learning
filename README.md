# Supervised Machine Learning — COVID-19 Vaccine Uptake Classification

This repository contains a supervised machine-learning notebook using **K-Nearest Neighbours (KNN)** to classify likely COVID-19 vaccine uptake from selected Understanding Society survey variables.

The project uses social and health-related predictors to model whether respondents are likely or unlikely to take a COVID-19 vaccine.

## Project overview

The notebook covers:

- loading and reviewing survey data
- selecting outcome and predictor variables
- cleaning invalid and missing responses
- exploratory data analysis
- binary recoding of vaccine-likelihood responses
- train/test split
- one-hot encoding of categorical variables
- standardising continuous predictors
- class balancing with ADASYN
- KNN model selection with cross-validation
- comparison with Logistic Regression
- final evaluation using accuracy, confusion matrix, and classification report

## Dataset

The notebook uses Understanding Society COVID-19 survey data.

The dataset is not included in this repository. Access may require registration or approval through Understanding Society / UK Data Service.

Understanding Society:

<https://www.understandingsociety.ac.uk/>

Expected local data file:

```text
UnderstandingSocietyCovidNov2020.csv
```

## Main notebook

```text
Supervised_MachineL_KNN.ipynb
```

## Methods used

- Python data analysis with `pandas` and `numpy`
- exploratory visualisation with `seaborn` and `matplotlib`
- preprocessing with `scikit-learn`
- class balancing with `imbalanced-learn` / ADASYN
- K-Nearest Neighbours classification
- Logistic Regression comparison
- cross-validation
- confusion matrix and classification report

## How to run

Create an environment and install the required packages:

```bash
pip install -r requirements.txt
```

Then open the notebook:

```bash
jupyter notebook Supervised_MachineL_KNN.ipynb
```

Place the Understanding Society CSV file in the repository root before running the notebook.

## Repository structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
└── Supervised_MachineL_KNN.ipynb
```

## Notes

This is an exploratory notebook created for supervised machine-learning practice. It demonstrates the end-to-end workflow from data preparation to model evaluation, using KNN as the main classifier and Logistic Regression as a comparison model.
