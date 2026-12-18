readme_content = """
# Spam Message Detector

## Project Overview
This project uses Machine Learning to classify SMS messages
as Spam or Ham (Not Spam).

## Dataset
SMS Spam Collection Dataset.

Original messages: 5572

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Models
1. Multinomial Naive Bayes
2. Logistic Regression

## Project Steps
1. Dataset Loading
2. Data Cleaning
3. Text Preprocessing
4. Common Word Analysis
5. TF-IDF Vectorization
6. Model Training
7. Model Evaluation
8. Error Analysis
9. Prediction Function

## Evaluation
Models evaluated using:
- Accuracy
- Precision
- Recall
- F1-score

## Author
Swarupa Chavare

with open('/content/README.md', 'w') as f:
    f.write(readme_content)

print("README.md created successfully!")