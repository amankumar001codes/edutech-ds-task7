Task 7: Decision Tree – Titanic Dataset
Objective:-
Build a Decision Tree classifier to predict passenger survival on the Titanic using Scikit-learn.

Tools & Libraries:-
Python 3
Scikit-learn
Pandas
Matplotlib & Seaborn

Dataset:-
Titanic Dataset — 891 passengers, 12 features.

What I Did:-
Loaded and explored the Titanic dataset
Preprocessed data — handled missing values, encoded categorical columns (Sex, Embarked), dropped irrelevant columns
Split data into 80% train / 20% test
Trained a DecisionTreeClassifier with Gini Impurity and max_depth=4
Evaluated the model using accuracy and precision
Visualized the tree structure, confusion matrix, and feature importances

Results:- 
Metric      Score   
Accuracy    79.89%
Precision   83.93%
