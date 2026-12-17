SIGAI_M03 - Steel Defect Classification
=======================================

This project classifies steel plate defects into 7 types (Pastry, Z_Scratch, K_Scatch, Stains, Dirtiness, Bumps, and Other_Faults) using Decision Tree and Random Forest models on the UCI Steel Plates Faults dataset.

Approach
--------
1. Data Preparation: Loaded 1,941 rows and 27 numeric features from Faults.NNA and Faults27x7_var. Checked for missing values and duplicates (none found), combined the 7 binary target columns into one Defect column, and split the data into 60% train, 20% validation, and 20% test (RANDOM_STATE = 42).

2. Exploration: Made 5 plots on the training set to inspect class imbalance and see how features like defect area, plate thickness, and conveyer length vary across defects.

3. Modeling: Trained both a Decision Tree and a Random Forest, tested different settings on the validation set, and checked which features mattered most (LogOfAreas, Length_of_Conveyer, and Pixels_Areas).

4. Result: Random Forest (n_estimators = 200, class_weight="balanced") performed better than the Decision Tree, especially on rarer defects like Dirtiness and Stains. On the test set, it achieved 76.6% accuracy and 0.789 Macro F1.

Setup
-----
1. Install the required Python libraries:
   pip install -r requirements.txt
2. Download Faults.NNA and Faults27x7_var from the UCI Steel Plates Faults Dataset and put both files in the same folder as the notebook.

How to Run
----------
1. Open Jupyter Notebook in this folder:
   jupyter notebook
2. Open SIGAI_M03_Steel_Defect_Classification.ipynb.
3. Click Kernel -> Restart & Run All to run everything from top to bottom.

Files Included
--------------
* SIGAI_M03_Steel_Defect_Classification.ipynb - Notebook with code, plots, outputs, and written answers to Q1, Q2, and Q3.
* README.md - Project overview and instructions.
* requirements.txt - Required Python packages.
