Task 4: Logistic Regression Binary Classification
Objective
Build a binary classification model using Logistic Regression to predict breast cancer diagnosis (malignant or benign).

Dataset
Breast Cancer Wisconsin Dataset — containing numeric features extracted from digitized images of breast masses.

Tools and Technologies Used
Python — programming language

Jupyter Notebook — development environment

Pandas — data manipulation

NumPy — numerical computations

Scikit-learn — machine learning library for modeling and evaluation

Matplotlib — visualization

Joblib — model and scaler serialization

Project Steps
Loaded and explored the dataset.

Split data into training and testing sets with stratified sampling.

Standardized features using StandardScaler for better model performance.

Trained Logistic Regression model (max_iter=1000).

Evaluated the model using:

Accuracy

Precision

Recall

F1-Score

Confusion Matrix

ROC Curve and ROC-AUC score

Performed threshold tuning to analyze how changing the classification threshold affects precision and recall.

Explained and plotted the sigmoid function, which maps linear model outputs to probabilities.

Saved the trained model and scaler for future use.

Images Saved
All visualizations are saved in the figures/ folder:

confusion_matrix.png — confusion matrix heatmap

roc_curve.png — ROC curve plot

threshold_tuning.png — precision and recall vs threshold plot

sigmoid_function.png — sigmoid function curve plot

How to Run
Open Task4_LogisticRegression.ipynb in Jupyter Notebook and run all cells sequentially. Ensure you have the required Python libraries installed.

Conclusion
The Logistic Regression model achieved strong predictive results on the Breast Cancer dataset. Threshold tuning provided insights on balancing precision and recall based on the classification threshold.