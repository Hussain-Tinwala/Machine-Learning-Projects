# 🩺 Diabetes Prediction using Support Vector Machine (SVM)

This machine learning project uses **Support Vector Machine (SVM)** to predict whether a patient is **diabetic or not**, based on medical diagnostic measurements. It's a classic **binary classification** problem and a real-world application of ML in healthcare.

---

## 📌 What is SVM?

**Support Vector Machine** is a supervised learning algorithm that finds the **optimal hyperplane** to separate data points into different classes. It’s especially effective for **binary classification** and works well in high-dimensional spaces.

* SVM tries to **maximize the margin** between two classes
* A linear kernel is used in this project for simplicity and speed

---

## 🛠️ Project Workflow

### 1. **Data Collection**

* **Dataset**: [Pima Indians Diabetes Dataset](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)
* **Features**: 8 medical attributes (e.g., glucose, blood pressure, BMI)
* **Target**: `Outcome` (0 = Not Diabetic, 1 = Diabetic)

### 2. **Data Preprocessing**

* Loaded data using Pandas
* Performed exploratory data analysis (EDA)
* Checked for class imbalance
* Standardized features using **StandardScaler** to normalize the input space

### 3. **Train-Test Split**

* Split the dataset into:

  * **Training set**: 80%
  * **Test set**: 20%
* Used `stratify` to preserve class distribution

### 4. **Model Training**

* Trained an SVM model using `sklearn.svm.SVC` with a **linear kernel**
* Linear kernel chosen for simplicity and interpretability

### 5. **Model Evaluation**

* Evaluated the model using:

  * **Accuracy Score**
  * **Confusion Matrix**
  * **Classification Report**

### 6. **Making Predictions**

* Model can predict diabetes status based on new patient data

---

## 📊 Example Output

```python
Accuracy score on training data: 79.2%
Accuracy score on test data:     77.9%
```

#### Sample Confusion Matrix

```
[[89 11]
 [18 36]]
```

#### Sample Classification Report

```
              precision    recall  f1-score   support
       0       0.83        0.89      0.86       100
       1       0.77        0.67      0.72        54
```

---

## 📂 Example Prediction

```python
input_data = (4, 110, 92, 0, 0, 37.6, 0.191, 30)  # new patient data
input_array = np.asarray(input_data).reshape(1, -1)
std_input = scaler.transform(input_array)
prediction = model.predict(std_input)

print("Prediction:", "Diabetic" if prediction[0] == 1 else "Not Diabetic")
```

---

## ✅ Features

* Accurate binary classification using linear SVM
* Standardized input features for consistent predictions
* Handles imbalanced dataset using stratified sampling
* Clean and maintainable codebase
* Easily extendable to other models or pipelines

---

## 🚀 Future Improvements

* Deploy using **Streamlit** for a web-based interface
* Compare with other models (Logistic Regression, Random Forest, etc.)
* Perform hyperparameter tuning (e.g., `C` value in SVM)
* Add exploratory data visualization (pair plots, heatmaps)

---

## 👨‍💻 Tech Stack

* Python 🐍
* NumPy & Pandas
* Scikit-learn (SVM, metrics, preprocessing)
* Jupyter Notebook / Colab

---

## 🧠 Final Note

This project demonstrates how **machine learning** can provide valuable assistance in **medical diagnosis**. With proper preprocessing and evaluation, even a simple linear SVM model can deliver meaningful insights and reliable predictions.

---