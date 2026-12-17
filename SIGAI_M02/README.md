SIGAI_M02 - Hospital Stay and Readmission Prediction
====================================================

Supervised learning project for ACM SIGAI ML Tasks (Season 2 Task 2) using the Diabetes 130-US Hospitals (1999-2008) dataset (diabetic_data.csv) with only Linear Regression and Logistic Regression.

Approach
--------
* Targets & Features:
  - Regression (time_in_hospital): Predicts hospital stay duration (1-14 days) using the 7 numeric features (num_lab_procedures, num_procedures, num_medications, number_outpatient, number_emergency, number_inpatient, number_diagnoses).
  - Classification (readmitted_early): Predicts early readmission (readmitted == "<30", 11.16% positive, since diabetic_data.csv records <30, >30, and NO) using those 7 features plus time_in_hospital. No data cleaning or encoding is required.

* Linear Regression Results: Beat the mean baseline (Test RMSE = 2.9504, R^2 = -0.0001) with Test MAE = 1.9251, MSE = 6.3637, RMSE = 2.5226, R^2 = 0.2689 (matching Train RMSE = 2.5608, R^2 = 0.2683), including fitted-equation interpretation, residual diagnostics, and a 5-row hand MSE verification (19.1969).

* Logistic Regression Results: Uses a stratified 60%/20%/20% Train / Validation / Test split (RANDOM_STATE = 42) so the decision threshold (0.12) is selected strictly on the validation set. On the held-out test set at threshold 0.12, it achieved Accuracy = 0.7380, Precision = 0.1868, Recall = 0.4020, F1 = 0.2551, ROC-AUC = 0.6359, with odds-ratio interpretations and a single-patient hand probability check (0.1261).

Setup Instructions
------------------
1. Clone this repository and open the project folder.
2. Install the required Python libraries:
   pip install -r requirements.txt
3. Download diabetic_data.csv from the UCI Diabetes 130-US Hospitals Dataset and place it in the same folder as the notebook.

How to Run
----------
1. Launch Jupyter Notebook in the project directory:
   jupyter notebook
2. Open SIGAI_M02_Hospital_Stay_and_Readmission.ipynb.
3. Select Kernel -> Restart & Run All to execute every cell cleanly from top to bottom.

Repository Contents
-------------------
* SIGAI_M02_Hospital_Stay_and_Readmission.ipynb - Complete solution with code, visible outputs, plots, hand verifications, and written answers to Q1-Q4.
* README.md - Project overview, setup, and run instructions.
* requirements.txt - Python dependencies required to run the notebook.
