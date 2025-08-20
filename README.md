# code_alpha-iris-flower-classification
# 🌸 Iris Flower Classification — CodeAlpha Internship Task 1

## 📌 Project Overview
This project is a **Machine Learning classification task** where we predict the species of an Iris flower (Setosa, Versicolor, Virginica) based on its sepal and petal measurements.  
It is one of the most popular beginner datasets to understand supervised learning.

## 📊 Dataset
- **Source:** [Iris Dataset (Kaggle)](https://www.kaggle.com/datasets/saurabh00007/iriscsv)  
- **Features:** Sepal Length, Sepal Width, Petal Length, Petal Width  
- **Target:** Species of Iris flower  

## ⚙️ Steps Performed
1. Loaded the dataset using Pandas.  
2. Performed **data exploration** and checked for missing values.  
3. Visualized the dataset using **Seaborn pairplots** and a **correlation heatmap**.  
4. Defined features (X) and target (y).  
5. Split the data into **training (80%)** and **testing (20%)** sets.  
6. Trained two models:  
   - Logistic Regression  
   - Random Forest Classifier  
7. Evaluated the models using:  
   - Accuracy Score  
   - Confusion Matrix  
   - Classification Report  
8. Saved the best model (`iris_model.pkl`) using Joblib.  

## 📈 Results
- Logistic Regression Accuracy: ~95%  
- Random Forest Accuracy: ~97–100%  

The **Random Forest Classifier** performed best for this dataset.

## 🚀 How to Run
1. Clone the repository:  
   ```bash
   git clone "https://github.com/TanviBabhale/code_alpha-iris-flower-classification"
