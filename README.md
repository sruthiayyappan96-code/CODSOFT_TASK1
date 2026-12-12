# 🎬 CODSOFT Task 1: Movie Genre Classification

Machine learning project completed as part of my **CODSOFT Machine Learning Internship**.

## 🎯 Objective
Build a model that predicts the **genre of a movie** from its plot description (text).

## 📊 Dataset
- IMDb Genre Classification dataset (Kaggle)
- Input: movie title and plot description
- Target: movie genre (drama, comedy, documentary, horror, thriller, etc.)
- Dataset link: `<paste your Kaggle dataset link here>`

## 🧠 Approach
1. Load the data and check for missing values
2. Clean the text (lowercase, remove punctuation and stop words)
3. Convert text to numbers with **TF-IDF**
4. Split into training and test sets
5. Train and compare three models
6. Evaluate with accuracy, precision, recall and F1-score
7. Predict the genre of new plot descriptions

## 🤖 Models Used
| Model | Accuracy |
|---|---|
| Naive Bayes | `<your score>` |
| Logistic Regression | `<your score>` |
| Support Vector Machine (SVM) | `<your score>` |

## 🛠️ Tools & Libraries
Python · pandas · NumPy · scikit-learn · matplotlib · seaborn · Jupyter Notebook

## 📁 Files
```
CODSOFT_TASK1/
├── Movie Genre Classification.ipynb
└── README.md
```

## ▶️ How to Run
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook
```
Open `Movie Genre Classification.ipynb`, place the dataset in the same folder, and choose **Kernel → Restart & Run All**.

## 👤 Author
**Sruthi**
GitHub: [sruthiayyappan96-code](https://github.com/sruthiayyappan96-code)
