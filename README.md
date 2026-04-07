# Titanic Survival Prediction
## Titanic Survival Prediction

This project builds a complete machine learning pipeline to predict passenger survival on the Titanic using Python and scikit-learn.
The objective is to transform cleaned and prepared data into a predictive model that can estimate survival outcomes based on passenger characteristics.

The project demonstrates a professional end-to-end machine learning workflow commonly used in data science and entry-level machine learning roles.

---
##  What This Project Covers

- Data preprocessing and feature preparation
- Handling missing values using statistical methods
- Encoding categorical variables for machine learning
- Scaling numeric features for model performance
- Building a Logistic Regression classification model
- Evaluating model performance using multiple metrics
- Performing cross-validation for reliable results
- Saving and reusing the trained machine learning model

## Dataset Information
The dataset contains passenger information from the Titanic disaster, including:

- Passenger class (Pclass)
- Gender (Sex)
- Age
- Number of siblings/spouses aboard (SibSp)
- Number of parents/children aboard (Parch)
- Ticket fare (Fare)
- Port of embarkation (Embarked)
- Survival status (Survived)

Target variable:

- Survived (0 = Did not survive, 1 = Survived)

---
## Tools & Technologies Used

- Python – Primary programming language
- Jupyter Notebook – Interactive development environment
- Pandas – Data loading and manipulation
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization
- Scikit-learn – Machine learning and model evaluation
-Joblib – Model saving and loading

---
## Machine Learning Tasks
- Loading and preparing the dataset
- Selecting relevant features and target variable
- Handling missing numeric values using median
- Handling missing categorical values using most frequent value
- Encoding categorical variables using One-Hot Encoding
- Scaling numeric features using StandardScaler
- Building a machine learning pipeline using ColumnTransformer
- Training a Logistic Regression classification model
- Evaluating performance using accuracy and classification metrics
- Generating confusion matrix and ROC curve
- Performing 5-fold cross-validation
- Saving trained model as model.joblib
- Reloading saved model and making predictions

---
## Model Evaluation Metrics
The model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC Curve
- ROC-AUC Score
- Cross-validation performance (mean and standard deviation)

---
## Learning Resources
- Python Official Documentation
- Pandas Documentation
- NumPy Documentation
- Scikit-learn Documentation
- Matplotlib Documentation

---
## Useful Links
- https://scikit-learn.org/stable/
- https://pandas.pydata.org/docs/
- https://numpy.org/doc/
- https://matplotlib.org/stable/contents.html
- https://joblib.readthedocs.io/

---
## How to Run the Project
1. Clone the repository
2. Install required libraries:

```
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```
3. Open the Jupyter Notebook:
```
jupyter notebook
```
4. Run the notebook:
```
Titanic_Survival_Prediction_Model.ipynb
```
5.The trained model will be saved automatically as:
```
model.joblib
```
---
## Project Workflow

The machine learning workflow followed in this project:

- Load dataset
- Preprocess data
- Build machine learning pipeline
- Train Logistic Regression model
- Evaluate model performance
- Perform cross-validation
- Save trained model
- Reload model and predict new data

---
## Conclusion

This project demonstrates a complete machine learning pipeline for binary classification using real-world data.
It highlights practical skills in data preprocessing, model building, evaluation, and model persistence.

The workflow reflects a minimum professional standard for machine learning projects in internships and entry-level data science roles.

---
## 👤 Author

Mayank Patel

⭐ If you find this project useful, feel free to star the repository.
