🧬 Machine Learning on Clinical & Biomarker Data

An end-to-end machine learning and explainable AI (XAI) pipeline built to classify malignant vs. benign clinical samples and identify key predictive cellular biomarkers.

📌 Project Overview

In clinical diagnostics, predictive accuracy must be paired with biological interpretability. This project preprocesses clinical/cellular biomarker features, trains classification models, and applies SHAP (SHapley Additive exPlanations) to explain how specific biomarker levels influence malignancy risk.

🛠️ Tech Stack

• Language: Python 3
• Libraries: scikit-learn, pandas, numpy, shap, matplotlib, seaborn
• Environment: Google Colab

📊 Key Results

• Model: Random Forest Classifier (with StandardScaler & stratified 80/20 train-test split)
• Accuracy: 96%
• Malignant Sensitivity (Recall): 0.93
• Top Predictive Biomarkers: worst area, worst concave points, and worst radius

🚀 How to Run

1. Download Clinical_Biomarker_ML.ipynb from this repository.
2. Open it in Google Colab or Jupyter Notebook.
3. Run all cells sequentially to reproduce the model metrics, confusion matrix, and SHAP plots.
