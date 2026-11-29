# Personality Classification | Machine Learning

A machine learning project that predicts whether an individual is an **Introvert or Extrovert** based on their social behavior and lifestyle characteristics.

The project focuses on building a complete classification workflow, from initial data inspection and preprocessing to model optimization and prediction submission.

## 🎯 Project Overview

The objective is to develop a binary classification model capable of predicting personality types using behavioral features.

**Target variable:** `Personality`
- `0` — Extrovert
- `1` — Introvert

**Dataset:**
- Training samples: 18,524
- Test samples: 6,175
- Input features: 7

**Competition:** Kaggle Playground Series - Season 5, Episode 7  
**Competition name:** Predict the Introverts from the Extroverts.
**Competition URL:** [Kaggle Playground Series - S5E7](https://www.kaggle.com/competitions/playground-series-s5e7/data)

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## ⚙️ Project Workflow

### 1. Data Loading & Validation
- Loaded training and testing datasets.
- Checked dataset dimensions and column alignment.
- Identified missing values and duplicate records.
- Inspected numerical distributions and potential outliers.
- Checked categorical values for inconsistencies.

### 2. Data Preprocessing
- Numerical missing values: Mean imputation using training statistics.
- Categorical missing values: Random sampling based on observed category distributions.
- Categorical encoding: Label Encoding.
- Outlier analysis: Inspected potential outliers and retained valid observations.

### 3. Cross-Validation
Implemented **5-Fold Stratified Cross-Validation** to evaluate model performance while maintaining class proportions across folds.

Evaluation metrics:
- Accuracy
- Precision
- Recall
- F1-score

### 4. Model Training & Optimization

Used **Random Forest Classifier** with GridSearchCV for hyperparameter optimization.

Parameters explored:
- `n_estimators`
- `max_depth`
- `min_samples_split`
- `min_samples_leaf`
- `max_features`

The model was optimized using weighted F1-score.

### 5. Prediction & Submission
- Generated predictions on unseen test data.
- Decoded predictions into their original personality labels.
- Validated submission dimensions, missing values, and duplicate IDs.
- Exported the final predictions to CSV.

## 📊 Model Performance

**Best Cross-Validation Score:**

| Metric | Score |
|---|---:|
| Weighted F1-score | 0.9691 |

Evaluation was performed using 5-Fold Stratified Cross-Validation.

## 📁 Project Structure

```text
personality-classification/
│
├── personality_classification_pipeline.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

Dataset files and generated submissions are excluded from the repository using `.gitignore`.

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/harutyun0avanesyan/personality-classification/tree/main
cd personality-classification
```

### 2. Install dependencies

Make sure Python is installed, then run:

```bash
pip install -r requirements.txt
```

### 3. Download the dataset

Download the competition dataset from Kaggle.

Place the following files in the project root directory:

```text
train.csv
test.csv
```

Note: You may need to sign in to Kaggle and accept the competition rules before downloading the data.

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `personality_classification_pipeline.ipynb` and run all cells.

The notebook will generate `submission.csv` containing the final predictions.

## 💡 Key Takeaways

This project provided practical experience with:

- Exploratory Data Analysis and data validation.
- Handling missing values and categorical variables.
- Feature preprocessing and encoding.
- Stratified Cross-Validation.
- Hyperparameter optimization using GridSearchCV.
- Random Forest classification.
- Model evaluation and prediction validation.

---

**Author:** Harutyun Avanesyan

**Project Type:** Supervised Machine Learning | Binary Classification
