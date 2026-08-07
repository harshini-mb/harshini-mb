# Diabetes Prediction using Machine Learning

## Project Overview

This project uses Machine Learning to predict whether a person is likely to have diabetes based on various medical and health-related features.

The project covers the complete Machine Learning workflow, including data loading, preprocessing, exploratory data analysis, model training, evaluation, and prediction.

## Objectives

* Analyze the diabetes dataset
* Understand the relationship between different features
* Perform data preprocessing and cleaning
* Explore the dataset using visualizations
* Train a Machine Learning classification model
* Evaluate the model's performance
* Make predictions based on patient-related features

## Dataset

The dataset contains medical diagnostic information used for diabetes prediction.

Typical features include:

* Pregnancies
* Glucose
* Blood Pressure
* Skin Thickness
* Insulin
* BMI
* Diabetes Pedigree Function
* Age

**Target:** Diabetes outcome (0 = No Diabetes, 1 = Diabetes)

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

## Project Workflow

### 1. Data Loading

The dataset is loaded into Python using Pandas.

### 2. Data Preprocessing

The data is checked for missing values, inconsistencies, and other issues before model training.

### 3. Exploratory Data Analysis

EDA is performed to understand:

* Feature distributions
* Relationships between variables
* Correlations between features
* Patterns associated with diabetes

Visualizations such as histograms, box plots, and correlation heatmaps are used.

### 4. Data Splitting

The dataset is divided into training and testing sets to train the model and evaluate its performance on unseen data.

### 5. Model Training

A Machine Learning classification algorithm is trained using the processed dataset.

### 6. Model Evaluation

The trained model is evaluated using suitable classification metrics such as:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

### 7. Prediction

The trained model is used to predict the diabetes outcome for new input data.

## Project Structure

```text
Diabetes-Prediction/
│
├── diabetes-prediction-for-beginners-with-eda.ipynb
├── README.md
└── dataset/
    └── diabetes.csv
```

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Open:

```text
diabetes-prediction-for-beginners-with-eda.ipynb
```

5. Run the notebook cells sequentially.

## Results

The Machine Learning model was trained and evaluated using the diabetes dataset. The notebook contains the detailed Exploratory Data Analysis, visualizations, model evaluation, and prediction results.

## Disclaimer

This project is developed for **educational and Machine Learning practice purposes**. The predictions should not be used as a substitute for professional medical diagnosis.

## Internship

This project was completed as part of **Week 1 of my AI & ML internship at InternPe**.

#MachineLearning #Python #DataScience #AI #DiabetesPrediction
