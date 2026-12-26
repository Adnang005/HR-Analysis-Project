# HR-Analysis-Project

# HR Analytics Dashboard | Employee Attrition Analysis

A data analytics project focused on analyzing employee information, understanding workforce trends, and identifying employee attrition patterns using Python and Power BI.

---

## Project Overview

The HR Analytics Dashboard project aims to analyze employee data and transform raw information into meaningful insights through data analysis and interactive visualizations.

The project uses the IBM HR Analytics Employee Attrition & Performance dataset to explore employee demographics, job satisfaction, salary, department, overtime, business travel, and attrition.

Python was used for data cleaning, manipulation, and exploratory data analysis (EDA), while Microsoft Power BI was used to develop an interactive HR Analytics Dashboard.

## Project Objectives

- Analyze employee demographics and workforce distribution.
- Understand employee attrition patterns.
- Explore the relationship between salary and employee attrition.
- Analyze attrition across departments and job roles.
- Examine the impact of overtime and business travel.
- Investigate job satisfaction and employee tenure.
- Build an interactive dashboard to communicate HR insights.

## Dataset

**Dataset Name:** IBM HR Analytics Employee Attrition & Performance

**Dataset Source:** Kaggle

[Download the dataset from Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

**Original Dataset Details:**
- Total Records: 1,470 employees
- Original Columns: 35
- Data Format: CSV
- Data Type: Employee HR information

The dataset contains information such as:
- Age
- Gender
- Department
- Education Field
- Job Role
- Monthly Income
- Job Satisfaction
- Years at Company
- Overtime
- Business Travel
- Attrition

*Note: This is a synthetic IBM-style HR analytics dataset, not confidential employee records from IBM.*

## Tools & Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Analysis environment |
| Microsoft Power BI | Interactive dashboard |
| GitHub | Project documentation and version control |

## Project Workflow

### 1. Data Collection
- Obtained the HR Analytics dataset from Kaggle.
- Imported the CSV dataset into Python using Pandas.

### 2. Data Understanding
- Examined dataset dimensions and structure.
- Reviewed column names and data types.
- Checked missing values and duplicate records.
- Explored statistical summaries.

### 3. Data Cleaning and Preparation
- Checked for missing and duplicate values.
- Removed unnecessary constant columns:
  - EmployeeCount
  - Over18
  - StandardHours
- Prepared the dataset for analysis.
- Created additional analytical columns:
  - AgeGroup
  - IncomeGroup
  - TenureGroup
  - Attrition_Numeric
  - OverTime_Numeric

### 4. Exploratory Data Analysis (EDA)
Performed exploratory analysis to understand:
- Employee age distribution.
- Gender distribution.
- Department-wise employee distribution.
- Monthly income patterns.
- Employee tenure.
- Job satisfaction.
- Employee attrition trends.

### 5. Attrition Analysis
Analyzed employee attrition based on:
- Gender
- Department
- Age Group
- Job Role
- Income Group
- Tenure Group
- Overtime
- Job Satisfaction
- Education Field
- Business Travel
- Marital Status

### 6. Correlation Analysis
Used correlation analysis and a heatmap to explore relationships between numerical variables.

### 7. Power BI Dashboard Development
Imported the cleaned CSV file into Power BI and created an interactive dashboard containing KPI cards, charts, and a department slicer.

## Power BI Dashboard

The dashboard provides an overview of employee attrition and workforce insights.

### Key Performance Indicators (KPIs)

The dashboard includes six KPI cards:

1. Total Number of Employees
2. Employee Attrition
3. Attrition Rate
4. Average Age
5. Average Salary
6. Average Years at Company

### Dashboard Visualizations

The dashboard includes 11 visualizations:

| No. | Visualization | Chart Type |
|---:|---|---|
| 1 | Attrition by Gender | Donut Chart |
| 2 | Attrition by Department | Column Chart |
| 3 | Attrition by Income Group | Column Chart |
| 4 | Attrition by Overtime | Donut Chart |
| 5 | Attrition by Marital Status | Column Chart |
| 6 | Attrition by Business Travel | Bar Chart |
| 7 | Attrition by Age Group | Column Chart |
| 8 | Attrition by Job Role | Bar Chart |
| 9 | Attrition by Tenure Group | Column Chart |
| 10 | Attrition by Job Satisfaction | Column Chart |
| 11 | Attrition by Education Field | Donut Chart |

**Interactive Feature:**
- Department slicer to filter dashboard data by department.

## Key Findings

Some important findings from the dataset:

- Overall employee attrition rate is approximately 16.1%.
- Employees aged 18–25 have a higher attrition rate than most other age groups.
- Employees in the low-income group show a higher attrition rate than medium- and high-income groups.
- Employees working overtime have a higher attrition rate than employees who do not work overtime.
- Employees with 0–2 years of company tenure show a higher attrition rate than longer-tenured groups.
- Sales Representatives show a notably high attrition rate among job roles.
- Employees with lower job satisfaction generally show higher attrition rates.

These findings describe patterns in the dataset and do not establish that any single factor causes employee attrition.

## Repository Structure

```text
Syntecxhub-HR-Analytics-Dashboard/
│
├── data/
│   ├── WA_Fn-UseC_-HR-Employee-Attrition.csv
│   └── HR_Analytics_Cleaned.csv
│
├── notebooks/
│   └── HR_Analytics.ipynb
│
├── visualizations/
│   └── dashboard_screenshot.png
│
├── powerbi/
│   └── HR_Analytics_Dashboard.pbix
│
└── README.md
```

*The filenames above are the recommended repository structure. Add the corresponding files and folders when uploading your project.*

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/Syntecxhub-HR-Analytics-Dashboard.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Syntecxhub-HR-Analytics-Dashboard
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Analysis

Open:

```text
notebooks/HR_Analytics.ipynb
```

Run the notebook cells in order.

Make sure the dataset is available in the `data/` folder and that the notebook's CSV path matches your folder structure.

### Step 6: Open the Power BI Dashboard

Open the `.pbix` file in Microsoft Power BI Desktop.

If required, update the CSV data source path to the location of `HR_Analytics_Cleaned.csv`.

## Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Exploratory Data Analysis
- Data Manipulation
- Statistical Analysis
- Data Visualization
- Attrition Analysis
- KPI Development
- Power BI Dashboard Development
- Data Storytelling

## Conclusion

This project provided practical experience in analyzing HR data and building an interactive dashboard to communicate meaningful workforce insights.

By combining Python-based data analysis with Power BI visualization, the project demonstrates how raw employee data can be transformed into useful information for understanding workforce trends and supporting HR decision-making.

---

## Author

**Adnan Qureshi**
