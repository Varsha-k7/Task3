# Task 3
# Model Validation & Hyperparameter Tuning

##  Overview
This project demonstrates how to improve machine learning models using:
- Model validation techniques
- Cross-validation
- Hyperparameter tuning (GridSearchCV)

---

##  Dataset
Housing price dataset used for regression analysis.

---

##  Models Used
- Linear Regression
- Decision Tree
- Random Forest

---

##  Key Concepts
- Overfitting vs Underfitting
- Bias-Variance Tradeoff
- Cross-Validation (K-Fold)
- Hyperparameter Tuning

---

##  Results
Model Comparison:
Model                   RMSE      R2 Score
0    Linear Regression  0.745581  0.575788
1     Ridge Regression  0.745557  0.575816
2  Tuned Decision Tree  0.645688  0.681845
---

##  Technologies
- Python
- Scikit-learn
- Pandas
- NumPy

---

##  Conclusion
Hyperparameter tuning and cross-validation significantly improved model performance and reduced overfitting.

---

##  How to Run
```bash
pip install -r requirements.txt
python src/train.py
