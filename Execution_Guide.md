Execution Guide:
Download the project notebook from the GitHub repository.
Open the downloaded notebook in Google Colab.
Navigate to Runtime and Change runtime type and select T4 GPU or another suitable CUDA-enabled GPU.
Execute the initial cells to install the required libraries and verify GPU availability and package compatibility.
Upload the original dataset files, readmission.csv and IDs_mapping.csv, when prompted.
Execute all 29 code cells sequentially using Shift + Enter, ensuring each cell completes successfully before proceeding.
Allow sufficient computational time for TabPFN v2 and SHAP execution.
If SHAP execution is interrupted, resume from the saved checkpoints by rerunning Cell 26, provided the runtime files remain available.
Verify the generated experimental results, performance metrics, visualisations and SHAP explanations.
Download and preserve the generated output files before terminating the Colab runtime.

