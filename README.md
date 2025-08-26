🚖 Uber Ride Analysis 2024 – Machine Learning Project
📌 Project Overview

This project analyzes Uber ride bookings data from NCR (2024) to uncover insights about cancellations, payments, and ratings.
It also applies machine learning models to predict booking outcomes and compare their performance.

🎯 Goals:

Understand booking and cancellation patterns.

Could you identify the key factors that influence ride completion?

Compare baseline and tree-based machine learning models.

📊 Exploratory Data Analysis (EDA)

Cancellations: Customers (~19%) cancel more often than drivers (~7%).

Payments: UPI (~40%) is now the most used method, followed by Cash (~25%).

Ratings: Higher-rated drivers complete more rides.

🤖 Machine Learning Models
Model	Accuracy	Precision	Recall	F1 Score
Logistic Regression	0.849	0.805	0.849	0.817
Random Forest	0.987	0.987	0.987	0.987
XGBoost	0.991	0.992	0.991	0.991

✅ Tree-based models (Random Forest, XGBoost) outperformed Logistic Regression, especially for imbalanced classes.

🛠️ Tech Stack

Python (pandas, numpy, matplotlib, seaborn)

scikit-learn

XGBoost

📂 Project Workflow

-> Import and preprocess the dataset

-> Exploratory Data Analysis (EDA)

-> Data preparation: encoding + scaling

-> Train/Validation/Test split

-> Modeling: Logistic Regression, Random Forest, XGBoost

-> Model evaluation & comparison

Insights & Conclusion

📌 Dataset

👉 Dataset Link: https://www.kaggle.com/datasets/yashdevladdha/uber-ride-analytics-dashboard




UPI is the dominant payment method.

Tree-based ML models are the best choice for this kind of categorical-heavy dataset.
