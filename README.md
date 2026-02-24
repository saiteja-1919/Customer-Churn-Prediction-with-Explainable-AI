# Customer Churn Prediction with Explainable AI

This project builds an end-to-end Machine Learning pipeline to predict customer churn and explain model decisions using SHAP (SHapley Additive Explanations).

The goal is not just prediction accuracy, but interpretability — understanding why a customer is predicted to churn.

---

## 🚀 Features

- Data preprocessing pipeline
- Feature engineering
- Logistic Regression & Random Forest models
- Model comparison
- SHAP-based model explainability
- Confusion matrix visualization
- Feature importance ranking
- Modular project structure

---

## 🧠 Problem Statement

Customer churn significantly impacts business revenue.  
This project predicts whether a customer will churn based on behavioral and demographic features.

Target:
- 1 → Churn
- 0 → Not Churn

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- SHAP
- Matplotlib
- Seaborn

---

## 📊 Model Pipeline

1. Data Loading
2. Missing Value Handling
3. Encoding Categorical Variables
4. Train-Test Split
5. Model Training
6. Evaluation (Accuracy, F1-score)
7. SHAP Explainability

---

## 📈 Results

- Random Forest achieved strong classification performance.
- SHAP analysis revealed top churn-driving features.
- Feature impact visualizations help business decision-making.

---

## 📂 Project Structure

customer-churn-prediction/
│
├── data/
│   └── churn.csv
│
├── src/
│   ├── preprocessing.py
│   ├── train.py
│   ├── explain.py
│
├── models/
│   └── churn_model.pkl
│
├── requirements.txt
└── README.md

---

## ▶️ How to Run

Install dependencies:

```
pip install -r requirements.txt
```

Train model:

```
python src/train.py
```

Run SHAP explainability:

```
python src/explain.py
```

---

## 🔮 Future Improvements

- Add cross-validation
- Hyperparameter tuning
- Deploy using Streamlit
- Add API endpoint
- Integrate real-time scoring

---

## 🎯 Why This Project Stands Out

- Combines prediction + interpretability
- Business-relevant use case
- Production-ready structure
- Modular and scalable design
