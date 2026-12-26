# PRODIGY_ML_04 – Hand Gesture Recognition

## Project Overview
This project uses a Support Vector Machine (SVM) classifier to distinguish between two hand-gesture classes: No Pointing and Pointing.

## Dataset
- Dataset: pointing.csv
- Valid samples: 13,570
- Input features: 21 numerical features
- Classes: 0 (No Pointing), 1 (Pointing)

## Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Joblib

## Methodology
1. Data cleaning
2. Feature and label separation
3. Stratified 80:20 train-test split
4. RBF-kernel SVM training
5. Model evaluation using accuracy, classification report, and confusion matrix

## Results
- Test samples: 2,714
- Accuracy: 98.12%
- Correct predictions: 2,663
- Incorrect predictions: 51

Note: This result is based on a random stratified split of the supplied samples. It may not represent performance on entirely new people or recording sessions.

## Files
- PRODIGY_ML_04_Hand_Gesture_Recognition.ipynb
- PRODIGY_ML_04_SVM_Model.pkl
- Hand_Gesture_Evaluation_Results.csv

## Internship
Machine Learning Internship – Prodigy InfoTech
