# Breast Cancer Prediction using K-Nearest Neighbors (KNN)

## 📌 About the Project

This project demonstrates the implementation of the **K-Nearest Neighbors (KNN)** algorithm for breast cancer classification. The objective is to predict whether a tumor is **malignant** or **benign** based on various medical features.

The project follows a complete machine learning workflow, including data preprocessing, feature scaling, model training, evaluation, and model serialization.

## 🎯 Model Used

* **Algorithm:** K-Nearest Neighbors (KNN)
* **Type:** Supervised Machine Learning
* **Task:** Binary Classification

## ⚙️ Process Followed

1. Loaded the Breast Cancer dataset.
2. Explored the dataset and checked its structure.
3. Verified that there were no missing values.
4. Split the data into training and testing sets.
5. Applied **StandardScaler** to normalize feature values.
6. Trained a **KNeighborsClassifier** model.
7. Generated predictions on the test dataset.
8. Evaluated the model using:

   * Accuracy Score
   * Confusion Matrix
   * Classification Report
9. Experimented with different values of **K** to observe performance changes.
10. Saved the trained model using `pickle` for future use.

## 📊 Evaluation Metrics

* Accuracy Score
* Confusion Matrix
* Precision
* Recall
* F1-Score

## 📁 Project Structure

```
breast_cancer_knn/
│── breast_cancer_knn.ipynb
│── knn_model.pkl
│── README.md
└── requirements.txt
```

## 🚀 Key Learning Outcomes

* Understood the working principle of the KNN algorithm.
* Learned why feature scaling is essential for distance-based models.
* Explored the impact of the `K` parameter on model performance.
* Gained hands-on experience with classification model evaluation.
* Practiced saving and reusing trained machine learning models.

## ✅ Conclusion

The K-Nearest Neighbors algorithm provides a simple yet effective approach for classification tasks by making predictions based on the closest training examples. With proper preprocessing and feature scaling, KNN can achieve strong performance on structured datasets such as breast cancer diagnosis, making it an excellent algorithm for learning the fundamentals of supervised machine learning.
