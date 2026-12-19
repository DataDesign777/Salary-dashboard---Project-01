# Salary dashboard

![Portfolio.gif](Gif_full_Dashboard.gif)

## Introduction
I've built an interactive Excel dashboard to analyze 2023 data job salaries across different countries, job schedules, and data roles. This tool helps job seekers explore which roles are actually available in their location and see what kind of compensation they can realistically expect. Along with the median pay the dashboard breaks down job counts and job posting platforms. As you can see above with just a few clicks you can get a quick snap shot of what your looking for.  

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

This Bar Chart above shows clearly and quickly which Science role has the highest salary as it is set from high to low. It also highlights the job title that has been filtered at that time.

### Country median salary - Map Chart  
<img width="610" height="442" alt="Gif_map" src="https://github.com/user-attachments/assets/289e93d6-0393-4e86-9677-aae76b170dc9" />  

In this chart you can hover over the different countries in the world and see the median salary per country. It also changes as you adjust the filters, in this way you can see median salary all over the world in one snapshot.  

## Formulas & Functions  

#### Median salary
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
Checks job title, country, schedule type, and excludes blank salaries. Utilizes MEDIAN() function with nested IF() statement to analyze an array. Making sure it is linked throughout all the other tables so that the validation later on would work properly.

#### Count of Job Schedule Type
```
=FILTER(J2#,(NOT(ISNUMBER(SEARCH("and",J2#))+ISNUMBER(SEARCH(",",J2#))))*(J2#<>0))
```
This Excel formula above employs the FILTER() function to exclude entries containing "and" or commas, and omit zero values, as displayed in picture below.  
<img width="254" height="99" alt="Screenshot 2026-12-18 051555" src="https://github.com/user-attachments/assets/585fb0aa-2cbe-4112-8fd5-800def9f62f2" />  

#### IF() equal to or not equal to
This IF() function gives the final direction before data validation. 
<img width="270" height="182" alt="Screenshot 2026-12-18 051532" src="https://github.com/user-attachments/assets/18e93a2e-4004-4909-9f04-4844184da42b" />  


## Data validation  

#### Enhanced Data Validation  
Implementing the filtered list as a data validation rule under the Job Title, Country, and Type option in the Data tab. It ensures that user input is restricted to predefined, validated schedule types. This makes sure that it's user friendly without any risk of incorrect entities.  
<img width="540" height="292" alt="Validation_gif" src="https://github.com/user-attachments/assets/868939cc-b55b-4aa7-9911-da7d9c17dcc0" />

## Conclusion

I created this dashboard to showcase insights into salary trends across various data-related job titles. This dashboard allows users to make informed decisions about their career paths. Exploring the functionalities to understand how location and job type influence salaries.
