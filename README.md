# Data Science Tool Mastery Project

A portfolio-oriented practical project demonstrating core Data Science tools with a supervised classification workflow.

## Dataset
Scikit-learn Wine dataset (built-in). The CSV is included in this repository so the notebook can run without downloading data at runtime.

## Project files
- `Data_Science_Tool_Mastery.ipynb` – practical exercises and analysis
- `tool_mastery_practice_dataset.csv` – dataset used by the notebook
- `requirements.txt` – dependencies

## Tools covered
Python, Jupyter Notebook, NumPy, Pandas, Matplotlib, Seaborn and Scikit-learn.

## Setup
```bash
python -m venv .venv
```
Activate the environment:
```bash
# Windows
.venv\\Scripts\\activate
# macOS/Linux
source .venv/bin/activate
```
Install packages and launch Jupyter:
```bash
pip install -r requirements.txt
jupyter notebook
```
Open `Data_Science_Tool_Mastery.ipynb` and run all cells.

## Exercises
1. Import and inspect libraries.
2. Load and inspect a tabular dataset.
3. Use Pandas for selection, filtering, sorting, grouping and aggregation.
4. Use NumPy arrays and numerical summaries.
5. Create visualizations with Matplotlib and Seaborn.
6. Split data, scale features, train Logistic Regression and Random Forest models.
7. Evaluate with accuracy, classification report, confusion matrix and cross-validation.
8. Inspect feature importance and record findings.

## Reproducibility
A fixed random seed is used for the train/test split and Random Forest. Run the notebook from top to bottom in the same folder as the CSV.
