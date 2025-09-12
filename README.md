# Heart Disease Classification
[![Ask DeepWiki](https://devin.ai/assets/askdeepwiki.png)](https://deepwiki.com/Sagar387/Heart_disease_Classification)

This repository contains a Jupyter Notebook that walks through a complete machine learning project to predict the presence of heart disease in patients based on a set of medical attributes. The project uses the Cleveland Heart Disease dataset from the UCI Machine Learning Repository.

## Project Goal

The objective is to build a machine learning model that can predict whether a patient has heart disease with high accuracy (target of 95%). The notebook covers all stages of a data science project, from data exploration and visualization to model training, hyperparameter tuning, and evaluation.

## Data Dictionary

The dataset contains the following 14 attributes:

- **age**: The age of the individual.
- **sex**: The gender of the individual.
  - `1` = Male
  - `0` = Female
- **cp** (Chest-pain type): The type of chest pain experienced by the individual.
  - `0` = Typical angina
  - `1` = Atypical angina
  - `2` = Non-anginal pain
  - `3` = Asymptomatic
- **trestbps** (Resting Blood Pressure): The resting blood pressure of the individual in mmHg.
- **chol** (Serum Cholesterol): The serum cholesterol level in mg/dl.
- **fbs** (Fasting Blood Sugar): Indicates if fasting blood sugar is > 120 mg/dl.
  - `1` = True
  - `0` = False
- **restecg** (Resting ECG): The results of the resting electrocardiogram.
  - `0` = Normal
  - `1` = ST-T wave abnormality
  - `2` = Left ventricular hypertrophy
- **thalach** (Max heart rate achieved): The maximum heart rate achieved by the individual.
- **exang** (Exercise-induced angina):
  - `1` = Yes
  - `0` = No
- **oldpeak**: ST depression induced by exercise relative to rest.
- **slope**: The slope of the peak exercise ST segment.
  - `0` = Upsloping
  - `1` = Flat
  - `2` = Downsloping
- **ca**: The number of major vessels (0–3) colored by fluoroscopy.
- **thal** (Thalassemia):
  - `1, 3` = Normal
  - `6` = Fixed defect
  - `7` = Reversible defect
- **target**: The target variable indicating the presence of heart disease.
  - `1` = Yes (has heart disease)
  - `0` = No (does not have heart disease)

## Methodology

The project follows a structured approach:

1.  **Exploratory Data Analysis (EDA)**: The initial phase involves understanding the data. This includes checking for missing values, analyzing the distribution of features, and visualizing the relationships between different attributes and the target variable using plots like bar charts, histograms, and a correlation heatmap.

2.  **Modeling**: Three different classification models are initially trained and evaluated:
    *   Logistic Regression
    *   K-Neighbors Classifier (KNN)
    *   Random Forest Classifier

3.  **Hyperparameter Tuning**: To improve model performance, hyperparameter tuning is performed using:
    *   Manual tuning for the K-Neighbors Classifier.
    *   `RandomizedSearchCV` for Logistic Regression and Random Forest.
    *   `GridSearchCV` for the best-performing model (Logistic Regression) to find the optimal hyperparameters.

4.  **Model Evaluation**: The final, tuned Logistic Regression model is evaluated using a comprehensive set of metrics:
    *   Confusion Matrix
    *   ROC Curve and AUC Score
    *   Classification Report (Precision, Recall, F1-Score)
    *   Cross-validated accuracy, precision, recall, and F1-score to ensure the model's robustness.

5.  **Feature Importance**: The coefficients of the final Logistic Regression model are analyzed to understand which medical attributes are the most significant predictors of heart disease.

## Results

After training and tuning, the Logistic Regression model was identified as the best-performing model. The cross-validated metrics for the final model are as follows:

| Metric    | Score      |
|-----------|------------|
| Accuracy  | `~84.7%`   |
| Precision | `~82.1%`   |
| Recall    | `~92.1%`   |
| F1-Score  | `~86.7%`   |


The negative coefficients for `sex`, `exang`, `oldpeak`, `ca`, and `thal` suggest a negative correlation with the presence of heart disease, while positive coefficients for `cp` and `slope` indicate a positive correlation.

## How to Use

To run this project, clone the repository and ensure you have the necessary Python libraries installed.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/sagar387/Heart_disease_Classification.git
    cd Heart_disease_Classification
    ```

2.  **Install dependencies:**
    The project requires the following libraries. You can install them using pip:
    ```bash
    pip install numpy pandas matplotlib seaborn scikit-learn jupyter
    ```

3.  **Run the Jupyter Notebook:**
    Launch Jupyter and open the `end_to_end_heart_disease_classification.ipynb` file to view the complete analysis.
    ```bash
    jupyter notebook
