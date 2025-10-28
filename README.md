# Decision-Tree-Classifier-for-Bank-Marketing-Dataset
TASK#3
Decision Tree Classifier for Bank Marketing Dataset
This project demonstrates the use of a Decision Tree classifier to predict customer subscription to term deposits in a banking marketing dataset. The workflow showcases supervised learning, feature engineering, model evaluation, and interpretation of feature importance—all in Python.

Overview
Dataset: UCI Bank Marketing Dataset (bank-full.csv) containing customer information and marketing call outcomes.
Goal: Classify whether a customer subscribed to a term deposit based on historical data and relevant features.
Techniques: Data cleaning, label encoding, train-test splitting, model fitting, evaluation, and visualization.

Features
Robust pipeline for encoding categorical variables and prepping data for ML
Uses DecisionTreeClassifier from scikit-learn (with interpretable depth parameter)
Outputs classification accuracy and a detailed classification report (precision, recall, F1-score)
Ranks and visualizes top feature importances using Seaborn barplot

How to Run
Place bank-full.csv in your project directory (or adjust the file_path variable).

Install required libraries:

text
pip install pandas scikit-learn matplotlib seaborn
Execute the Python script:

text
python decision_tree_bank_marketing.py
View the output PNG image for feature importances (attached in the repo).

Example Output
The visualization of the top 10 feature importances is attached in this repository as output.png—open this image to see which features most influence predictions!

Dataset Source
UCI Machine Learning Repository - Bank Marketing Dataset

Credits
Project by Swarnim Bodkhe as an exploration and skill-building task for the SkillCraft Technology internship.

License
This project is MIT licensed.
Data is provided for educational and research purposes.




