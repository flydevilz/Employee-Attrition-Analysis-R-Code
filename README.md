# Employee Attrition Analysis in R: IBM HR Analytics

An individual Business Analytics assignment that uses R to find out which employee characteristics are linked to attrition. It combines exploratory analysis, hypothesis tests and a binary logistic regression, and ends with practical HR retention recommendations.

## Business Problem

Employee turnover is costly: replacing people means recruitment, onboarding and training. HR needs to know which employee characteristics significantly influence attrition so retention strategies can be targeted.

Questions answered:

1. What is the overall attrition rate?
2. Which employee characteristics (age, monthly income, job role, overtime, years at company, job satisfaction, etc.) differ between employees who stayed and those who left?
3. Which factors significantly influence attrition? (logistic regression)
4. What recommendations can HR implement to reduce attrition?

## Dataset

- **Source:** [IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) on Kaggle
- **File:** `WA_Fn-UseC_-HR-Employee-Attrition.csv`
- **Size:** 1,470 employees
- **Target variable:** `Attrition` (Yes / No)
- **Predictors:** demographics, job role and level, income, overtime, business travel, satisfaction scores, tenure and experience measures

## Repository Contents

| File | Description |
| --- | --- |
| `BA_Using_R_Statistics_Individual_Assignment.ipynb` | Full analysis notebook (R kernel) |
| `README.md` | This file |

## Methodology

1. **Data cleaning**
   - Checked missing values and duplicate rows.
   - Removed non-informative columns: `EmployeeCount`, `EmployeeNumber`, `Over18` and `StandardHours`.
   - Retained outliers (flagged with the IQR method) in `MonthlyIncome`, `TotalWorkingYears`, `YearsAtCompany` and `YearsWithCurrManager`, because they are plausible values such as senior, long-tenured staff.
2. **Exploratory data analysis**
   - Attrition rate (pie chart).
   - Univariate analysis of categorical variables (distributions, crosstabs, attrition-rate plots) and numerical variables (descriptive statistics, histograms, boxplots).
   - Numerical variables compared by attrition status.
3. **Hypothesis testing**
   - **Chi-square tests:** each categorical variable against attrition.
   - **Independent t-tests:** continuous variables (age, income, distance from home, total working years, tenure, etc.).
   - **Mann-Whitney U tests:** ordinal variables (satisfaction scores, work-life balance, job involvement, job level, stock option level, etc.).
4. **Multicollinearity checks**
   - Pearson correlation matrix (`corrplot`).
   - Variance Inflation Factor via `car`.
   - `Department` was dropped because of high collinearity with `JobRole`. All remaining adjusted GVIF values were below 5.
5. **Binary logistic regression**
   - `glm(Attrition ~ . - Department, family = binomial)`.
   - Residual deviance fell from 1298.58 to 860.33 (AIC = 946.33).
   - Coefficients converted to **odds ratios with 95% confidence intervals**.

## Key Findings

- **Overall attrition rate: 16.12%** (237 of 1,470 employees left).
- **Overtime:** attrition is 30.5% among overtime workers vs. 10.4% for others. This is the strongest predictor in the model (OR = 7.28, 95% CI 5.01-10.72).
- **Business travel:** frequent travellers have 6.72x the odds of leaving, and rare travellers 2.78x, versus non-travellers.
- **Job role:** Sales Representatives (OR = 7.19), Laboratory Technicians (OR = 4.38) and Sales Executives (OR = 2.78) are at higher risk than the reference role.
- **Marital status:** single employees have about 3.12x the odds of leaving compared with divorced employees. Distance from home and number of previous employers are also positive risk factors.
- **Protective factors** (lower odds of leaving):
  - environment satisfaction (OR = 0.65)
  - job satisfaction (OR = 0.66)
  - work-life balance (OR = 0.69)
  - job involvement (OR = 0.59)
  - training sessions last year (OR = 0.83)
  - total working years (OR = 0.94)
  - age (OR = 0.97)
  - years in current role (OR = 0.86)
  - years with current manager (OR = 0.88)
- **Not significant after controlling for other variables:** monthly income, job level, education, hourly and monthly rate, percent salary hike, performance rating and stock option level. Monthly income was significant in univariate tests, so its effect is likely explained by job role, experience and overtime.

### Recommendations for HR

1. Reduce excessive overtime through workload monitoring, better workforce planning and work-life balance initiatives.
2. Support frequent business travellers with flexible arrangements, travel compensation or wellness programmes.
3. Target retention programmes at Sales Representatives, Sales Executives and Laboratory Technicians through career development, mentoring and competitive rewards.
4. Improve job satisfaction, engagement and the work environment, and strengthen employee-manager relationships.

## How to Run

**Requirements:** R (4.x recommended), Jupyter with the [IRkernel](https://irkernel.github.io/), and the Kaggle CLI configured with your API credentials (the notebook downloads the data with `kaggle datasets download`).

R packages: `tidyverse` (includes `ggplot2`, `dplyr`, `readr`), `corrplot`, `car`.

```r
install.packages(c("tidyverse", "corrplot", "car"))
```

To get the data without the Kaggle CLI, download the dataset from the link above, unzip it into the notebook's working directory, and skip the `system(...)` download cell. The notebook then reads `WA_Fn-UseC_-HR-Employee-Attrition.csv`.

Open the notebook, select the **R** kernel and run all cells top to bottom:

```bash
jupyter notebook BA_Using_R_Statistics_Individual_Assignment.ipynb
```

## Limitations

- The IBM dataset is a fictional, simulated dataset, so the findings illustrate method rather than describe a real workforce.
- Attrition is imbalanced (about 16% "Yes"), and the model was evaluated by fit statistics (deviance, AIC) rather than by out-of-sample predictive performance.
- Results show association, not causation.

## Data Credit

Dataset by [pavansubhasht](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) on Kaggle (IBM HR Analytics Employee Attrition & Performance).
