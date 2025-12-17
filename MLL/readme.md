Name : Raysingwakade Yash Devendra 
Roll no : 25201314

Introduction :

This project contains three Machine Learning practical experiments implemented using Python and scikit-learn.  
Each experiment focuses on a different learning approach: classification, regression, and decision boundary analysis.  
The experiments are designed according to practical examination requirements and use standard benchmark datasets.

--------------------------------------------------

Experiment 1: KNN Classification (Easy)

Aim  : To implement a K-Nearest Neighbors (KNN) classifier and evaluate its performance using the F1-score.

Dataset :
Dataset Name: data.csv (Breast Cancer Dataset)  
The dataset contains diagnostic measurements related to breast cancer.  
The target variable is diagnosis, indicating benign or malignant tumors.  
Columns id and Unnamed: 32 are removed as they do not contribute to prediction.  
The target labels are encoded into numerical form.

Algorithm Description  
K-Nearest Neighbors is a supervised learning algorithm that classifies a data point based on the majority class of its nearest neighbors.  
A baseline value of K = 5 is used in this experiment.

Methodology  
1. Load and preprocess the dataset  
2. Split the data into training and testing sets  
3. Train the KNN classifier  
4. Predict test labels  
5. Evaluate the model using F1-score

Evaluation Metric  
F1-score is used as it balances precision and recall, which is important for medical classification problems.

Conclusion  
The KNN classifier provides effective baseline performance and demonstrates reliable classification capability.

--------------------------------------------------

Experiment 2: Linear Regression Feature Comparison (Moderate)

Aim  : To compare Linear Regression models using a single feature versus multiple features and analyze the change in prediction error.

Dataset:  
Dataset Name: Advertising.csv  
The dataset contains advertising budgets for different media platforms.  
The target variable is Sales.  
Input features include TV, Radio, and Newspaper advertising budgets.  
Any unnecessary index column is removed during preprocessing.

Algorithm Description :
Linear Regression is a supervised learning algorithm used to predict continuous values by modeling a linear relationship between features and the target variable.

Methodology :
Two models are implemented:
1. Linear Regression using TV advertising budget only  
2. Linear Regression using TV, Radio, and Newspaper together  

For both models:
- The dataset is split into training and testing sets  
- Predictions are generated on the test data  

Evaluation Metric :
Mean Absolute Error (MAE) is used to evaluate prediction performance.

Result :
The MAE obtained using multiple features is lower than the MAE obtained using TV alone.  
The MAE change clearly indicates improvement in prediction accuracy.

Conclusion : 
Including additional relevant features improves the predictive performance of the Linear Regression model.

--------------------------------------------------

Experiment 3: Decision Boundary Analysis (Hard)

Aim  : To analyze and compare decision boundaries produced by Logistic Regression and Linear Support Vector Machine using two selected features.

Dataset : 
Dataset Name: Iris.csv  
The dataset contains measurements of iris flowers belonging to three classes:
- Iris-setosa  
- Iris-versicolor  
- Iris-virginica  

The Id column is removed.  
The target variable Species is label-encoded.  
Selected features for visualization:
- PetalLengthCm  
- PetalWidthCm  

Algorithm Description  
Logistic Regression (Multinomial) handles multi-class classification directly and provides probabilistic outputs.  
Linear SVM uses the one-vs-rest strategy and focuses on maximizing the margin between classes.

Methodology  
1. Load and preprocess the dataset  
2. Select two features for 2D visualization  
3. Train Logistic Regression (multinomial)  
4. Train Linear SVM (one-vs-rest)  
5. Plot decision boundaries using a mesh grid  
6. Evaluate models using accuracy and confusion matrices  

Outputs  
- Data distribution plot  
- Decision boundary plots for both models  
- Accuracy scores  
- Confusion matrices  

Conclusion  
Logistic Regression produces smooth probabilistic decision regions, while Linear SVM produces sharper margin-based boundaries.  
Both models perform effectively for multi-class classification.

--------------------------------------------------

Overall Conclusion  
This project demonstrates the implementation of key Machine Learning techniques including classification, regression, and decision boundary analysis.  
The experiments highlight the importance of feature selection, evaluation metrics, and visualization in understanding model behavior.  
All implementations follow standard Machine Learning practices suitable for academic and practical examination purposes.
