SIGAI_M01 - Machine Failure Prediction
======================================

Predictive maintenance classification project for ACM SIGAI ML Tasks (Season 2 Task 1) using the AI4I 2020 Predictive Maintenance Dataset (ai4i2020.csv).

Approach
--------
* Target & Feature Selection: Predicts binary Machine failure (1 = failed, 0 = did not fail) using 6 pre-failure features (Type, Air temperature [K], Process temperature [K], Rotational speed [rpm], Torque [Nm], and Tool wear [min]). Identifier columns (UDI, Product ID) and post-hoc failure flags (TWF, HDF, PWF, OSF, RNF) are dropped to prevent target leakage.

* Data Splitting & Leakage Prevention: Uses a stratified 60%/20%/20% Train / Validation / Test split (RANDOM_STATE = 42). All scaling (StandardScaler) and encoding (OneHotEncoder) are wrapped inside a Scikit-learn Pipeline so preprocessing is fit only on training data.

* Feature Engineering: Adds three physics-based features (Temperature difference, Power, and Overstrain), which improved validation Random Forest F1 from 0.5957 to 0.8062 and PR-AUC from 0.6539 to 0.8516.

* Modeling & Imbalance Handling: Compares Logistic Regression, Decision Tree, Random Forest, and KNN using class_weight="balanced" and 5-fold StratifiedKFold GridSearchCV optimizing PR-AUC (average_precision).

* Best Model & Test Results: Tuned Random Forest with a validation-selected decision threshold of 0.5107 achieved Accuracy = 0.9870, Precision = 0.8182, Recall = 0.7941, F1 = 0.8060, ROC-AUC = 0.9797, and PR-AUC = 0.8672 on the held-out test set.

Setup Instructions
------------------
1. Clone this repository and open the project folder.
2. Install the required Python libraries:
   pip install -r requirements.txt
3. Download the dataset (ai4i2020.csv) from the UCI AI4I 2020 Predictive Maintenance Dataset and place ai4i2020.csv in the same folder as the notebook.

How to Run
----------
1. Launch Jupyter Notebook or JupyterLab in the project directory:
   jupyter notebook
2. Open SIGAI_M01_Machine_Failure_Prediction.ipynb.
3. Select Kernel -> Restart & Run All to execute all cells cleanly from top to bottom.

Repository Contents
-------------------
* SIGAI_M01_Machine_Failure_Prediction.ipynb - Complete solution with code, visible outputs, plots, and written answers to Q1, Q2, and Q3.
* README.md - Project overview, setup, and run instructions.
* requirements.txt - Python dependencies required to run the notebook.
