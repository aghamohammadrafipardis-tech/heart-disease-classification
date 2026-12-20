
# ❤️ Heart Disease Classification

A Machine Learning project focused on predicting the presence of heart disease using clinical measurements and classical classification algorithms.

This project explores data preprocessing, exploratory data analysis, feature engineering, model training, hyperparameter tuning, and performance evaluation to compare different classification models.

## 🎯 Problem

Cardiovascular diseases are among the major health challenges worldwide. Early identification of potential heart disease can help support further medical assessment.

The goal of this project is to develop and compare Machine Learning classification models that predict the presence of heart disease based on clinical features.

The project focuses on:
- Identifying patterns in clinical measurements.
- Exploring relationships between patient features and heart disease.
- Comparing different classification algorithms.
- Evaluating model performance using multiple metrics.

## 📊 Dataset

- **Dataset:** Heart Attack Analysis & Prediction Dataset
- **Source:** Kaggle
- **Original File:** `heart.csv`
- **Original Samples:** 303
- **Features:** 13 clinical features
- **Target Variable:** Heart disease presence

### Dataset Features

| Feature | Description |
|---|---|
| `age` | Age in years |
| `sex` | Sex |
| `cp` | Chest pain type |
| `trtbps` | Resting blood pressure |
| `chol` | Serum cholesterol |
| `fbs` | Fasting blood sugar |
| `restecg` | Resting ECG results |
| `thalachh` | Maximum heart rate achieved |
| `exng` | Exercise-induced angina |
| `oldpeak` | ST depression |
| `slp` | Slope of peak exercise ST segment |
| `caa` | Number of major vessels |
| `thall` | Thalassemia |
| `output` | Original target variable |

**Target Variable:**

The original `output` column was inverted relative to its description.

It was transformed into:

- `1`: Heart disease
- `0`: No heart disease

**Data Cleaning:**
- Removed 1 duplicate row.
- Removed 6 rows with invalid values.
- Final dataset: 296 samples.

## 🛠️ Project Workflow

### 1. Data Cleaning
- Checked for duplicate records.
- Identified invalid values.
- Removed inconsistent observations.
- Corrected target label encoding.

### 2. Exploratory Data Analysis (EDA)
- Analyzed target class distribution.
- Explored numerical feature distributions.
- Examined categorical features.
- Investigated relationships between features and target.
- Generated a correlation heatmap.

### 3. Data Preprocessing
- Applied One-Hot Encoding to categorical features.
- Used StandardScaler for feature scaling.
- Fitted the scaler only on training data to prevent data leakage.

### 4. Train / Validation / Test Split

Used stratified data splitting:

| Dataset | Samples | Percentage |
|---|---:|---:|
| Training | 177 | 60% |
| Validation | 59 | 20% |
| Testing | 60 | 20% |
| **Total** | **296** | **100%** |

- Random state: `42`
- Stratification was used to preserve class proportions.

### 5. Model Training & Hyperparameter Tuning
- Trained four classification algorithms.
- Selected KNN's K value using validation F1-score.
- Selected Decision Tree depth using validation F1-score.
- Compared models using validation metrics.

### 6. Model Evaluation
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix
- ROC Curve

The best model based on validation AUC was evaluated once on the untouched test set.

## 🤖 Models

Four classical Machine Learning classification algorithms were implemented:

| Model | Description | Configuration |
|---|---|---|
| Logistic Regression | Linear classification baseline | Default configuration |
| K-Nearest Neighbors (KNN) | Distance-based classification | K = 5 |
| Gaussian Naive Bayes | Probabilistic classification | GaussianNB |
| Decision Tree | Tree-based classification | Max Depth = 3 |

### Hyperparameter Selection

- **KNN:** K = 5 selected from odd values between 1 and 21 using validation F1-score.
- **Decision Tree:** Maximum depth = 3 selected from depths 1 to 10 using validation F1-score.

## 🏆 Results

### Validation Set Results

<text> </text>

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 0.881 | 0.885 | 0.852 | 0.868 | **0.957** |
| KNN (K=5) | **0.898** | 0.889 | **0.889** | **0.889** | 0.902 |
| Gaussian Naive Bayes | 0.847 | 0.821 | 0.852 | 0.836 | 0.899 |
| Decision Tree | 0.831 | 0.840 | 0.778 | 0.808 | 0.870 |

### Final Test Set Results

**Selected Model: Logistic Regression**

