# IBM HR Analytics — Employee Attrition Analysis

## Project Overview
Exploratory data analysis on the IBM HR Analytics Employee Attrition dataset (`pavansubhasht/ibm-hr-analytics-attrition-dataset`) to understand key drivers of employee turnover.

## Repository Structure
- `data/` — Raw CSV dataset
- `notebooks/01_data_kickoff.ipynb` — Dataset loading, shape/info/summary checks, missing & duplicate checks, and initial business questions
- `README.md` — Project overview and business questions

## Initial Data Summary
- **Dataset:** `pavansubhasht/ibm-hr-analytics-attrition-dataset`
- **Initial Checks:** Inspected via `shape`, `info()`, `describe()`, `isna().sum()`, and `duplicated().sum()` in `notebooks/01_data_kickoff.ipynb`.

## Business Questions
1. Which departments and job roles have the highest attrition rates and turnover counts?
2. How does `OverTime`, `WorkLifeBalance`, and `JobSatisfaction` relate to attrition?
3. How do `MonthlyIncome`, `PercentSalaryHike`, and `YearsSinceLastPromotion` differ between employees who leave and stay?
4. At which `YearsAtCompany`, `TotalWorkingYears`, and age brackets is attrition highest?
5. How do `DistanceFromHome` and `BusinessTravel` impact employee attrition?
