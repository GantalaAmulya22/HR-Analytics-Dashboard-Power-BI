# HR Analytics Dashboard - Power BI

## 📊 Project Overview
This project analyzes HR data of **22,214 employees** to understand workforce
composition, diversity, hiring trends, and attrition.
The dashboard helps HR managers to take data-driven decisions on hiring,
retention, and diversity.

## 🎯 Business Questions Answered
1. How many employees are Active vs Terminated?
2. Which department has the highest headcount?
3. How is gender and race diversity in the company?
4. Where are most employees located?
5. What is the hiring trend from 2000 to 2020?
6. How many employees work Remote vs Headquarters?

## 📁 Dataset
- **Source:** HR Dataset (Excel / CSV)
- **Total Records:** 22,214 employees
- **Columns Used:** id, Department, Gender, Race, Location State,
  Location (Remote/HQ), Hire Date, Term Date, Age, Status

## 🛠️ Tools Used
- Power BI Desktop
- Power Query - Data Cleaning
- DAX - Measures
  
## 📈 Dashboard Pages

### Page 1 - OVERVIEW
- **KPIs:** Total Employees (22.2K), Remote (5.5K), HQ (16.7K), Avg Age (38.43)
- **Department Wise:** Engineering is largest (6.7K)
- **Gender Wise:** Male 50.8%, Female 46.5%, Non-Conforming 2.7%
- **Location Wise:** Ohio is highest (18K)
- **Hiring Trend:** Stable hiring ~1000-1200 per year from 2001-2020
- **Status:** Active 82.31%, Terminated 17.69%

### Page 2 - EMPLOYEES
- Employee detail table with filters
- Department, Location, Status slicers
- Search by Employee ID / Department

## 💡 Key Insights
1. **Engineering dominates** - 30% of total workforce is from Engineering.
2. **Gender diversity is balanced** - Almost 50-50 Male-Female ratio.
3. **High concentration in Ohio** - 81% employees are in Ohio only.
4. **Attrition is 17.69%** - 1 in 6 employees left, retention needs focus.
5. **Remote work is low** - Only 24.7% work remotely, 75.3% are at HQ.

## ▶️ How to Use
1. Download this repo
2. Open `HR_Analytics_Dashboard.pbix` in Power BI Desktop
3. Click on **OVERVIEW** and **EMPLOYEES** buttons to navigate
4. Use slicers to filter by Department / Location / Status

## Project File
Power BI dashboard:
HR_DASHBOARD.pbix

## Dashboard Screenshots
### Overview 
![HR Overview](OVERVIEW.png)

### Employee Analysis
![Employee Analysis](EMPLOYEE.png)



