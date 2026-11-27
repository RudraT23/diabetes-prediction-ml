# Diabetes Prediction ML Studio

A supervised binary-classification project that predicts the diabetes outcome from eight diagnostic measurements. The complete, reproducible workflow and interactive demo are documented in [`notebook.ipynb`](notebook.ipynb).

## What is included

- Dataset schema, quality checks, and exploratory visualizations.
- A stratified train/test split before preprocessing, with zero-to-missing handling and median imputation fitted inside scikit-learn pipelines.
- Five-fold `StratifiedKFold` cross-validation and hyperparameter tuning on the training data only.
- A single final evaluation on the untouched holdout set.
- A five-tab Streamlit dashboard defined and launched from the notebook, with no permanent Python application file.

The notebook compares Logistic Regression, K-Nearest Neighbors, Decision Tree, Random Forest, Gradient Boosting, and Support Vector Machine. Logistic Regression was selected using training cross-validation (F1 **0.702**, ROC-AUC **0.849**).

## Recorded results

| Evaluation | Accuracy | F1 | ROC-AUC |
| --- | ---: | ---: | ---: |
| Training, 5-fold CV (selected model) | 0.778 | 0.702 | 0.849 |
| Untouched holdout set | 0.753 | 0.678 | 0.819 |

The holdout set is reserved for the final report and is not used to select or tune the model. Results are from the notebook's recorded run and may vary if the data or environment changes.

## Run the notebook

From the project directory in PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r Requirements.txt
jupyter notebook notebook.ipynb
```

In Jupyter, run the notebook cells from top to bottom. After the model artifacts are available and the notebook's launcher cell has run, start the dashboard from a new notebook cell:

```python
launch_streamlit_demo()
```

Open the local URL printed by the launcher. The app source is stored in the notebook and is written only to a temporary directory while Streamlit runs. Stop it from the notebook with:

```python
stop_streamlit_demo()
```

The dashboard includes patient assessment, dataset quality, EDA, preprocessing/model comparison, and holdout diagnostics.

## Model artifacts

The repository includes the fitted pipelines and supporting artifacts, including `best_diabetes_model.pkl`, the individual model `.pkl` files, and feature metadata. The dashboard loads the saved best pipeline; it does not retrain the model when launched.

## Disclaimer

This project is for educational purposes only. Its predictions are not a diagnosis and must not be used as a substitute for professional medical advice or clinical assessment.
