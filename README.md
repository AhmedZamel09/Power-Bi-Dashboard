# 📊 Data Jobs Dashboard – README

## 🔎 Overview
The **Data Jobs Dashboard** provides an interactive exploration of the global data-related job market.  
It highlights key job roles (Data Analyst, Data Scientist, Data Engineer, ML Engineer, etc.) and compares them across salary, job availability, rating, work-from-home %, degree requirements, and more.

---

## 🧠 Skills Demonstrated in This Project

### 🔹 Power BI Skills
- Data modeling & relationship building  
- Creating DAX measures (salary metrics, job counts, percentages)  
- Designing KPI cards and custom visuals  
- Drill-through pages and advanced interactivity  
- Slicers, filters, and page-level interactions  
- Map visuals with geographic coordinates  
- Treemap, donut charts, scatter plots, gauges  

### 🔹 Data Analysis Skills
- Salary and compensation analysis  
- Job market demand analysis  
- Identifying trends by month and geography  
- Comparing multiple job titles across metrics  

### 🔹 Data Preparation Skills
- Cleaning & transforming raw job listings data  
- Standardizing job titles and job platforms  
- Fixing missing values (degree fields, salary ranges)  
- Creating aggregated job counts  

### 🔹 General Skills
- Dashboard UI design  
- Analytical storytelling  
- Documentation & presentation  
- Market-level insight extraction  

---

## 🎯 Objectives
This dashboard aims to:

- Compare **yearly** and **hourly** salary across data job roles  
- Track **monthly job posting trends**  
- Visualize global job distribution  
- Show differences in:
  - Work-from-home opportunities  
  - Degree requirements  
  - Job schedule types  
  - Job platforms  
- Provide drill-through details for each job role  

---

## 🗂️ Data Sources
- Job listings dataset scraped from multiple platforms  
- Example fields include:
  - `job_title`, `job_title_short`  
  - `yearly_salary`, `hourly_salary`  
  - `rating`  
  - `job_count`, `month`  
  - `latitude`, `longitude`  
  - `job_via`  
  - `job_schedule_type`  
  - `work_from_home`, `degree_mentioned`  

---

## 🖥️ Dashboard Pages

### **1️⃣ Main Dashboard – Data Jobs Overview**
![Dashboard Page 1](/images/Main_page.png)
#### KPIs:
- Job Count: ~479K  
- Average Rating: ★★★★☆  
- Median Yearly Salary: ~$113K  
- Median Hourly Salary: ~$47.62  

#### Visuals Included:
- Job Count by Month (line chart)  
- Salary Scatter Plot (yearly vs hourly)  
- Job Count by Job Title (bar chart)  
- Detailed Table with salary + count metrics  
- Drill-through button  

---

### **2️⃣ Drill-Through Page – Example: Data Scientist**
![Dashboard Page 2](/images/Drill_through.png)
- Salary Gauges (Hourly + Yearly)  
- Work From Home %  
- Degree requirement %  
- Global job map  
- Job platforms chart  
- Job schedule type treemap  

---

## 🧮 Key Measures (DAX Examples)

```DAX
Total Jobs = COUNTROWS('Jobs')

Median Yearly Salary = MEDIAN('Jobs'[yearly_salary])

Median Hourly Salary = MEDIAN('Jobs'[hourly_salary])

Average Rating = AVERAGE('Jobs'[rating])
