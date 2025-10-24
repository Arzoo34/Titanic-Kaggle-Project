# Titanic Kaggle Project

## Overview
This is a beginner-friendly machine learning project for the [Kaggle Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic) competition.  
The goal is to predict whether a passenger survived the Titanic shipwreck based on features like age, gender, class, and other personal information.

---

## Dataset
The dataset is provided by Kaggle and consists of two main CSV files:

- **train.csv**: Contains passenger data with known survival outcomes.
- **test.csv**: Contains passenger data without survival outcomes; predictions are submitted for evaluation.
- **gender_submission.csv**: Example submission file provided by Kaggle.



## Project Structure
Titanic-Kaggle-Project/
│
├── notebooks/ # Jupyter notebooks
│ └── titanic_analysis.ipynb
├── scripts/ # Python scripts
│ └── titanic_model.py
├── data/ # Optional: store CSVs if small
├── README.md
└── requirements.txt # Python dependencies

---

## Methodology
1. **Data Preprocessing**
   - Handle missing values (Age, Fare, Embarked)
   - Encode categorical variables (Sex, Embarked)
   - Create dummy variables for categorical features

2. **Modeling**
   - Random Forest Classifier used for prediction
   - Features used: `Pclass`, `Sex`, `Age`, `SibSp`, `Parch`, `Fare`, `Embarked_C`, `Embarked_Q`, `Embarked_S`

3. **Prediction**
   - Model trained on `train.csv`
   - Predictions made for `test.csv`
   - Submission saved as `submission.csv` in Kaggle format

---

## How to Run
1. Clone the repository:
```bash
git clone https://github.com/Arzoo34/Titanic-Kaggle-Project.git
Install dependencies:

pip install -r requirements.txt


Place the downloaded CSV files (train.csv, test.csv) into the data/ folder.

Run the Python script or Jupyter notebook:

python scripts/titanic_model.py


The prediction file submission.csv will be generated, ready to submit to Kaggle.

Results

Achieved a baseline accuracy using Random Forest.

Can be improved by feature engineering, hyperparameter tuning, and testing other models.

Dependencies

Python 3.x

pandas

scikit-learn

Install all dependencies with:

pip install pandas scikit-learn
