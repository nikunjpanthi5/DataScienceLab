# Data Science Learner Labs

A collection of practical lab work for the **7th-semester Bachelor of Information Technology (BIT)** Data Science course at **Gandaki University, Nepal**.

The repository records concepts explored in class through concise explanations, illustrative datasets, and notebook-based activities. It is intended as a learning record and reference for the course.

## Course information

| Item | Details |
|---|---|
| Program | Bachelor of Information Technology (BIT) |
| Semester | 7th |
| Course | Data Science |
| Institution | Gandaki University, Nepal |
| Primary language | Python |

## Lab index

| Lab | Topic | Main concepts | Material |
|---|---|---|---|
| 01 | Understanding missing-data mechanisms | MCAR, MAR, MNAR; causes of missingness; illustrative datasets | [Open Lab 01 notebook](./Lab01-DataScience.ipynb) |

## Lab 01 — Understanding Missing-Data Mechanisms

This lab introduces the three commonly used missing-data mechanisms:

- **MCAR — Missing Completely at Random:** missingness is unrelated to observed and unobserved data.
- **MAR — Missing at Random:** missingness is related to observed information, but not to the missing value after conditioning on that information.
- **MNAR — Missing Not at Random:** missingness depends on the missing value itself or on unobserved information.

The notebook uses small illustrative Pandas DataFrames to show how missing values may appear under each assumed mechanism. Each example discusses:

1. The definition of the mechanism.
2. A real-world situation in which it may occur.
3. The process or behaviour that causes the value to be missing.
4. An illustrative dataset and observation.
5. A comparison of the three mechanisms.

**Important:** A pattern of empty cells does not, by itself, establish whether data is MCAR, MAR, or MNAR. The data-collection process and defensible assumptions matter, particularly when distinguishing MAR from MNAR.

## Learning approach

Each lab is organised around understanding the concept before interpreting data. Explanations and examples are kept alongside the practical work so that the reasoning behind an observation is clear.

## Repository structure

```text
DataScienceLab/
├── README.md
└── Lab01-DataScience.ipynb
```

## Running the notebook

1. Open the notebook using [Google Colab](https://colab.research.google.com/) or Jupyter Notebook.
2. Run the cells from top to bottom.
3. Read the markdown explanations before running the related code cells.
4. Compare the displayed missing-value examples and the assumptions behind them.

The notebook uses Python, Pandas, and NumPy.

---

*Course learning material — Data Science, 7th Semester, Gandaki University.*
