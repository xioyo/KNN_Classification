# K-Nearest Neighbors (KNN) Classification – Iris Dataset

## 📌 Objective
The goal of this task is to understand and implement **K-Nearest Neighbors (KNN)** for a classification problem using the famous **Iris Dataset**.  
We focus on:
- Normalizing features
- Tuning the number of neighbors (K)
- Evaluating accuracy
- Visualizing decision boundaries

---

## 📂 Dataset
**Name:** Iris Dataset  
**Source:** [Kaggle – Iris Dataset](https://www.kaggle.com/datasets/uciml/iris)  
**Description:**  
- 150 samples  
- 4 numeric features: *SepalLengthCm*, *SepalWidthCm*, *PetalLengthCm*, *PetalWidthCm*  
- Target: *Species* (Setosa, Versicolor, Virginica)

---

## ⚙️ Workflow
1. **Import and Explore Data** – Load CSV, check data types, and preview.
2. **Preprocessing** – Normalize features using `StandardScaler`.
3. **Split Data** – Train/test split using `train_test_split`.
4. **Train KNN Model** – Use `KNeighborsClassifier` from scikit-learn.
5. **Tune K** – Test multiple K values, plot accuracy vs K.
6. **Best K Selection** – Choose K with the highest accuracy.
7. **Decision Boundary Plot** – Visualize class separation (SepalLength vs SepalWidth).
8. **Evaluation** – Compute accuracy score and confusion matrix.

---

## 📊 Results
- Accuracy peaks around **K=7** and remains stable up to K=13.
- **Setosa** is well-separated from other species in sepal dimensions.
- **Versicolor** and **Virginica** have some overlap in sepal space.
- Feature scaling is crucial for KNN performance.
- The choice of K impacts the smoothness of the decision boundary.

---

## 📦 Libraries Used
- Python 3.x
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 🏷️ References
- [Scikit-learn Documentation](https://scikit-learn.org/stable/modules/neighbors.html)
- [Kaggle – Iris Dataset](https://www.kaggle.com/datasets/uciml/iris)
