\# HR Employee Attrition Analysis



\## Project Overview

This portfolio project analyzes employee attrition using the \*\*IBM HR Analytics Employee Attrition \& Performance dataset\*\* (1,470 employees, 35 features). Framed as a business case study for TechNova's HR Head (Meera Shah), the goal is to identify which employee groups are leaving most often and suggest practical retention steps in plain, non-technical language.



\- \*\*Tools Used:\*\* Python, Pandas, Matplotlib, Seaborn, SciPy (Google Colab)

\- \*\*Notebook:\*\* `HR\_Employee\_Attrition\_Analysis.ipynb`



\## Executive Summary

\- \*\*Total Employees Analyzed:\*\* 1,470 (1,233 stayed, 237 left)

\- \*\*Overall Attrition Rate:\*\* \*\*16.12%\*\* (roughly 1 in 6 employees left)

\- \*\*Main Risk Areas:\*\* Sales department, Sales Representative role, overtime workers, lower-paid employees, and younger employees.



\## Key Findings \& Visuals



\### 1. Attrition by Department

Sales has the highest attrition rate (\~20.6%), while R\&D is comparatively more stable.



!\[Attrition Rate by Department](department\_attrition.png)



\### 2. Attrition by Job Role

Sales Representatives show the highest attrition risk (\~40% — nearly 2 out of every 5 employees in this role left).



!\[Attrition Rate by Job Role](jobrole\_attrition.png)



\### 3. OverTime vs. Attrition

Employees working overtime leave at nearly 3x the rate of those who do not (\~30.5% vs. \~10.4%). Among 1,054 non-overtime employees, 110 left (944 stayed); among 416 overtime employees, 127 left (289 stayed).



!\[Attrition Rate by OverTime](overtime\_attrition.png)



\- \*\*Statistical Check (Chi-square test):\*\* `p-value = 8.16e-21` (well below `0.05`). The difference in attrition between overtime and non-overtime groups is statistically significant and unlikely to be coincidence.



\### 4. Monthly Income (Salary) vs. Attrition

Employees who left earned noticeably less on average (\~4,787) than those who stayed (\~6,833).



!\[Average Monthly Income: Left vs Stayed](salary\_attrition.png)



\- \*\*Statistical Check (t-test):\*\* `p-value = 4.43e-13` (well below `0.05`). The gap in average monthly income between both groups is statistically significant.



\### 5. Age vs. Attrition

Employees who left were younger on average (\~33.6 years) than those who stayed (\~37.6 years).



!\[Average Age: Left vs Stayed](age\_attrition.png)



\*Note: These statistical tests show strong associations in the data, not proof that any single factor alone causes employees to leave.\*



\## Recommendations for HR

1\. \*\*Audit Sales Representative workload and targets:\*\* Check why attrition is near 40% in this role (workload, incentives, territory pressure, or manager support).

2\. \*\*Review overtime schedules:\*\* Monitor teams doing heavy overtime and rebalance shifts or staffing where burnout risk is high.

3\. \*\*Benchmark lower-band and entry-level pay:\*\* Compare compensation for lower-paid and younger roles against market rates to improve retention.

4\. \*\*Track early-career retention:\*\* Set up focused check-ins and mentorship programs for younger and newer employees.



\## How to Run This Project

1\. Download `HR\_Employee\_Attrition\_Analysis.ipynb` from this repository and the IBM HR Analytics CSV dataset from Kaggle.

2\. Open the notebook in \*\*Google Colab\*\* (or Jupyter Notebook).

3\. Upload the dataset CSV and run all cells from top to bottom.

