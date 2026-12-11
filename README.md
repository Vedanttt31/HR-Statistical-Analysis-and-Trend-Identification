# HR Analytics: Statistical Analysis and Trend Identification

A data analytics project focused on understanding employee attrition patterns using the IBM HR Analytics Employee Attrition & Performance dataset. This project applies descriptive statistics, correlation analysis, hypothesis testing, and data visualisation to identify workforce trends and generate insights for data-driven HR decision-making.

---

## Project Overview

Employee attrition is an important concern for organisations because employee departures can affect workforce stability, recruitment costs, operational efficiency, and organisational knowledge.

This project explores employee demographics, monthly income, work experience, job satisfaction, overtime, performance ratings, and other HR-related variables to identify patterns associated with employee attrition.

The project builds upon the data preparation work completed in Week 1 and focuses on statistical analysis and trend identification in Week 2.

## Objectives

- Examine the quality and structure of the prepared HR dataset.
- Calculate descriptive statistics for selected numerical variables.
- Analyse categorical variables using frequency distributions.
- Identify relationships between HR variables using Pearson and Spearman correlation.
- Compare employee characteristics between employees who stayed and those who left.
- Conduct appropriate hypothesis tests to identify statistically significant differences and associations.
- Apply the Holm correction to account for multiple hypothesis testing.
- Create visualisations to understand distributions, relationships, and potential outliers.
- Interpret findings and identify potential HR implications.

---

## Dataset Information

**Dataset:** IBM HR Analytics Employee Attrition & Performance

The original dataset contains 1,470 employee records and 35 columns.

### Data Preparation

Three constant columns were removed during data preparation:

- `EmployeeCount`
- `Over18`
- `StandardHours`

After removing these columns, the cleaned dataset contained 32 columns. An additional derived variable, `Attrition_Numeric`, was created to represent employee attrition numerically, resulting in 33 columns in the analysis dataset.

| Parameter | Result |
|---|---:|
| Total Employee Records | 1,470 |
| Original Columns | 35 |
| Columns After Cleaning | 32 |
| Columns in Analysis Dataset | 33 |
| Numeric Columns | 25 |
| Categorical Columns | 8 |
| Missing Values | 0 |
| Duplicate Rows | 0 |
| Unique Employee Numbers | 1,470 |

`Attrition_Numeric` uses the following encoding:

- `1` = Employee left the organisation
- `0` = Employee stayed with the organisation

**Note:** EmployeeNumber was treated as an identifier rather than an analytical variable.

---

## Tools and Technologies

- **Python** – Statistical analysis and data processing
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical computations
- **Matplotlib** – Data visualisation
- **Seaborn** – Statistical visualisation
- **SciPy** – Statistical hypothesis testing
- **Statsmodels** – Statistical analysis and multiple-testing correction
- **Jupyter Notebook / Google Colab** – Development environment
- **Microsoft Excel** – Supporting analysis and statistical outputs

---

## Methodology

The project uses descriptive, comparative, and inferential statistical techniques.

### 1. Descriptive Statistical Analysis

Calculated statistical measures include:

- Mean
- Median
- Mode
- Standard Deviation
- Variance
- Minimum and Maximum
- First and Third Quartiles
- Range
- Interquartile Range (IQR)
- Skewness

These measures help understand the central tendency, variability, and distribution patterns of employee-related variables.

### 2. Frequency Distribution Analysis

Frequency distributions were generated for categorical variables such as:

- Business Travel
- Department
- Education Field
- Gender
- Job Role
- Marital Status
- Overtime
- Attrition

### 3. Data Visualisation

The following visualisations were created:

- Histograms
- Box Plots
- Pearson Correlation Heatmap
- Spearman Correlation Heatmap
- Scatter Plot
- Bar Chart

These visualisations help identify distribution patterns, potential outliers, and relationships between selected HR variables.

### 4. Correlation Analysis

Two correlation techniques were used:

- **Pearson Correlation:** Examines linear relationships between numerical variables.
- **Spearman Correlation:** Examines monotonic relationships using ranked values.

### 5. Comparative Analysis

Employee characteristics were compared across two groups:

- Employees who stayed (`Attrition = No`)
- Employees who left (`Attrition = Yes`)

The comparison included monthly income, job satisfaction, overtime, and performance ratings.

### 6. Hypothesis Testing

Four hypothesis tests were conducted:

| Analysis | Statistical Test |
|---|---|
| Overtime vs Attrition | Chi-Square Test |
| Monthly Income by Attrition | Mann–Whitney U Test |
| Job Satisfaction by Attrition | Mann–Whitney U Test |
| Performance Rating vs Attrition | Chi-Square Test |

### 7. Multiple Testing Correction

The Holm correction was applied to adjust p-values across the four hypothesis tests and account for multiple comparisons.

---

## Key Findings

### 1. Employee Attrition

The overall employee attrition rate was **16.12%**.

- Employees who stayed: 1,233 (83.88%)
- Employees who left: 237 (16.12%)

### 2. Overtime and Attrition

Employees working overtime had a considerably higher observed attrition rate.

| Overtime Status | Attrition Rate |
|---|---:|
| No | 10.44% |
| Yes | 30.53% |

The difference was approximately 20.09 percentage points. Employees working overtime had approximately 2.92 times the observed attrition rate of employees not working overtime.

### 3. Monthly Income and Attrition

Employees who left had lower average and median monthly income compared with employees who stayed.

- Average monthly income of employees who stayed: 6,832.74
- Average monthly income of employees who left: 4,787.09

The Mann–Whitney U test identified a statistically significant difference between the income distributions.

### 4. Job Satisfaction and Attrition

Employees who left had a lower average job satisfaction score than employees who stayed.

- Average satisfaction score of employees who stayed: 2.78
- Average satisfaction score of employees who left: 2.47

The difference in job satisfaction distributions was statistically significant.

### 5. Performance Rating and Attrition

Performance rating did not show a statistically significant association with employee attrition.

The observed attrition percentages were very similar across performance ratings 3 and 4.

### 6. Relationships Among Experience Variables

Strong positive relationships were observed among several experience and tenure-related variables.

For example:

- Years at Company and Years in Current Role
- Years at Company and Years with Current Manager
- Monthly Income and Total Working Years

These relationships may be relevant when selecting variables for future predictive modelling.

---

## Hypothesis Testing Results

| Analysis | Statistical Test | P-value | Decision |
|---|---|---:|---|
| Overtime vs Attrition | Chi-Square | 8.15842E-21 | Reject H₀ |
| Monthly Income by Attrition | Mann–Whitney U | 2.95083E-14 | Reject H₀ |
| Job Satisfaction by Attrition | Mann–Whitney U | 7.95792E-05 | Reject H₀ |
| Performance Rating vs Attrition | Chi-Square | 0.990074547 | Fail to Reject H₀ |

After applying the Holm correction, the findings involving overtime, monthly income, and job satisfaction remained statistically significant. Performance rating continued to show no statistically significant association with attrition.

---

## Repository Structure

```text
HR-Analytics-Statistical-Analysis/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── Week_2_HR_Statistical_Analysis.ipynb
│
├── reports/
│   ├── Week_2_HR_Analytics_Report.pdf
│   └── Week_2_HR_Analytics_Report.docx
│
├── outputs/
│   └── Week_2_HR_Statistical_Analysis.xlsx
│
└── visuals/
    └── (Exported charts and visualisations)
