# QA 2 (Unit 2): Model Evaluation and Comparison

**Name:** Archana.S  
**Reg No:** 25MSIC106  
**Subject:** Machine Learning — Analytical & Critical Thinking  

---

## 📌 Objective

Train and evaluate two classification models and compare their performance using standard evaluation metrics.

**Models Compared:**
- Logistic Regression
- Decision Tree

---

## 📁 Repository Structure

```
QA2-Model-Evaluation/
│
├── QA2_Model_Evaluation.ipynb   # Google Colab / Jupyter Notebook
├── docs/
│   └── QA2_Model_Evaluation.docx  # Written explanation (Word Document)
└── README.md
```

---

## 📊 Dataset

- **Name:** Breast Cancer Wisconsin Dataset  
- **Source:** `sklearn.datasets.load_breast_cancer()`  
- **Samples:** 569 (212 Malignant, 357 Benign)  
- **Features:** 30 numeric features  
- **Target:** 0 = Malignant, 1 = Benign  
- **Split:** 80% Train / 20% Test (stratified)

---

## ⚙️ Models & Setup

| Setting | Logistic Regression | Decision Tree |
|--------|---------------------|---------------|
| Key Parameter | max_iter=1000 | max_depth=5 |
| Scaling | StandardScaler | Not required |
| random_state | 42 | 42 |

---

## 📈 Results Summary

| Metric | Logistic Regression | Decision Tree |
|--------|---------------------|---------------|
| Accuracy | ~97.37% | ~93.86% |
| Precision | ~97.22% | ~94.37% |
| Recall | ~98.59% | ~95.77% |
| F1 Score | ~97.90% | ~95.07% |
| Train-Test Gap | ~1.3% ✅ | ~5.7% ⚠️ |

---

## 🔍 Key Findings

- **Logistic Regression performed better** across all four metrics
- **Decision Tree shows mild overfitting** (5.7% train-test gap vs 1.3% for LR)
- Logistic Regression generalizes well due to L2 regularization and the dataset being largely linearly separable
- Decision Tree is more interpretable but requires pruning to reduce overfitting

---

## 🚀 How to Run

1. Open `QA2_Model_Evaluation.ipynb` in [Google Colab](https://colab.research.google.com/)
2. Click **Runtime → Run All**
3. No additional installation needed — all libraries are pre-installed in Colab

**Libraries used:**
```python
numpy, pandas, matplotlib, seaborn
sklearn (datasets, model_selection, preprocessing, linear_model, tree, metrics)
```

---

## 📄 Submission Contents

| File | Description |
|------|-------------|
| `QA2_Model_Evaluation.ipynb` | Full code: data loading, training, evaluation, visualizations |
| `docs/QA2_Model_Evaluation.docx` | Written analysis and explanation |
| `README.md` | This file |
