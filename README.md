# Wheat Kernel Classification – Supervised Machine Learning  
- **Author:** Brian Andrés López Castro  
- **Date:** 2024  

This project performs **supervised learning and classification analysis** on a wheat kernel dataset using **geometric and morphological parameters** such as **area, perimeter, compactness, kernel length, and asymmetry coefficient**.  
The goal is to compare the performance of various **classification algorithms** — **Decision Tree (DT)**, **Naive Bayes (NB)**, **K-Nearest Neighbors (KNN)**, and **Support Vector Machine (SVM)** — after applying **data normalization** and **hyperparameter tuning** to optimize model accuracy.

---

## Dataset Source
- **Wheat Kernel Dataset:** Three wheat varieties — *Kama*, *Rosa*, and *Canadian* (70 samples each) — obtained via **soft X-ray imaging** from the **Institute of Agrophysics**, Polish Academy of Sciences, Lublin.  
- The dataset was originally published on [Kaggle](https://www.kaggle.com/).

---

## Methods

1. **Data Preprocessing**
   - Data cleaning, normalization, and variable separation.
2. **Model Training**
   - Algorithms tested: Decision Tree, Naive Bayes, KNN, and SVM.
   - Hyperparameter tuning using `RandomizedSearchCV`.
3. **Model Evaluation**
   - Accuracy, Confusion Matrix, and Classification Report (Precision, Recall, F1-score).

---

## Results Summary

| Algorithm | Accuracy |
|------------|-----------|
| Decision Tree (DT) | **87%** |
| Naive Bayes (NB) | **89%** |
| K-Nearest Neighbors (KNN) | **92%** |
| Support Vector Machine (SVM) | **97%** |

It is evident that **hyperparameter tuning** allows us to achieve optimal and efficient results while reducing manual testing time.  
The **SVM** model performed best (97%), although such high accuracy may indicate **overfitting** due to the educational and normalized nature of the dataset.  
Further testing on unseen data or with the **KNN** algorithm is recommended for validation.

---

## Libraries Used

```bash
pandas
numpy
matplotlib
seaborn
scikit-learn
