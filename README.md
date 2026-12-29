# Data Science & Machine Learning — DataMites Learning Portfolio

**Hands-on Python, exploratory data analysis, statistics, SQL, PySpark, Power BI, and machine learning.**

This repository is my personal learning portfolio developed through practical coursework and independent exercises associated with **DataMites**. It brings together Jupyter notebooks, SQL scripts, datasets, Power BI files, and applied machine-learning exercises. I focus on understanding data, preparing features, implementing algorithms, and evaluating results—not merely listing technologies.

[Explore Machine Learning](08-machine-learning-advanced/) · [View Practice Projects](09-projects/) · [Explore SQL](04-sql/) · [Notebook Guide](docs/NOTEBOOK_GUIDE.md)

## What you'll find

| Area | Practical content |
| --- | --- |
| **Python** | Programming fundamentals, functions, OOP, and exercises |
| **Statistics & EDA** | Summary statistics, distributions, statistical analysis, and visual exploration |
| **Git & GitHub** | Version control notes and practice |
| **SQL / MySQL** | SQL queries, assignments, and sample datasets |
| **Big Data / PySpark** | RDD exercises and Spark MLlib regression/classification |
| **Power BI** | Reports, charts, data transformation and cleaning exercises |
| **ML foundations** | NumPy and introductory data-science/ML notebooks |
| **Advanced ML** | Feature engineering, preprocessing, regression, SVM, decision trees, random forests, and clustering |
| **Practice projects** | Linear regression and logistic regression notebooks with example datasets |

## Featured work

These are direct links to exercises **actually present** in the repository.

| Notebook | Subject | Supporting dataset |
| --- | --- | --- |
| [Linear Regression](09-projects/Linear-Regression.ipynb) | Supervised regression with exploratory analysis | [Advertising](09-projects/Advertising.csv) |
| [Logistic Regression](09-projects/Logistic-Regression.ipynb) | Binary classification | [Diabetes](09-projects/diabetes.csv) |
| [Feature Engineering](08-machine-learning-advanced/DS1_FeatureEngineeringMLE.ipynb) | Data preparation and feature transformation | Notebook-specific |
| [Preprocessing & Pickle](08-machine-learning-advanced/DS2_Preprocessing_pickle.ipynb) | Preprocessing and object serialization | Notebook-specific |
| [Support Vector Machine](08-machine-learning-advanced/DS3_SVM.ipynb) | Classification | [Loan approvals](08-machine-learning-advanced/loan_approved.csv) |
| [Decision Trees](08-machine-learning-advanced/DS4_DT_class.ipynb) | Tree-based classification | Notebook-specific |
| [Random Forest](08-machine-learning-advanced/DS6_RandomForest_Tree.ipynb) | Ensemble learning | [HR dataset](08-machine-learning-advanced/HR.csv) |
| [K-Means Clustering](08-machine-learning-advanced/k%20-%20means%20clustering.ipynb) | Unsupervised learning | Notebook-specific |
| [SQL Assignments](04-sql/Assignments/Assignment-Solutions.sql) | Practical SQL queries | [SQL datasets](04-sql/CSV/) |
| [Spark MLlib Regression](05-big-data-pyspark/Notes/New_ML_Model_Regression_using_MLlib.ipynb) | Distributed machine learning | [Big Data learning materials](05-big-data-pyspark/Notes/) |

These notebooks are learning artifacts, not production-deployed models. I do not claim benchmark accuracy or end-to-end reproducibility without running each example.

## Related applied projects

These separately maintained projects extend the learning portfolio into interactive demonstrations:

- [HR Attrition](https://github.com/prajwal-purohit/HR-Attrition) — Random Forest and Gradient Boosting comparison, including the Random Forest notebook from this learning repository. [Live dashboard](https://prajwal-hr-attrition.vercel.app/).
- [LoanLens](https://github.com/prajwal-purohit/Loan-Lens) — loan prediction project. [Live dashboard](https://prajwal-loanlens.vercel.app/).
- [Sales Predictor](https://github.com/prajwal-purohit/Sales-Predictor) — advertising and sales regression analysis. [Live dashboard](https://prajwal-sales-predictor.vercel.app/).

## Repository structure

```text
Data-Science-DataMites/
├── 01-python/                      # Python exercises and notes
├── 02-statistics/                  # Statistics notebooks and references
├── 03-git-github/                  # Git practice and documentation
├── 04-sql/                         # MySQL scripts, CSVs, assignments
├── 05-big-data-pyspark/            # Spark RDDs, MLlib, training materials
├── 06-power-bi/                    # Power BI reports and sample data
├── 07-machine-learning-foundations/# NumPy and foundational ML practice
├── 08-machine-learning-advanced/   # Algorithms, preprocessing, datasets
├── 09-projects/                    # Linear and logistic regression projects
├── docs/
│   ├── NOTEBOOK_GUIDE.md
│   └── REPOSITORY_GUIDE.md
├── .gitignore
├── .gitattributes
├── requirements.txt
└── README.md
```

Folders use consistent, numbered, lowercase, hyphenated names. Original notebook and dataset **file contents are preserved**. Python notebook input paths may still require adjustment for different local working directories.

## Learning approach

**Problem framing → data inspection → data cleaning → EDA → feature preparation → model training → evaluation → interpretation.**

Not every notebook contains every stage; each illustrates a specific concept or a subset of this workflow. The goal is to connect mathematical understanding with practical implementation.

### Technical stack

**Core:** Python, Jupyter, pandas, NumPy, Matplotlib, seaborn, SciPy, scikit-learn  
**Data & analytics:** MySQL, PySpark, Spark MLlib, Microsoft Excel, Power BI  
**Workflow:** Git, GitHub, virtual environments, model preprocessing, and Python pickle

## Getting started

Clone the repository and open it in your preferred editor:

```bash
git clone https://github.com/prajwal-purohit/Data-Science-DataMites.git
cd Data-Science-DataMites
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

On macOS/Linux: `source .venv/bin/activate`. For Windows Command Prompt: `.venv\Scripts\activate.bat`.

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Open a notebook and run its cells in order. **Important:** The dependencies file is a shared starting point, not a fully pinned lockfile; notebooks involving PySpark or other specialized packages may need extra setup. SQL, Excel, and Power BI files require the appropriate applications. Some exercises use relative CSV paths or previously saved outputs.

See [Notebook Guide](docs/NOTEBOOK_GUIDE.md) for dataset links, navigation, and troubleshooting.

## Scope and provenance

- This repository documents study, experiments, and skill development rather than a commercial or production ML system.
- Course references and third-party datasets remain subject to their original rights and licensing; please confirm redistribution rights before reusing those assets.
- Models and serialized files should be recreated in a trusted environment when possible. **Never load untrusted pickle files.**
- The repository is my personal work and is **not an official DataMites repository**.

## Author

**Prajwal Purohit**  
Interested in data science, exploratory analysis, statistical reasoning, data preprocessing, machine learning, and business intelligence.

[GitHub Profile](https://github.com/prajwal-purohit) · [Professional Portfolio](https://prajwalpurohit.vercel.app/)
