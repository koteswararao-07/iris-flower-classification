# iris-flower-classification# Iris Flower Classification

## Overview
This project uses Machine Learning to classify iris flowers into three species:
- Setosa
- Versicolor
- Virginica

The model is trained using the famous Iris dataset available in Scikit-learn.

## Features
- Load Iris dataset
- Exploratory Data Analysis (EDA)
- Data Visualization
- Data Preprocessing
- Train-Test Split
- Model Training
- Performance Evaluation
- Prediction on new samples

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Dataset
The dataset is loaded directly using:

```python
from sklearn.datasets import load_iris
```

## Machine Learning Algorithms
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- K-Nearest Neighbors

## Evaluation Metrics
- Accuracy Score
- Confusion Matrix
- Classification Report

## Results
The Random Forest Classifier achieved approximately **96–100% accuracy** on the Iris dataset (depending on the train/test split and random state).

## How to Run

Clone the repository:

```bash
git clone https://github.com/your-username/iris-flower-classification.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook notebooks/Iris_Classification.ipynb
```

## Author
T. Koteswara Rao
