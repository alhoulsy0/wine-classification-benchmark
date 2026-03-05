# 🍷 Wine Classification Benchmark: SVM & Dimensionality Reduction

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Benchmark](https://img.shields.io/badge/Task-Classification-blue?style=for-the-badge)](https://github.com/alhoulsy0/wine-classification-benchmark)

## 📌 Project Overview
This project evaluates the classification performance of **Support Vector Machines (SVM)** under various feature engineering constraints. Specifically, it compares the impact of **Standardization**, **Principal Component Analysis (PCA)**, and **Linear Discriminant Analysis (LDA)** across Linear, Polynomial, and RBF kernels.

## 🧪 Experimental Design
The benchmark tests 9 distinct configurations:
1. **Feature Scaling:** Comparing raw vs. Standardized inputs.
2. **Unsupervised Reduction:** PCA for variance-based compression.
3. **Supervised Reduction:** LDA for class-separability optimization.
4. **Kernels:** Systematic testing of `linear`, `poly`, and `rbf`.

## 📂 Repository Structure
* `notebooks/`: Contains the `01_svm_dimensionality_benchmark.ipynb` with detailed performance logs.
* `assets/`: Visualization of decision boundaries and confusion matrices.

## 🚀 Quick Start
```bash
git clone [https://github.com/alhoulsy0/wine-classification-benchmark.git](https://github.com/alhoulsy0/wine-classification-benchmark.git)
pip install scikit-learn pandas matplotlib seaborn
