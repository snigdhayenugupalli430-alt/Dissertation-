Reliable and Explainable Diabetes Hospital Readmission Prediction

 Project Overview
This project compares traditional machine learning with a tabular foundation model for predicting 30-day hospital readmission among patients with diabetes. The comparison considers predictive performance, probability reliability, explainability and computational requirements.
The four models are Logistic Regression, Random Forest, XGBoost and TabPFN v2.
 Repository Contents

File	              Purpose 
Project            notebook	Complete implementation and experimental outputs. 
README.md 	       Project overview and software requirements. 
Execution_Guide.md instructions	Step-by-step installation and notebook execution 

 
 Dataset
The project uses two CSV files:
readmission.csv — hospital encounter records and readmission 
mapping.csv — descriptions of coded hospital information.
The original dataset contains 101,766 encounters and 50 columns. After eligibility filtering and patient selection, 69,990 unique patients remain. The experiments use 10,000 development patients, 2,500 independent test patients and 46 predictors.
Use the original authorised dataset files. Dataset redistribution must comply with the applicable licence and research ethics conditions.
Software and Hardware Requirements
Google Colab with a CUDA-enabled GPU (the recorded run used an NVIDIA Tesla T4 with 14.56 GiB of GPU memory).
Python 3.13 (recorded environment).
 Internet access for package installation and pretrained model weights.
 Sufficient runtime storage for generated models and experimental results.

Package 	Installation specification in the notebook 
 TabPFN 	       2.0.9 
 scikit-learn 	 1.6.1 
 NumPy 	        >=1.26, <2.3 
 pandas 	      >=2.2, <3 
 SHAP 	        0.48.0 
 XGBoost 	      >=2, <4 

PyTorch, joblib, Matplotlib and Python are also required. The notebook checks the installed packages and CUDA availability. The saved run reports NumPy 2.4.6, which differs from the installation specification; check compatibility before execution.
 Running the Project
1. Download the project code file from GitHub and open it in Google Colab.
2. Enable a GPU runtime.
3. Run the package installation and environment verification cells.
4. Upload `readmission.csv` and `IDs_mapping.csv` when prompted.
5. Run the remaining notebook cells in order.
Stage.	     Activity 
	
1	        Dataset auditing, eligibility filtering and patient selection. 
2	      Stratified sampling and computational feasibility assessment. 
3	        Model-specific preprocessing and classifier configuration. 
4	       Three-fold stratified cross-validation and threshold selection. 
5	       Independent testing and probability calibration assessment. 
6	        Global and local SHAP explanations. 
7 	         Final comparative evaluation. 

Testing and Outputs
The notebook verifies patient uniqueness, separation between development and test datasets, and prediction validity. The models are evaluated using accuracy, precision, recall, F1-score, ROC-AUC, average precision, Brier score and expected calibration error (ECE).
The project was initially implemented over eight weeks and subsequently integrated into a single notebook containing the complete implementation, experimental results, visualisations and model comparisons.
The SHAP analysis provides 400 explanations for 100 matching test patients across the four models. Intermediate results are saved to support the continuation of interrupted calculations, provided the saved files remain available.

 Limitations
 Results are based on a single historical healthcare dataset.
 TabPFN v2 uses one ensemble member and requires GPU resources.
 SHAP analysis uses 100 explanation patients and five background patients and is exploratory.
 Probability calibration is assessed without recalibration.
 The models are intended for research evaluation, not clinical deployment
