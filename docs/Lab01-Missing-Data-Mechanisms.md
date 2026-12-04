# Lab 01 — Understanding Missing-Data Mechanisms

**Course:** Data Science  
**Program:** Bachelor of Information Technology (BIT)  
**Semester:** 7th  
**Institution:** Gandaki University, Nepal

## Aim

Understand the three principal missing-data mechanisms—MCAR, MAR, and MNAR—and explain what causes a value to be missing in each case.

## Background

A value is missing when information that should have been recorded is unavailable. This can happen through accidental loss, technical failure, non-response, or selective disclosure.

The mechanism matters because missingness can affect representativeness, introduce bias, reduce the information available for analysis, and change how results should be interpreted.

## 1. Missing Completely at Random (MCAR)

**Meaning:** The probability of missingness is unrelated to observed variables and to the value that is missing.

**How it can happen:** An external accidental event—such as an unpredictable computer failure, damaged sample, or lost questionnaire page—removes information without regard to the record or its values.

**Example:** A laboratory computer crashes and randomly fails to save one participant's height measurement.

## 2. Missing at Random (MAR)

**Meaning:** Missingness is associated with other observed information. After accounting for that observed information, it is not associated with the missing value itself.

**How it can happen:** Response behaviour differs across a characteristic that has been recorded, such as age, department, school, or location.

**Example:** Older survey participants are less likely to report income, while their ages are available in the dataset. Age may help explain the pattern of missing income responses.

## 3. Missing Not at Random (MNAR)

**Meaning:** Missingness depends on the missing value itself or on information that has not been observed, even after accounting for observed variables.

**How it can happen:** People may selectively withhold sensitive information, extreme values may be less likely to be reported, or an unmeasured condition may affect whether a value is recorded.

**Example:** People with very high incomes may be less willing to disclose their income because of privacy concerns.

## Comparison

| Mechanism | What explains missingness? | Example cause |
|---|---|---|
| MCAR | Neither observed nor unobserved data | Accidental random loss |
| MAR | Other observed information | Response behaviour differs by recorded age |
| MNAR | The missing value or unobserved information | Selective non-disclosure related to actual income |

## Key distinction

- **MCAR:** missingness is independent of the data.
- **MAR:** observed information helps explain missingness.
- **MNAR:** missingness is still related to unavailable information.

## Important interpretation note

These mechanisms describe the process that produces missing values; they are not simply visual patterns in a table. A dataset alone cannot reliably prove which mechanism generated its missing values. In particular, MAR and MNAR generally cannot be distinguished conclusively from observed data alone. Knowledge of the collection process and explicit assumptions are important.

## Notebook

The accompanying [Lab 01 notebook](../Lab01-DataScience.ipynb) demonstrates each mechanism using small illustrative Pandas DataFrames. The examples are teaching illustrations: the assumed cause of missingness is specified in the explanation and cannot be established from the displayed table alone.

## References

1. Little, R. J. A., & Rubin, D. B. *Statistical Analysis with Missing Data*. Wiley.
2. National Research Council. *The Prevention and Treatment of Missing Data in Clinical Trials*. The National Academies Press.
3. UCLA Institute for Digital Research and Education. *What is the difference between missing completely at random, missing at random, and missing not at random?*