| Metric | Score |
|---|---:|
| Accuracy | 0.800 |
| Precision | 0.900 |
| Recall | 0.643 |
| F1-Score | 0.750 |
| ROC-AUC | 0.894 |

**Best Validation ROC-AUC:** Logistic Regression (0.957)

### Results Interpretation

- Logistic Regression achieved the highest validation ROC-AUC.
- KNN achieved the highest validation accuracy and F1-score.
- Logistic Regression achieved 90% precision on the test set.
- The test recall of 0.643 indicates that some positive heart disease cases were missed.

In medical applications, recall is particularly important because false negatives can have serious consequences.

## 💡 Key Takeaways

- Simple Machine Learning models can perform competitively on small tabular datasets.
- Logistic Regression achieved the best validation ROC-AUC.
- KNN achieved the best validation F1-score.
- Proper preprocessing is essential for reliable model evaluation.
- Fitting preprocessing transformations only on training data helps prevent data leakage.
- Accuracy alone is not sufficient for evaluating medical classification models.
- Recall and ROC-AUC provide important additional insights.
- Model performance on validation data does not necessarily represent performance on unseen data.

## ⚠️ Limitations

- The dataset is relatively small, containing only 296 samples after cleaning.
- A single train/validation/test split was used instead of cross-validation.
- Validation and test metrics may vary because of the limited sample size.
- The difference between validation and test performance indicates potential generalization limitations.
- The current models require further evaluation on independent datasets.
- The decision threshold has not been optimized for higher recall.
- The project is intended for educational and research purposes only.

**Important Medical Disclaimer:**

This project is not a medical diagnostic tool and must not be used to make clinical decisions or replace professional medical evaluation.

## 🛠️ Technologies Used

- **Python** – Main programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical computations.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical visualization.
- **Scikit-learn** – Machine Learning algorithms and evaluation.
- **Jupyter Notebook** – Interactive development environment.
- **Git & GitHub** – Version control and project hosting.

## ⚙️ Installation & Usage

### Prerequisites

- Python 3.8 or higher.
- pip package manager.
- Jupyter Notebook.

### 1. Clone the Repository

```bash
git clone https://github.com/aghamohammadrafipardis-tech/heart-disease-classification.git
```

### 2. Navigate to the Project Directory

```bash
cd heart-disease-classification
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

## 📖 What I Learned

Through this project, I gained practical experience in:

- Understanding and exploring real-world medical datasets.
- Performing Exploratory Data Analysis (EDA).
- Handling duplicate and invalid records.
- Preparing numerical and categorical features.
- Applying One-Hot Encoding and StandardScaler.
- Understanding and preventing data leakage.
- Splitting datasets into training, validation, and test sets.
- Implementing classical Machine Learning algorithms.
- Performing hyperparameter selection.
- Evaluating classification models using multiple metrics.
- Interpreting confusion matrices and ROC curves.
- Understanding the importance of recall in medical classification problems.

## 🚀 Future Improvements

- Apply Stratified K-Fold Cross-Validation.
- Optimize classification thresholds to improve recall.
- Experiment with Random Forest, Support Vector Machines, and Gradient Boosting.
- Implement feature importance analysis.
- Explore SHAP for model interpretability.
- Evaluate models on larger and independent medical datasets.
- Perform more extensive hyperparameter optimization.
- Investigate methods for handling class imbalance.
- Explore Deep Learning approaches for medical prediction tasks.

## 📁 Project Structure

```text
heart-disease-classification/
│
├── heart.csv
│
├── heart_disease.ipynb
│
├── requirements.txt
│
└── README.md
```

**Files Description:**

- `heart.csv`: Original heart disease dataset.
- `heart_disease.ipynb`: Complete data analysis, preprocessing, model training, and evaluation workflow.
- `requirements.txt`: Required Python libraries.
- `README.md`: Project documentation.

## ▶️ How to Run

After installing the dependencies, launch Jupyter Notebook:

```bash
jupyter notebook heart_disease.ipynb
```

Alternatively, use JupyterLab:

```bash
jupyter lab
```

Open `heart_disease.ipynb` and run the notebook cells sequentially to reproduce the analysis and results.

## 👩‍💻 Author

**Pardis Aghamohammadrafipardis**

---

⭐ If you found this project interesting, consider giving it a star!

---

<p align="center">⭐ If you found this project useful, consider giving it a star!</p>
