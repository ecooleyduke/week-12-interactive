# week-12-interactive

# Student Alcohol Consumption Predictor

A simple machine learning project that predicts **weekend alcohol consumption (`Walc`)** among students based on demographic, academic, and lifestyle features.

Built using the [Student Alcohol Consumption](https://www.kaggle.com/datasets/uciml/student-alcohol-consumption?resource=download) dataset publicly available on Kaggle.

## Overview

This project uses a **scikit-learn pipeline** to train and evaluate a model that predicts students’ weekend alcohol use levels.  
All training, evaluation, and prediction steps are performed within a single Jupyter notebook:

**📘 `predict_alcohol_consumption.ipynb`**

Inside the notebook, you will:

- Load and preprocess the dataset (`data/student-mat.csv`)
- Train a machine learning model (Random Forest Classifier)
- Evaluate model performance
- Predict alcohol consumption for a new (example) student

## Environment Setup

### Clone this repository

```
git clone https://github.com/ecooleyduke/week-12-interactive
cd week-12-interactive
```

### Create and activate a virtual environment
```
python -m venv venv
```
```
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate  # Windows
```

### Install dependencies
All required Python packages are listed in `requirements.txt`
```
pip install -r requirements.txt
```

## How to Run the Project
### Open the notebook `predict_alcohol_consumption.ipynb`

### Load the Dataset
The dataset is located in:
`data/student-mat.csv`
The notebook automatically loads it using:
`df = pd.read_csv("data/student-mat.csv")`

### Train the Model
Run the notebook cells to:
- Load and clean the dataset
- Encode categorical features and scale numeric ones
- Train a Random Forest Classifier to predict Walc (weekend alcohol consumption)

### Predict Alcohol Consumption for a New Student
At the end of the notebook, you can test the model on new or partial data:
```
example_student = {
    "age": 17,
    "sex": "F",
    "studytime": 2,
    "goout": 3,
    "Dalc": 2
}

predicted_walc = predict_walc(model, example_student, X)
print(f"Predicted weekend alcohol consumption: {predicted_walc}")
```

📂 Project Structure
```
student-alcohol-consumption/
│
├── data/
│   └── student-mat.csv
│
├── predict_alcohol_consumption.ipynb
├── requirements.txt
└── README.md
```

### AI Usage
