# Titanic Survival Prediction

## Overview
This project analyzes the Titanic dataset and builds a machine learning model to predict whether a passenger survived. It follows a complete beginner-friendly data science workflow: data loading, cleaning, visualization, feature engineering, model building, and evaluation.

## Objective
The objective of this project is to understand how data science techniques can be applied to a real-world classification problem using Python and common data science libraries.

## Dataset
The project uses the Titanic dataset, which contains passenger information such as:

- Survival status
- Passenger class
- Sex
- Age
- Fare
- Embarked location
- Number of siblings and spouses
- Number of parents and children
- Whether the passenger was alone

## Workflow
The notebook follows these main steps:

1. Load the dataset into a Pandas DataFrame.
2. Inspect the dataset shape, columns, and missing values.
3. Fill missing values in `age` and `embarked`.
4. Create a new feature called `FamilySize`.
5. Perform exploratory data analysis with multiple visualizations.
6. Prepare the data for machine learning by encoding categorical values.
7. Train a Logistic Regression model.
8. Evaluate the model using accuracy score and confusion matrix.

## Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Model and Results
The classification model used in this project is Logistic Regression.

Final saved notebook result:

- Accuracy: `0.7988826815642458`
- Confusion Matrix:

```text
[[90 15]
 [21 53]]
```

The model performs within the expected range for a beginner Titanic survival prediction project and demonstrates the full machine learning workflow clearly.

## Project Files
- `Data Science Project.ipynb` - main notebook containing analysis and model building
- `titanic.csv` - original dataset
- `cleaned dataset.csv` - cleaned and encoded dataset exported from the notebook
- `PROJECT_REPORT.md` - written submission report
- `PROJECT_REPORT.html` - formatted report suitable for printing or PDF export
- `SUBMISSION_CHECKLIST.md` - checklist of files prepared for submission
- `REDDIT_POST.md` - ready-to-use Reddit title and post text
- `requirements.txt` - Python dependencies
- `.gitignore` - common Git ignore rules for notebooks and Python projects
- `Screenshot (112).png` to `Screenshot (120).png` - visual outputs from the notebook

## How to Run
1. Install the required libraries from `requirements.txt`.
2. Open `Data Science Project.ipynb` in Jupyter Notebook or JupyterLab.
3. Run the notebook cells in order.
4. Review the visualizations, accuracy score, and confusion matrix.

## Submission Contents
This project folder contains the required submission materials described in the project brief:

- Dataset used for the project
- Python notebook with preprocessing, visualization, and model building
- Screenshots of graphs and confusion matrix
- Final written report

## Notes
- The notebook uses the full Titanic dataset with `891` rows.
- A `FamilySize` feature is engineered and included in the cleaned exported dataset.
- The saved outputs are already present in the notebook, which makes the project easier to review on GitHub.

## Author
Krish
