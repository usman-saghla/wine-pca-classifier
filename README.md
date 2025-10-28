# Principal Component Analysis (PCA)

This repository contains a Jupyter Notebook that demonstrates Principal Component Analysis (PCA) on the UCI Wine dataset and trains a logistic regression classifier on the reduced feature space.

## Contents

- `principal_component_analysis.ipynb` — the main notebook implementing data loading, preprocessing, PCA (2 components), logistic regression training, evaluation, and visualizations (matplotlib & Plotly).
- `Wine.csv` — the dataset (UCI Wine dataset).

## Overview

The notebook follows a standard supervised learning pipeline:

1. Load the Wine dataset (features X, target y).
2. Split into training and test sets (80/20).
3. Feature scale using StandardScaler.
4. Apply PCA to reduce dimensionality to 2 principal components.
5. Train a Logistic Regression classifier on the transformed training set.
6. Evaluate on the test set using a confusion matrix and accuracy score.
7. Visualize the training and test results in 2D (PC1 vs PC2) using matplotlib and Plotly.

This implementation is educational and intended to show how PCA can be used to visualize and speed up downstream learning.

## Dataset

The notebook uses the Wine dataset (originally from the UCI Machine Learning Repository). The dataset file `Wine.csv` is included in this repository. If you need the original source, see:

- UCI Wine dataset: https://archive.ics.uci.edu/ml/datasets/wine

## Requirements

Recommended minimal environment for running the notebook:

- Python 3.8+ (3.10/3.11 recommended)
- jupyter or JupyterLab
- numpy
- pandas
- scikit-learn
- matplotlib
- seaborn
- plotly

A `requirements.txt` is included with common packages used in the notebook.

## Installation (Windows PowerShell)

1. Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```powershell
pip install -r requirements.txt
```

3. Launch Jupyter Notebook (or open the notebook in VS Code):

```powershell
jupyter notebook principal_component_analysis.ipynb
```

Then execute the notebook cells in order.

## How to run (quick)

- Open `principal_component_analysis.ipynb` in Jupyter or VS Code and run all cells.
- The notebook will print the confusion matrix and accuracy (if executed), and will show 2D PCA scatter plots for training and test sets.

## Notes and tips

- The notebook currently sets `PCA(n_components=2)` to visualize the data in 2D. Change `n_components` to tune the retained variance for other experiments.
- The logistic regression classifier is used for demonstration; you can swap it for other classifiers (SVM, RandomForest, etc.) to compare performance.
- If you plan to push this repository to GitHub, consider adding a short badge for Python version and a license file (e.g., MIT).

## Example (what to expect)

After running the notebook you will see:
- A confusion matrix printed for the test set.
- An accuracy score (numeric).
- Two scatter plots (training and test) showing class separation on the first two principal components.

Because the notebook in the repository may be unexecuted, numeric results are obtained by running the cells locally.

## Contributing

Small improvements (README tweaks, adding tests or a script version) are welcome. If you add code, please include a small test or a short description of the change.

## License

This repository does not include an explicit license file. If you want to publish it publicly, add a license (MIT, Apache-2.0, etc.).

---

If you'd like, I can also:
- Add a `requirements.txt` (I included one),
- Add a short `run.py` script to execute the notebook pipeline as a script, or
- Convert the notebook to a clean `.py` script and add minimal unit tests.