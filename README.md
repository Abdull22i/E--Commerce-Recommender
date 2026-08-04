# E-Commerce Recommender System

# Machine Learning Project | Customer Purchase Prediction

# About the Project

This project explores how machine learning can be used to understand and predict customer purchase behaviour in an e-commerce setting. The goal was to build a model that can identify customers who are more likely to make a purchase and to understand which customer behaviours contribute most to that decision.

# Project Workflow

Data Preparation → Feature & Target Selection → Preprocessing → Train/Test Split → Model Training → Evaluation → Model Comparison → Feature Analysis → Final Model

# What I Did
I prepared the customer data, selected the relevant features and target variable, handled the required preprocessing, split the data into training and testing sets, and trained two classification models. I then compared their performance using several evaluation metrics before selecting the final model. 

# Models Compared

• Logistic Regression
• Random Forest Classifier

# Results

Model	Accuracy	ROC-AUC	Average Precision
Logistic Regression	97.78%	99.67%	99.96%
Random Forest	96.66%	99.64%	99.95%
Logistic Regression was selected as the final model because it delivered the stronger overall performance and produced fewer false positives in the evaluation.

# What the Model Found

The feature analysis showed that customer engagement and previous shopping behaviour were particularly useful in explaining purchase decisions. The most influential features included:
•	Product Rating
•	Previous Purchases
•	Added to Cart
•	Time Spent
•	Added to Wishlist
Location, state, and delivery-region variables had relatively less influence on the prediction.
Tools Used
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, and Jupyter Notebook.

# Conclusion

This project gave me practical experience applying supervised machine learning to a real-world e-commerce problem. The results show that customer engagement activities such as previous purchases, cart activity, wishlist activity, time spent, and product ratings can provide useful signals for predicting purchase behaviour.
Author

# Abdulwahab Idris
# Data Analyst | Machine Learning Enthusiast | Master’s Degree in Data Science: In Progress



