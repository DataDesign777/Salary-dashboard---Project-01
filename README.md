# Salary dashboard
An extended overview on my first project

![Portfolio.gif](Gif_full_Dashboard.gif)

## Introduction
I built an interactive Excel dashboard to analyze 2023 data job salaries across different countries, job schedules, and data roles. This tool helps job seekers explore which roles are actually available in their location and see what kind of compensation they can realistically expect. Along with the median pay the dashboard breaks down job counts and job posting platforms. As you can see above with just a few clicks you can get a quick snap shot of what your looking for.  

### Dashboard File
My final dashboard is in [1_Salary_Dashboard.xlsx](1_Salary_Dashboard.xlsx).

### Excel Skills Used

The following Excel skills were utilized for analysis:

- **Charts**
- **Formulas and Functions**
- **Data Validation**

### Data Jobs Dataset

The dataset used for this project contains real-world data science job information from 2023. It includes detailed information on:

- **Job titles**
- **Salaries**
- **Locations**
- **Skills**

# Dashboard build

## Charts

### Data science salary - Bar chart  
<img width="1336" height="867" alt="1_Salary_Dashboard_Chart1" src="https://github.com/user-attachments/assets/ace9b234-3a65-48dd-8af0-4259bdda948b" />  
-  **Design choice:** Bar Chart, for the reason of layering all results on top of each other organized from highest to lowest. 
-  **Insights gained:** A quick insight which role earns the most, noticing senior roles are usually in the top rows.  

### Country median salary - Map Chart  
<img width="610" height="442" alt="Gif_map" src="https://github.com/user-attachments/assets/289e93d6-0393-4e86-9677-aae76b170dc9" />  
-  **Design choice:** Map Chart, color-coded map to visually differentiate salary levels across regions. Improved readability and immediate understanding of geographic salary trends.  
-  **Insights gained:** Enables quick grasp of global salary disparities and highlights high/low salary regions.  

## Formulas & Functions
```
=MEDIAN(
IF(
    (jobs[job_title_short]=A2)*
    (jobs[job_country]=country)*
    (ISNUMBER(SEARCH(type,jobs[job_schedule_type])))*
    (jobs[salary_year_avg]<>0),
    jobs[salary_year_avg]
)
)
```
### Why this formula and function? 
Checks job title, country, schedule type, and excludes blank salaries. Utilizes MEDIAN() function with nested IF() statement to analyze an array.

