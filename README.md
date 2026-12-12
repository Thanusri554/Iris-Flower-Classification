
# Iris Classification – Machine Learning Project

## 1. Project Overview
This project uses Machine Learning to classify Iris flowers into different species based on their physical measurements.

## 2. Objective
To build a classification model that predicts Iris flower species using four features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

## 3. Dataset
Dataset: Iris Classification Dataset (Kaggle)

## 4. Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## 5. Model Performance
The trained model achieved an accuracy of approximately 93.33%.

## 6. Confusion Matrix

[[11, 0, 0],
 [0, 9, 1],
 [0, 1, 8]]

## 7. Saved Model
The trained model is saved as:

iris_model.pkl

## 8. How to Use the Model

First, install the required libraries:

pip install scikit-learn joblib

Then load the saved model:

import joblib

model = joblib.load('iris_model.pkl')

## 9. Example Prediction

prediction = model.predict([[5.1, 3.5, 1.4, 0.2]])

print("Predicted Iris Species:", prediction)

## 10. Conclusion
The project successfully demonstrates the use of Machine Learning classification to predict Iris flower species based on flower measurements. 1. Project Overview
This project uses Machine Learning to classify Iris flowers into different species based on their physical measurements.

 2. Objective
To build a classification model that predicts Iris flower species using four features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

 3. Dataset
Dataset: Iris Classification Dataset (Kaggle)

 4. Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

 5. Model Performance
The trained model achieved an accuracy of approximately 93.33%.

 6. Confusion Matrix

[[11, 0, 0],
 [0, 9, 1],
 [0, 1, 8]]

 7. Saved Model
The trained model is saved as:

iris_model.pkl

8. How to Use the Model

First, install the required libraries:

pip install scikit-learn joblib

Then load the saved model:

import joblib

model = joblib.load('iris_model.pkl')

 9. Example Prediction

prediction = model.predict([[5.1, 3.5, 1.4, 0.2]])

print("Predicted Iris Species:", prediction)

 10. Conclusion
The project successfully demonstrates the use of Machine Learning classification to predict Iris flower species based on flower measurements.