# Data Science & Machine Learning | DataMites Learning Portfolio

**A hands-on learning portfolio covering Python, statistics, SQL, big data, business intelligence and machine learning.**

This repository documents my practical work while studying data science through DataMites. It brings together Jupyter notebooks, SQL exercises, example datasets, Power BI files and machine-learning experiments. My focus is on **data exploration, preparation, statistical reasoning and model development**—with reproducible code and a clear learning trail.

> **Repository type:** Learning and practice portfolio, not a production-ready software package. Some files are course notes or exercises; individual notebooks may need their local datasets or additional dependencies to run.

## At a glance

- **Programming & data analysis:** Python, NumPy, pandas, Matplotlib and seaborn.
- **Statistics:** Descriptive statistics, distributions and foundational statistical analysis.
- **Machine learning:** Feature engineering, preprocessing, linear and logistic regression, SVM, decision trees, random forests and K-means.
- **Data tools:** MySQL, PySpark, Spark MLlib, Power BI and Git.

## Explore the repository

| Learning area | What's inside |
| --- | --- |
| [01 · Python](https://github.com/prajwal-purohit/Data-Science-DataMites/tree/docs/professional-repository-refresh/1.%20Python) | Python fundamentals, functions, classes and practice notebooks. |
| [02 · Statistics](https://github.com/prajwal-purohit/Data-Science-DataMites/tree/docs/professional-repository-refresh/2.%20Staticstics) | Statistical concepts, analysis notebooks and reference notes. |
| [03 · Git & GitHub](https://github.com/prajwal-purohit/Data-Science-DataMites/tree/docs/professional-repository-refresh/3.%20Git) | Version control commands, exercises and notes. |
| [04 · MySQL](https://github.com/prajwal-purohit/Data-Science-DataMites/tree/docs/professional-repository-refresh/4.%20MySQL) | SQL lessons, queries, assignments and sample datasets. |
| [05 · Big Data & PySpark](https://github.com/prajwal-purohit/Data-Science-DataMites/tree/docs/professional-repository-refresh/5.%20BigData%20Foundation) | Spark, RDDs and MLlib learning exercises. |
| [06 · Power BI](https://github.com/prajwal-purohit/Data-Science-DataMites/tree/docs/professional-repository-refresh/6.%20PowerBI) | Power BI reports and data-cleaning examples. |
| [07 · Machine Learning: Associate](https://github.com/prajwal-purohit/Data-Science-DataMites/tree/docs/professional-repository-refresh/7.%20Machine%20Learning%20Associate) | Introductory machine-learning notebooks and Titanic dataset. |
| [08 · Machine Learning: Expert](https://github.com/prajwal-purohit/Data-Science-DataMites/tree/docs/professional-repository-refresh/8.%20Machine%20Learning%20Expert) | Feature engineering, preprocessing, regression, classification, ensembles and clustering. |
| [09 · Practice projects](https://github.com/prajwal-purohit/Data-Science-DataMites/tree/docs/professional-repository-refresh/Projects) | Linear and logistic regression notebooks with accompanying datasets. |

**Start here if you're reviewing my work:**

1. [Regression practice](Projects/Linear-Regression.ipynb) — an applied linear-regression notebook.
2. [Classification practice](Projects/Logistic-Regression.ipynb) — a logistic-regression notebook.
3. [Feature engineering](8.%20Machine%20Learning%20Expert/DS1_FeatureEngineeringMLE.ipynb) — feature preparation and transformation exercises.
4. [Preprocessing](8.%20Machine%20Learning%20Expert/DS2_Preprocessing_pickle.ipynb) — preprocessing and serialization practice.
5. [Random forest](8.%20Machine%20Learning%20Expert/DS6_RandomForest_Tree.ipynb) — tree-based modeling exercises.
6. [SQL assignments](4.%20MySQL/Assignments/Assignment-Solutions.sql) — practice queries and solutions.
7. [PySpark / MLlib](5.%20BigData%20Foundation/Notes/New_ML_Model_Regression_using_MLlib.ipynb) — distributed ML exercises.

## Learning workflow

My notebooks generally follow a practical progression:

**Understand the problem → inspect data → clean and preprocess → explore patterns → select features → build and evaluate models → interpret results.**

These are learning artifacts, so the exact steps and level of completion differ by notebook. The linked notebooks demonstrate individual concepts, rather than claiming one uniform end-to-end pipeline for every exercise.

## Directory guide

```text
Data-Science-DataMites/
├── 1. Python/                       # Python notebooks and exercises
├── 2. Staticstics/                  # Statistics notebooks and reference material
├── 3. Git/                          # Git commands and learning notes
├── 4. MySQL/                        # SQL scripts, assignments and datasets
├── 5. BigData Foundation/           # PySpark and MLlib notebooks
├── 6. PowerBI/                      # Power BI reports and sample spreadsheets
├── 7. Machine Learning Associate/  # Foundational ML exercises
├── 8. Machine Learning Expert/     # Advanced ML practice notebooks
├── Projects/                        # Regression practice projects
├── docs/                            # Repository navigation and usage guidance
├── .gitignore
├── .gitattributes
└── README.md
```

> Existing course directories and file names are retained to avoid breaking notebook references. The historical `Staticstics` folder spelling is unchanged for that reason.

## Run the notebooks locally

**Requirements:** Python 3 and JupyterLab or Jupyter Notebook. Python packages vary by notebook; Power BI and SQL files require their respective applications.

```bash
git clone https://github.com/prajwal-purohit/Data-Science-DataMites.git
cd Data-Science-DataMites
python -m venv .venv
```

Activate the environment:

- **Windows (PowerShell):** `.venv\Scripts\Activate.ps1`
- **Windows (Command Prompt):** `.venv\Scripts\activate.bat`
- **macOS/Linux:** `source .venv/bin/activate`

Install the common Python dependencies:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open the notebook you're interested in and run cells in order. For notebooks that load CSV files using relative paths, set the notebook's working directory appropriately and confirm the referenced file is available. Some notebooks also require additional libraries not included in the baseline requirements.

## Notes on data and reproducibility

- Example datasets are distributed among the topic directories and `Projects/`.
- Some notebooks contain saved cell outputs or environment-specific paths. Results may vary across package versions.
- PDF learning material and Power BI reports are included as references. Please respect the rights and licenses of any third-party material before reusing or redistributing it.
- Notebooks and data are provided for learning purposes; model performance and production-readiness are not guaranteed.

See [the notebook and dataset guide](docs/NOTEBOOK_GUIDE.md) for navigation and working with the materials.

## About the author

**Prajwal Purohit**  
Data science and machine-learning learner building practical skills in exploratory data analysis, statistical methods, data preprocessing, predictive modeling, SQL and data visualization.

[GitHub profile](https://github.com/prajwal-purohit)

*DataMites is the learning-program context for these exercises. This is my personal repository and not an official DataMites project.*
