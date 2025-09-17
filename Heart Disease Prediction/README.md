# 🔍 Heart Disease Prediction using Machine Learning

This project uses **logistic regression** to classify patients as having or not having **heart disease** based on their clinical and demographic data. It's a classic **binary classification** problem, and a great example of how machine learning can provide preliminary health insights.

-----

## 📌 What is Logistic Regression?

**Logistic regression** is a simple yet powerful machine learning algorithm used for **binary classification**. It predicts whether an input belongs to one of two categories by calculating a **probability** between 0 and 1.

  * If the probability ≥ 0.5 → Predicts **Class 1** (e.g., Heart Disease)
  * If the probability \< 0.5 → Predicts **Class 0** (e.g., No Heart Disease)

-----

## 🛠️ Project Workflow

### 1\. **Data Collection**

  * Dataset: [Heart Disease Dataset]
  * Each sample contains 13 clinical features (e.g., age, cholesterol, blood pressure) and a label (`0` for No Disease, `1` for Disease).

### 2\. **Data Preprocessing**

  * Loaded the dataset with Pandas
  * Cleaned and explored the data
  * Separated features (`X`) from the target variable (`Y`)

### 3\. **Data Splitting**

  * Split the data into:

  \* **Training set**: 80%
  \* **Test set**: 20%

  * Used `stratify` to maintain class balance in both sets

### 4\. **Model Training**

  * Applied **Logistic Regression** from `scikit-learn`
  * Trained the model using the training data

### 5\. **Model Evaluation**

  * Tested the model on unseen test data
  * Evaluated using accuracy score, confusion matrix, and classification report

### 6\. **Prediction**

  * Given new patient input data, the model predicts:

  \* **No Heart Disease (0)**
  \* **Heart Disease (1)**

-----

## ✅ Features

  * Simple and interpretable model
  * Fast training and prediction
  * Balanced evaluation with stratified data splitting
  * Easy to extend or integrate into apps

-----

## 🚀 Future Improvements

  * Add a Streamlit web app for user-friendly predictions
  * Explore other classification models like SVM or Random Forest
  * Perform feature selection or dimensionality reduction

-----

## 📂 Example Prediction

```python
input_data = (37, 1, 2, 130, 250, 0, 1, 187, 0, 3.5, 0, 0, 2)
model.predict([input_data])  # Output: [1] → Heart Disease
```

-----

## 👨‍💻 Tech Stack

  * Python 🐍
  * Pandas & NumPy
  * Scikit-learn (LogisticRegression)
  * Jupyter / Google Colab

-----

## 🧠 Final Note

Logistic regression may be simple, but it’s **very effective for binary classification** tasks like this. This project shows how to take a real-world dataset, process it, train a model, and make meaningful predictions.

-----