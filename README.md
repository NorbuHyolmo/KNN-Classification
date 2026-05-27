# Data Classification Using AI — KNN Classifier

A supervised machine learning project that classifies Iris flower species using the K-Nearest Neighbors algorithm. This is Project 2 of the DecodeLabs AI Industrial Training Kit (Batch 2026).

## 📌 About the Project

This project demonstrates the fundamental pipeline of a supervised learning model — from loading and scaling data, to training, predicting, and evaluating results. The Iris dataset is used as the benchmark, and KNN is applied as the classification algorithm.

## ⚙️ How It Works

The project follows the **IPO (Input → Process → Output)** model:

1. **Input** — Load the Iris dataset and explore its features
2. **Scaling** — Normalize features using StandardScaler to prevent distance bias
3. **Split** — Divide data into 80% training and 20% testing
4. **Process** — Train a KNN model with K=5 on the training set
5. **Output** — Evaluate using a Confusion Matrix, F1 Score, and Classification Report


## ✅ Features

- Built-in Iris dataset — no external files needed
- Feature scaling with StandardScaler to improve KNN accuracy
- 80/20 train-test split with shuffle and fixed random state
- KNN classification with K=5
- Evaluation using Confusion Matrix, F1 Score, and Classification Report


## 📈 Results

| Metric | Score |
|--------|-------|
| F1 Score (weighted) | 1.00 |
| Accuracy | 100% |

```
Confusion Matrix:
[[10  0  0]
 [ 0  9  0]
 [ 0  0 11]]
```

All 30 test samples were classified correctly across all 3 species.

## 🚀 How to Run

1. Clone the repository
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```bash
jupyter notebook KNN_Classification.ipynb
```

## 🛠️ Built With

- Python 3
- scikit-learn
- NumPy
- Pandas
- Jupyter Notebook


## 📚 Key Concepts Demonstrated

- Supervised learning pipeline
- Feature scaling and why it matters for KNN
- Train-test split and data leakage prevention
- K-Nearest Neighbors algorithm
- Model evaluation with Confusion Matrix and F1 Score

