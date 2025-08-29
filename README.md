Disease Prediction Toolkit: Building and Evaluating ML Models
Project Description
This project develops a Disease Prediction Toolkit by training and evaluating machine learning models (Logistic Regression, Decision Tree, Random Forest) to predict heart disease using the Heart Disease UCI dataset. It covers data preprocessing, model training, evaluation with key metrics, and visualization of results, aiming to showcase essential skills for healthcare AI/ML roles.

Table of Contents
Project Description

Dataset

Features and Target Variable

Installation

Usage

Models Used

Evaluation Metrics

Visualizations

Results

Contributing

License

Contact

Dataset
The project utilizes the Heart Disease UCI Dataset from Kaggle (link to Kaggle dataset). This dataset contains medical records relevant to heart disease prediction. The raw data is stored in the data/ directory.

Features and Target Variable
Features (X): Includes attributes like age, sex, chest pain type (cp), resting blood pressure (trestbps), cholesterol (chol), fasting blood sugar (fbs), resting electrocardiographic results (restecg), maximum heart rate achieved (thalch), exercise induced angina (exang), oldpeak, slope, number of major vessels colored by fluoroscopy (ca), and thal.

Target Variable (y): num - Represents the presence of heart disease (0 = no disease, 1 = disease).

Installation
To run this project locally, ensure you have Python 3.x installed. Then, install the necessary libraries:

pip install pandas numpy scikit-learn matplotlib seaborn

Usage
Clone the repository:

git clone https://github.com/Felix-wainaina/Disease-Prediction-Toolkit.git
cd Disease-Prediction-Toolkit

Dataset: The heart_disease_uci.csv dataset is located in the data/ directory.

Open and run the Jupyter Notebook:

jupyter notebook notebooks/Disease_Prediction.ipynb

Follow the steps in the notebook to preprocess data, train models, and evaluate their performance.

Models Used
Logistic Regression: A linear model for binary classification, known for its interpretability.

Decision Tree Classifier: A non-linear model that partitions the data based on feature values, useful for understanding feature importance.

Random Forest Classifier: An ensemble method using multiple decision trees to improve prediction accuracy and control overfitting, generally robust and high-performing.

Evaluation Metrics
The models are evaluated using the following metrics to provide a comprehensive understanding of their performance:

Accuracy: The proportion of correctly classified instances (
fracTP+TNTP+TN+FP+FN).

Precision: The ratio of true positive predictions to the total positive predictions (
fracTPTP+FP), indicating the model's ability to avoid false positives.

Recall (Sensitivity): The ratio of true positive predictions to the total actual positives (
fracTPTP+FN), indicating the model's ability to find all positive samples.

F1-Score: The harmonic mean of precision and recall (2
times
fractextPrecisiontimestextRecalltextPrecision+textRecall), a balanced metric.

ROC-AUC: The Area Under the Receiver Operating Characteristic curve, which measures the model's ability to distinguish between classes across all possible classification thresholds.

Visualizations
The project includes key visualizations to understand model behavior:

Confusion Matrices: To show the performance of each classification model in terms of true positives, true negatives, false positives, and false negatives.

ROC Curves: To illustrate the diagnostic ability of the binary classifiers as their discrimination threshold is varied, comparing the true positive rate against the false positive rate.

Results
Based on the evaluation metrics on the test set:

Logistic Regression:

Accuracy: 0.7935

Precision: 0.8737

Recall: 0.7615

F1-Score: 0.8137

ROC-AUC: 0.8908

Decision Tree:

Accuracy: 0.7989

Precision: 0.8333

Recall: 0.8257

F1-Score: 0.8295

ROC-AUC: 0.7928

Random Forest:

Accuracy: 0.7989

Precision: 0.8750

Recall: 0.7706

F1-Score: 0.8195

ROC-AUC: 0.9054

The Random Forest Classifier demonstrated the highest ROC-AUC score (0.9054) and a strong balance of precision and recall, suggesting it is the best-performing model for this heart disease prediction task among the evaluated models.

Contributing
Feel free to fork this repository, submit pull requests, or open issues if you have suggestions or improvements.

License
This project is open-sourced under the MIT License.

Contact
+254758599391
nduatifelixwain@gmail.com
Felix Wainaina Nduati - Felix-wainaina
