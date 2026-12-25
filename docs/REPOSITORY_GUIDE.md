# Repository Organization

The directory structure was standardized to make course material easier to navigate while preserving source file content.

| Current folder | Previous folder |
| --- | --- |
| `01-python/` | `1. Python/` |
| `02-statistics/` | `2. Staticstics/` |
| `03-git-github/` | `3. Git/` |
| `04-sql/` | `4. MySQL/` |
| `05-big-data-pyspark/` | `5. BigData Foundation/` |
| `06-power-bi/` | `6. PowerBI/` |
| `07-machine-learning-foundations/` | `7. Machine Learning Associate/` |
| `08-machine-learning-advanced/` | `8. Machine Learning Expert/` |
| `09-projects/` | `Projects/` |

The contents of original notebooks, datasets, SQL scripts, PDFs, Power BI files, and text exercises were moved by Git object SHA, without editing their bytes.

**Housekeeping:** Automatically generated `.ipynb_checkpoints/` directories and Jupyter layout files were omitted from the reorganized tree. Their previous versions remain accessible in Git history. The new `.gitignore` prevents recommitting them unintentionally.

## Maintaining a useful portfolio

- Use descriptive Markdown headings at the start of each completed analysis notebook.
- Explain data origins, target variables, preprocessing, modeling choices, evaluation metrics, limitations, and results when available.
- Keep data and its corresponding notebook together where reasonable.
- Avoid adding secrets, virtual environments, notebook checkpoints, duplicate exported files, or unlicensed content.
- Document any future renames or moved datasets to keep paths usable.
