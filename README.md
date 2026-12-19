<h1 align="center">❤️ Heart Disease Classification</h1>

<p align="center">
  Predicting the presence of heart disease from clinical measurements with classical machine learning models.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/pandas-Data%20Analysis-150458?logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/NumPy-Numerical-013243?logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Task-Binary%20Classification-success" alt="Task">
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" alt="Status">
</p>

---

## 📑 Table of Contents
- [Overview](#-overview)
- [Dataset](#-dataset)
- [Project Workflow](#-project-workflow)
- [Models](#-models)
- [Results](#-results)
- [Key Takeaways](#-key-takeaways)
- [Limitations](#-limitations)
- [Future Work](#-future-work)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Tech Stack](#-tech-stack)
- [Author](#-author)

---

## 🔎 Overview
Cardiovascular disease is one of the leading causes of death worldwide, and early detection can save lives. This project builds and compares four classical machine learning classifiers that predict whether a patient has heart disease from 13 clinical features.

The goal is not only to get good numbers, but to follow a **clean and honest ML workflow**: careful data cleaning, no data leakage, model selection on a validation set, and a **single final evaluation** on an untouched test set.

## 📊 Dataset
- **Source:** Heart Attack Analysis & Prediction dataset (Kaggle)
- **File:** `heart.csv`
- **Size:** 303 patients, 14 columns (13 features + target)

| Feature | Description |
|---|---|
| `age` | Age in years |
| `sex` | Sex (1 = male, 0 = female) |
| `cp` | Chest pain type (0–3) |
| `trtbps` | Resting blood pressure (mm Hg) |
| `chol` | Serum cholesterol (mg/dl) |
| `fbs` | Fasting blood sugar > 120 mg/dl (1 = true) |
| `restecg` | Resting electrocardiographic results (0–2) |
| `thalachh` | Maximum heart rate achieved |
| `exng` | Exercise-induced angina (1 = yes) |
| `oldpeak` | ST depression induced by exercise relative to rest |
| `slp` | Slope of the peak exercise ST segment |
| `caa` | Number of major vessels (0–3) colored by fluoroscopy |
| `thall` | Thalassemia (1–3) |
| `output` | Original target column |

> ⚠️ **Target label note:** the original `output` column is inverted relative to its description. Comparing `exng`, `oldpeak` and `caa` between the two classes shows that `output = 1` corresponds to patients **without** disease. It was therefore flipped to `disease = 1 - output`, so that **1 = disease** and **0 = healthy**.

## 🛠️ Project Workflow
1. **Data cleaning** 🧹
   - Removed 1 duplicate row
   - Removed 6 rows with invalid values (`caa = 4`, `thall = 0`)
   - Final dataset: **296 samples**
2. **Exploratory data analysis** 📈
   - Class distribution
   - Histograms of numerical features
   - Categorical features (`sex`, `cp`, `exng`, `thall`) versus the target
   - Correlation heatmap
3. **Preprocessing** ⚙️
   - One-hot encoding of `cp`, `restecg`, `slp`, `thall`
   - `StandardScaler` fitted on the **training set only** (no data leakage)
4. **Data split** ✂️
   - Stratified 60 / 20 / 20 split with `random_state=42`
   - 177 training, 59 validation and 60 test samples
5. **Modeling and tuning** 🤖
   - K for KNN and `max_depth` for the Decision Tree were selected by validation F1 score
6. **Evaluation** 🏁
   - Models compared on the validation set (Accuracy, Precision, Recall, F1, ROC-AUC)
   - Confusion matrices and ROC curves
   - The best model (by AUC) was evaluated **once** on the test set

## 🤖 Models
| Model | Notes |
|---|---|
| **Logistic Regression** | Linear baseline, outputs calibrated probabilities |
| **K-Nearest Neighbors** | `K = 5`, chosen from 1–21 (odd values) by validation F1 |
| **Gaussian Naive Bayes** | Fast probabilistic baseline |
| **Decision Tree** | `max_depth = 3`, chosen from 1–10 by validation F1; easy to interpret |

## 🏆 Results

### Validation set (59 samples)
| Model | Accuracy | Precision | Recall | F1 | AUC |
|---|---|---|---|---|---|
| 🥇 Logistic Regression | 0.881 | 0.885 | 0.852 | 0.868 | **0.957** |
| KNN (K=5) | 0.898 | 0.889 | 0.889 | 0.889 | 0.902 |
| Gaussian Naive Bayes | 0.847 | 0.821 | 0.852 | 0.836 | 0.899 |
| Decision Tree (depth=3) | 0.831 | 0.840 | 0.778 | 0.808 | 0.870 |

### Final test set (60 samples) — Logistic Regression
| Accuracy | Precision | Recall | F1 | AUC |
|---|---|---|---|---|
| 0.800 | 0.900 | 0.643 | 0.750 | 0.894 |

## 💡 Key Takeaways
- **Logistic Regression** achieved the best validation AUC. On this small, tabular dataset a simple linear model performed as well as or better than more flexible models.
- On the test set, **precision (0.90) is much higher than recall (0.64)**. In a medical setting, missing sick patients is costly, so in practice the decision threshold should be lowered to favor recall.
- Features such as exercise-induced angina (`exng`), ST depression (`oldpeak`) and the number of major vessels (`caa`) showed a clear difference between healthy and sick patients during EDA.

## ⚠️ Limitations
- The dataset is small (296 samples), so the validation and test sets contain only 59 and 60 patients. Metrics are therefore **noisy**, and the gap between validation AUC (0.957) and test AUC (0.894) should be interpreted with caution.
- A single train/validation/test split was used rather than cross-validation.
- This project is for **learning purposes only** and must not be used for real medical diagnosis.

## 🚀 Future Work
- [ ] Use stratified k-fold cross-validation for more reliable estimates
- [ ] Tune the decision threshold to increase recall
- [ ] Try Random Forest, Gradient Boosting and SVM
- [ ] Add feature importance / model interpretation

## 📁 Project Structure
```
heart-disease-classification/
├── heart_disease.ipynb   # Full analysis and modeling notebook
├── heart.csv             # Dataset
├── requirements.txt      # Python dependencies
└── README.md             # Project documentation
```

## ▶️ How to Run
```bash
# 1. Clone the repository
git clone https://github.com/aghamohammadrafipardis-tech/heart-disease-classification.git
cd heart-disease-classification

# 2. (Optional) create a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS / Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch the notebook
jupyter notebook heart_disease.ipynb
```

## 🧰 Tech Stack
- **Language:** Python
- **Data:** pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Machine learning:** scikit-learn
- **Environment:** Jupyter Notebook, VS Code

## 👤 Author
**aghamohammadrafipardis-tech**
Computer Engineering student, aiming at medical computer vision and AI.

🔗 [GitHub](https://github.com/aghamohammadrafipardis-tech)

---

<p align="center">⭐ If you found this project useful, consider giving it a star!</p>
