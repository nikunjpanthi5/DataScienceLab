# Learner Labs — Data Science Course

**Program:** Bachelor of Information Technology (BIT)  
**Semester:** 7th Semester  
**Course:** Data Science  
**University:** Gandaki University, Nepal

This repository documents learning activities and concepts explored in the Data Science course. The material below introduces the three principal missing-data mechanisms: **Missing Completely at Random (MCAR), Missing at Random (MAR), and Missing Not at Random (MNAR)**.

---

## Understanding Missing Data

Missing data occurs when a value that should have been recorded for a variable is unavailable in a dataset. A value may be missing because a participant did not provide it, a measurement could not be taken, a system failed to record it, or a data-processing process lost it.

Understanding *why* a value is missing is important. Missingness can affect the representativeness of a dataset, introduce bias into analysis, reduce statistical power, and lead to misleading conclusions if it is handled without considering its cause.

The three mechanisms below describe the relationship between the reason a value is missing and the data observed or not observed.

## 1. Missing Completely at Random (MCAR)

### Definition

Data is **Missing Completely at Random (MCAR)** when the probability that a value is missing is unrelated to any variables in the dataset—whether those variables are observed or unobserved.

In other words, the missingness happens independently of the data itself. Every record has the same chance of having a value missing, regardless of the person's characteristics or the value that should have been recorded.

### Real-world examples

- A computer crashes unexpectedly and randomly fails to save a small number of survey responses.
- A laboratory sample is accidentally damaged during handling, with the damage unrelated to the sample's characteristics or test result.
- A page of a questionnaire is lost because of an accidental printing or scanning error.

### Why it happens

MCAR is generally caused by accidental or external events that do not depend on the people, records, or values being studied. Examples include random equipment failure, accidental loss of records, or an unpredictable data-entry interruption.

### Implications

MCAR is the most straightforward missing-data mechanism to handle statistically. Because the missingness is unrelated to the data, the observed records can still be representative of the full dataset. However, removing incomplete records reduces the amount of available information and can lower the statistical power of an analysis.

## 2. Missing at Random (MAR)

### Definition

Data is **Missing at Random (MAR)** when the probability that a value is missing is related to other information that has been observed, but—after accounting for that observed information—is not related to the missing value itself.

The missingness is therefore explainable by variables available in the dataset. It is not necessarily random across all records.

### Real-world examples

- In a health survey, older participants are less likely to report their income. If age is recorded, the missingness of income may be explained by the observed age variable.
- In an employee survey, employees from one department are less likely to answer a job-satisfaction question. If department information is available, department may explain the missingness.
- In an education study, students from a particular school are less likely to provide a household-income response. If school identity is observed, it may help explain which income values are missing.

### Why it happens

MAR commonly occurs when the missingness is influenced by another recorded characteristic. The variable that explains missingness is observed, even though the value that is missing is not.

For example, if survey response behaviour differs by age, department, location, or education level, those recorded characteristics may explain the pattern of missing values.

### Implications

MAR can often be addressed using information from other observed variables. The quality of the approach depends on whether the relevant explanatory variables have been recorded and included in the analysis. Ignoring those relationships may produce biased results.

## 3. Missing Not at Random (MNAR)

### Definition

Data is **Missing Not at Random (MNAR)** when the probability that a value is missing depends on the missing value itself or on information that has not been observed—even after accounting for the observed variables.

In this mechanism, the reason for missingness is connected to the value that is unavailable or to an unmeasured factor. The observed data alone may not explain why the values are missing.

### Real-world examples

- In an income survey, people with very high incomes may be less willing to disclose their actual income because of privacy concerns. The likelihood of non-response is related to the income that is not reported.
- In a health study, people experiencing more severe symptoms may be less likely to report their symptoms because of discomfort or fear. The missingness may depend on the unreported severity.
- In a customer survey, customers who are extremely dissatisfied may be more likely to avoid answering a satisfaction question. The chance of a missing response is related to the satisfaction level that was not recorded.

### Why it happens

MNAR can occur when people selectively withhold information, when extreme values are less likely to be recorded, or when an unobserved condition affects whether a measurement is available. Privacy concerns, stigma, sensitivity, discomfort, and selective participation can all contribute.

### Implications

MNAR is particularly challenging because the missingness depends on information that is unavailable. The observed data by itself is generally insufficient to establish or fully correct the mechanism. Analysis may require explicit assumptions about the missingness process, sensitivity analysis, additional data collection, or specialised statistical models.

---

## Comparison of the Three Mechanisms

| Mechanism | What causes the value to be missing? | Relationship to data |
|---|---|---|
| **MCAR** | An unrelated random event, such as accidental loss or random equipment failure. | Missingness is unrelated to both observed and unobserved data. |
| **MAR** | An observed characteristic, such as age, department, or location. | Missingness is related to observed information, but not to the missing value after conditioning on that information. |
| **MNAR** | The missing value itself or an unobserved factor. | Missingness remains related to unavailable information even after considering observed variables. |

## Key Difference

The main difference among MCAR, MAR, and MNAR is **the factor responsible for a value being missing**:

- **MCAR:** Nothing in the data explains why the value is missing; the cause is unrelated to the data.
- **MAR:** An observed variable helps explain why the value is missing.
- **MNAR:** The missing value itself or an unobserved factor helps explain why it is missing.

## Important Note

MCAR, MAR, and MNAR are mechanisms—not simply three visual patterns of empty cells. A dataset's missing-value pattern alone does not reliably reveal the mechanism that caused it. In particular, MAR and MNAR generally cannot be distinguished conclusively using observed data alone; understanding the data-collection process and making defensible assumptions are essential.

---

## References

1. Little, R. J. A., & Rubin, D. B. *Statistical Analysis with Missing Data*. Wiley.
2. National Research Council. *The Prevention and Treatment of Missing Data in Clinical Trials*. The National Academies Press.
3. UCLA Institute for Digital Research and Education. *What is the difference between missing completely at random, missing at random, and missing not at random?*

---

*Prepared as part of the 7th-semester Data Science Learner Labs, Gandaki University.*
