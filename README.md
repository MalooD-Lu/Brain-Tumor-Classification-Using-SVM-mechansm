# Brain Tumor Classification Using SVM

Detect and classify brain tumors — specifically **pituitary tumors** — from MRI scans with a **Support Vector Machine (SVM)**, benchmarked against a logistic-regression baseline.

## 📋 Overview

Brain tumors are abnormal growths in the brain that can be benign or malignant, and early detection plays a crucial role in improving treatment outcomes. This project classifies MRI images as **no tumor** or **pituitary tumor** using classical machine-learning models.

## 📂 Project Structure

```
├── brain tumor.pptx                          # Presentation
├── respaper.pdf                              # Reference paper
├── Brain tumor Detection using ... .docx     # Project report
└── tumor/
    ├── data/brain_tumor/
    │   ├── Training/{no_tumor, pituitary_tumor}/
    │   └── Testing/{no_tumor, pituitary_tumor}/
    └── proj/
        └── Untitled.ipynb                    # Notebook (data loading, features, SVM)
```

## 🧠 Methodology

- **Data:** Kaggle brain-tumor MRI dataset — 1,401 images total
  - 1,222 training (395 no tumor, 827 pituitary tumor)
  - 179 testing (105 no tumor, 74 pituitary tumor)
- **Preprocessing:** resized to 200×200, grayscale conversion, median filtering.
- **Feature extraction:** 14 features extracted per image; 4 prominent features selected for classification.
- **Models:** SVM (RBF kernel) compared against logistic regression, 80:20 train-test split.
- **Labels:** class 0 = No Tumor, class 1 = Pituitary Tumor.

## ➤ Why SVM?

- **Better generalisation:** unlike logistic regression, SVM optimises both classification error and model complexity to limit overfitting.
- **Handles non-linear boundaries:** the RBF kernel captures complex decision boundaries.

## 📈 Results

- SVM achieved strong training accuracy with tuned hyperparameters.
- On the held-out test set, SVM generalised better than logistic regression (≈3% accuracy gap).

## 🚀 How to Run

```bash
pip install -r requirements.txt
jupyter notebook tumor/proj/Untitled.ipynb
```

Run all cells in the notebook. Update the dataset path at the top if your folder layout differs.

## 📝 References

- Mayo Clinic — Pituitary Tumors
- scikit-learn documentation
