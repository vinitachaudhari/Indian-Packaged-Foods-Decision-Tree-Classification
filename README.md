# Indian Packaged Foods Classification Using Decision Tree

## 1. Project Overview

This project focuses on classifying Indian packaged food products into different categories using the **Decision Tree Classification** algorithm.

The model uses nutritional information such as calories, carbohydrates, proteins, fats, sugar, and other nutritional values to predict the category of a packaged food product.

## 2. Problem Statement

Build a Machine Learning Classification model using the Decision Tree algorithm to predict the most suitable category of packaged food products based on their nutritional attributes.

## 3. Objectives

- Understand and analyze the packaged food dataset.
- Perform Exploratory Data Analysis (EDA).
- Check missing and duplicate values.
- Perform data cleaning and preprocessing.
- Handle missing nutritional values using median imputation.
- Visualize nutritional information.
- Train a Decision Tree Classification model.
- Evaluate model performance.
- Predict the category of a new packaged food product.

## 4. Dataset Description

**Dataset Name:** Indian Packaged Foods Dataset

The dataset contains nutritional information about different packaged food products.

**Important Features:**

- Serving Size
- Calories
- Carbohydrates
- Proteins
- Total Fat
- Saturated Fat
- Trans Fat
- Sugar
- Sodium
- Dietary Fiber
- Cholesterol
- Calcium
- Iron

**Target Variable:** `Category`

## 5. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 6. Machine Learning Algorithm

**Decision Tree Classification**

Decision Tree is a supervised machine learning algorithm used for classification and prediction. It makes decisions based on different input features and classifies data into appropriate categories.

In this project, the Decision Tree algorithm is used to classify packaged food products based on their nutritional information.

## 7. Project Workflow

1. Import required Python libraries.
2. Load the dataset.
3. Understand the dataset structure.
4. Perform statistical analysis.
5. Check missing and duplicate values.
6. Remove duplicate records.
7. Perform Exploratory Data Analysis.
8. Visualize nutritional features.
9. Convert nutritional values into numeric format.
10. Handle missing values using median imputation.
11. Separate input features and target variable.
12. Split the dataset into training and testing sets.
13. Train the Decision Tree Classification model.
14. Predict food categories.
15. Evaluate model performance.
16. Visualize the Decision Tree.
17. Predict the category of a new packaged food product.

## 8. Model Evaluation

The model performance is evaluated using:

- **Accuracy:** Measures the percentage of correct predictions.
- **Precision:** Measures how many predicted positive classifications are correct.
- **Recall:** Measures how many actual positive classifications are correctly identified.
- **F1 Score:** Represents the balance between precision and recall.
- **Confusion Matrix:** Shows the actual and predicted classifications.

## 9. How to Run the Project

**Step 1: Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Open the project folder**

```bash
cd Indian-Packaged-Foods-Decision-Tree-Classification
```

**Step 3: Install required libraries**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

**Step 4: Start Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5:** Open the notebook and run all cells.

## 10. Project Outcome

A Decision Tree Classification model was developed to predict the category of packaged food products using nutritional information. The dataset was explored and preprocessed before model training. The model was evaluated using Accuracy, Precision, Recall, F1 Score, and Confusion Matrix. Finally, the trained model was used to predict the category of a new packaged food product.

## 11. Conclusion

This project demonstrates the application of the Decision Tree Classification algorithm to classify Indian packaged food products. It includes data preprocessing, exploratory data analysis, missing value handling, model training, evaluation, and prediction.

