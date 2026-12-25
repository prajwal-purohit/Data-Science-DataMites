# Notebook & Dataset Guide

This guide helps reviewers find the practical work without changing the original course folders.

## Featured practice

| Notebook / file | Focus | Nearby data |
| --- | --- | --- |
| [Linear Regression](../Projects/Linear-Regression.ipynb) | Regression analysis and modeling | [Advertising.csv](../Projects/Advertising.csv) |
| [Logistic Regression](../Projects/Logistic-Regression.ipynb) | Binary classification practice | [diabetes.csv](../Projects/diabetes.csv) |
| [Feature Engineering](../8.%20Machine%20Learning%20Expert/DS1_FeatureEngineeringMLE.ipynb) | Preparing model features | Check data references inside notebook |
| [Preprocessing & Pickle](../8.%20Machine%20Learning%20Expert/DS2_Preprocessing_pickle.ipynb) | Transformation and serialization | Check data references inside notebook |
| [SVM](../8.%20Machine%20Learning%20Expert/DS3_SVM.ipynb) | Support vector machines | [loan_approved.csv](../8.%20Machine%20Learning%20Expert/loan_approved.csv) |
| [Decision Tree](../8.%20Machine%20Learning%20Expert/DS4_DT_class.ipynb) | Tree-based classification | Check data references inside notebook |
| [Random Forest](../8.%20Machine%20Learning%20Expert/DS6_RandomForest_Tree.ipynb) | Ensemble classification | [HR.csv](../8.%20Machine%20Learning%20Expert/HR.csv) |
| [K-means](../8.%20Machine%20Learning%20Expert/k%20-%20means%20clustering.ipynb) | Unsupervised learning | Check data references inside notebook |
| [SQL assignments](../4.%20MySQL/Assignments/Assignment-Solutions.sql) | SQL query practice | [MySQL datasets](../4.%20MySQL/CSV) |
| [PySpark MLlib Regression](../5.%20BigData%20Foundation/Notes/New_ML_Model_Regression_using_MLlib.ipynb) | Distributed regression practice | [Big Data notes/data](../5.%20BigData%20Foundation/Notes) |

## Running an exercise

1. Choose one notebook and inspect its first import and data-loading cells.
2. Create an environment with Python and the required packages. Start with the root `requirements.txt` as a common baseline.
3. Verify that any referenced CSV or other input file exists. Adjust relative paths when needed.
4. Run cells from the beginning in a fresh kernel.
5. Treat notebook outputs as exploratory results; rerun and validate before citing numbers in a portfolio.

## Repository conventions

- Original course materials and directory names are preserved.
- New temporary files, checkpoint directories, local environments and generated artifacts should not be committed.
- If a notebook is improved, document the dataset, objective, preparation steps, evaluation metrics and key observations in Markdown cells.
- Do not commit credentials, private data or third-party materials without redistribution rights.
