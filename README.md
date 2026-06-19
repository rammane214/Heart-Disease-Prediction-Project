# Heart Disease Prediction Project

This project explores a heart disease dataset and builds machine learning models to predict whether a patient has heart disease based on clinical attributes.

## Files

- `heart-disease.csv` — dataset containing patient health metrics and a `target` label for heart disease.
- `p1_Heart_Disease.ipynb` — Jupyter notebook with exploratory data analysis, visualization, and machine learning modeling.

## Goal

Predict whether a patient has heart disease using clinical features such as age, sex, chest pain type, resting blood pressure, cholesterol, and maximum heart rate.

## Approach

1. Load and inspect the dataset
2. Perform exploratory data analysis (EDA)
3. Visualize feature relationships and class distribution
4. Train and evaluate classification models
5. Compare model performance using metrics like accuracy, precision, recall, and ROC curves

## How to Run

1. Open `p1_Heart_Disease.ipynb` in Jupyter Notebook or JupyterLab.
2. Ensure the notebook has access to `heart-disease.csv` in the same folder.
3. Run the notebook cells sequentially to reproduce the analysis.

## Dependencies

Install the required Python packages before running the notebook:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

## Notes

- The notebook uses `pandas`, `matplotlib`, `seaborn`, and `scikit-learn`.
- The target variable is `target`, where values indicate the presence or absence of heart disease.
