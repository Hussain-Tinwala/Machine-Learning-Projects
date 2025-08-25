# 🔍 Sonar Rock vs. Mine Classification using Logistic Regression

This project uses **logistic regression** to classify sonar signals as either **rock** or **mine** based on sonar frequency data. It's a classic **binary classification** problem, and a great example of how machine learning can help with real-world signal interpretation.

---

## 📌 What is Logistic Regression?

**Logistic regression** is a simple yet powerful machine learning algorithm used for **binary classification**. It predicts whether an input belongs to one of two categories by calculating a **probability** between 0 and 1.

* If the probability ≥ 0.5 → Predicts **Class 1** (e.g., Mine)
* If the probability < 0.5 → Predicts **Class 0** (e.g., Rock)

---

## 🛠️ Project Workflow

### 1. **Data Collection**

* Dataset: [Sonar dataset](https://archive.ics.uci.edu/ml/datasets/Connectionist+Bench+%28Sonar,+Mines+vs.+Rocks%29)
* Each sample contains 60 sonar readings and a label (`R` for Rock, `M` for Mine)

### 2. **Data Preprocessing**

* Loaded the dataset with Pandas
* Cleaned and explored the data
* Converted categorical labels (`R`, `M`) to numeric (`0`, `1`)

### 3. **Data Splitting**

* Split the data into:

  * **Training set**: 90%
  * **Test set**: 10%
* Used `stratify` to maintain class balance in both sets

### 4. **Model Training**

* Applied **Logistic Regression** from `scikit-learn`
* Trained the model using the training data

### 5. **Model Evaluation**

* Tested the model on unseen test data
* Evaluated using accuracy score, confusion matrix, and classification report

### 6. **Prediction**

* Given new sonar input data, the model predicts:

  * **Rock (0)**
  * **Mine (1)**

---

## ✅ Features

* Simple and interpretable model
* Fast training and prediction
* Balanced evaluation with stratified data splitting
* Easy to extend or integrate into apps

---

## 🚀 Future Improvements

* Add a Streamlit web app for user-friendly predictions
* Explore other classification models like SVM or Random Forest
* Perform feature selection or dimensionality reduction

---

## 📂 Example Prediction

```python
input_data = (0.034, 0.045, ..., 0.023)  # 60 features
model.predict([input_data])  # Output: [1] → Mine
```

---

## 👨‍💻 Tech Stack

* Python 🐍
* Pandas & NumPy
* Scikit-learn (LogisticRegression)
* Jupyter / Google Colab

---

## 🧠 Final Note

Logistic regression may be simple, but it’s **very effective for binary classification** tasks like this. This project shows how to take a real-world dataset, process it, train a model, and make meaningful predictions.

---