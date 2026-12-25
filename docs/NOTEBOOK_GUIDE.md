# Notebook Guide

A practical map of the portfolio's notebooks and their data sources.

## Projects and recommended starting points

| Resource | Task | Dataset / location |
| --- | --- | --- |
| [Linear Regression](../09-projects/Linear-Regression.ipynb) | Regression and exploratory analysis | [Advertising.csv](../09-projects/Advertising.csv) |
| [Logistic Regression](../09-projects/Logistic-Regression.ipynb) | Binary classification | [diabetes.csv](../09-projects/diabetes.csv) |
| [Feature Engineering](../08-machine-learning-advanced/DS1_FeatureEngineeringMLE.ipynb) | Feature preparation | Inspect notebook input cells |
| [Preprocessing](../08-machine-learning-advanced/DS2_Preprocessing_pickle.ipynb) | Transformations and serialization | Inspect notebook input cells |
| [SVM](../08-machine-learning-advanced/DS3_SVM.ipynb) | Classification | [loan_approved.csv](../08-machine-learning-advanced/loan_approved.csv) |
| [Decision Tree](../08-machine-learning-advanced/DS4_DT_class.ipynb) | Tree-based classification | Inspect notebook input cells |
| [Random Forest](../08-machine-learning-advanced/DS6_RandomForest_Tree.ipynb) | Ensemble learning | [HR.csv](../08-machine-learning-advanced/HR.csv) |
| [K-Means](../08-machine-learning-advanced/k%20-%20means%20clustering.ipynb) | Unsupervised clustering | Inspect notebook input cells |
| [SQL Solutions](../04-sql/Assignments/Assignment-Solutions.sql) | Query exercises | [CSV examples](../04-sql/CSV/) |
| [MLlib Regression](../05-big-data-pyspark/Notes/New_ML_Model_Regression_using_MLlib.ipynb) | Spark regression | [Big Data data and notes](../05-big-data-pyspark/Notes/) |

## Reproducing a notebook

1. Read Markdown cells, imports, and file-loading lines first.
2. Create a clean environment and install [common dependencies](../requirements.txt).
3. If a CSV cannot be found, confirm the notebook's working directory; most examples use paths relative to the directory where the notebook runs.
4. Restart the kernel and execute cells in order. Any cached outputs are not independent proof of reproducibility.
5. For a meaningful portfolio experiment, record the objective, feature/target split, preprocessing, test strategy, metrics and conclusions.

### Special tooling

- **PySpark** notebooks need a compatible Java/Python/Spark setup.
- **Power BI** reports require Power BI Desktop.
- **SQL** scripts may need an existing MySQL schema or tables.
- **Pickle** artifacts can be version-sensitive and unsafe when loaded from untrusted sources.

The notebooks are retained as learning records; individual exercises are not guaranteed to run unchanged across operating systems or library versions.
