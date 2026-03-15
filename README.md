<img width="3168" height="1344" alt="Machine Learning GuideBook Banner" src="https://github.com/user-attachments/assets/b918b421-f959-4c20-bc62-8389a87cc294" />

# Machine Learning GuideBook

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1YurCUGv1kRJT_GFwlggVxAhziww3mLTP)
![Python](https://img.shields.io/badge/Python-3.7%2B-blue?style=flat&logo=python)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat)
![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-orange?style=flat)

A comprehensive, hands-on guide to Machine Learning that bridges the gap between theoretical mathematics and practical implementation. Covers Supervised Learning, Unsupervised Learning, and the mathematical foundations that power them.

---

## Overview

The **Machine Learning GuideBook** is a structured educational resource providing deep dives into core ML algorithms — complete with mathematical derivations, from-scratch implementations, and practical exercises using industry-standard libraries.

**Who is this for?**
- Students preparing for ML/data science exams or interviews
- Developers solidifying their understanding of ML fundamentals
- Anyone looking for a rigorous yet approachable ML reference

---

## Key Features

- **Complete Algorithm Coverage** — Supervised and Unsupervised learning algorithms explained end-to-end
- **Math & Theory** — Derivations, proofs, and intuition behind each algorithm
- **From-Scratch Implementations** — Build algorithms using only NumPy before using scikit-learn
- **Interactive Exercises** — Problem sets to test both code and theoretical understanding
- **Visual Explanations** — Plots and diagrams for every major concept

---

## Table of Contents

### 1. Supervised Learning
- [Linear Regression](notebooks/supervised/linear_regression.ipynb)
- [Logistic Regression](notebooks/supervised/logistic_regression.ipynb)
- [Decision Trees & Random Forests](notebooks/supervised/decision_trees.ipynb)
- [Support Vector Machines (SVM)](notebooks/supervised/svm.ipynb)
- [K-Nearest Neighbors (KNN)](notebooks/supervised/knn.ipynb)

### 2. Unsupervised Learning
- [K-Means Clustering](notebooks/unsupervised/kmeans.ipynb)
- [Principal Component Analysis (PCA)](notebooks/unsupervised/pca.ipynb)
- [Hierarchical Clustering](notebooks/unsupervised/hierarchical_clustering.ipynb)

### 3. Mathematics for ML
- [Linear Algebra Fundamentals](notebooks/math/linear_algebra.ipynb)
- [Calculus & Gradient Descent](notebooks/math/calculus_gradient_descent.ipynb)
- [Probability & Statistics](notebooks/math/probability_statistics.ipynb)

---

## Getting Started

### Option 1: Google Colab (Recommended — Zero Setup)

Click the badge below to open the full notebook in your browser instantly:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1YurCUGv1kRJT_GFwlggVxAhziww3mLTP)

### Option 2: Run Locally

**Prerequisites:** Python 3.7+, pip

```bash
# 1. Clone the repository
git clone https://github.com/Imaad18/Machine-Learning-GuideBook.git
cd Machine-Learning-GuideBook

# 2. (Optional) Create a virtual environment
python -m venv venv
source venv/bin/activate      # macOS/Linux
venv\Scripts\activate         # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter
jupyter notebook
```

---

## Dependencies

All required packages are listed in [`requirements.txt`](requirements.txt). Core libraries:

| Library | Purpose |
|---|---|
| `numpy` | Numerical computing & matrix operations |
| `pandas` | Data manipulation and analysis |
| `matplotlib` | Plotting and visualization |
| `seaborn` | Statistical data visualization |
| `scikit-learn` | ML algorithms and utilities |
| `scipy` | Scientific computing |
| `jupyter` | Interactive notebook environment |

---

## Project Structure

```
Machine-Learning-GuideBook/
├── notebooks/
│   ├── supervised/        # Supervised learning notebooks
│   ├── unsupervised/      # Unsupervised learning notebooks
│   └── math/              # Mathematical foundations
├── requirements.txt       # Python dependencies
├── CONTRIBUTING.md        # Contribution guidelines
└── README.md
```

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to submit improvements, bug fixes, or new content.

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Author

**Imaad Mahmood**

If you find this guide helpful, consider giving it a star on GitHub!
