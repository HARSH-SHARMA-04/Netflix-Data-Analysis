# 🎬 Netflix Data Analysis

## 📌 Project Overview

This project performs Exploratory Data Analysis (EDA) on Netflix's content catalog to uncover valuable insights about movies and TV shows available on the platform.

The analysis focuses on content distribution, growth trends, genre popularity, ratings, durations, and country-wise availability. The goal is to demonstrate practical data analysis skills using Python and generate meaningful business insights from real-world streaming data. :contentReference[oaicite:0]{index=0}

---

## 🎯 Objectives

- Analyze Movies vs TV Shows distribution  
- Identify content growth trends over time  
- Discover top countries producing Netflix content  
- Explore most popular genres/categories  
- Study ratings and maturity classifications  
- Analyze movie durations and TV show seasons  
- Perform data cleaning and preprocessing  
- Create insightful visualizations  

---

## 🗂️ Dataset Information

**Dataset Name:** Netflix Titles Dataset  
**Format:** CSV File  
**Records:** Movies and TV Shows listed on Netflix  

### Key Columns:

- Title  
- Type (Movie / TV Show)  
- Director  
- Cast  
- Country  
- Date Added  
- Release Year  
- Rating  
- Duration  
- Listed In (Genre)  
- Description  

---

## 🛠️ Tools & Technologies Used

### Language:
- Python 🐍

### Libraries:

- `pandas` → Data manipulation  
- `numpy` → Numerical computing  
- `matplotlib` → Data visualization  
- `seaborn` → Statistical charts  
- `plotly` *(optional)* → Interactive graphs  
- `jupyter notebook` → Development environment  

---

## 🧹 Data Cleaning & Preprocessing

Performed the following preprocessing steps:

- Handled missing/null values  
- Converted `date_added` to datetime format  
- Cleaned inconsistent text values  
- Processed multi-value columns (Genre, Country)  
- Removed duplicate records  
- Standardized column formats  

---

## 📊 Exploratory Data Analysis (EDA)

### Analysis Performed:

- Movies vs TV Shows distribution  
- Content added each year  
- Release year trends  
- Top contributing countries  
- Popular genres on Netflix  
- Rating category distribution  
- Movie duration trends  
- TV Show season patterns  

---

## 📈 Key Insights

✅ Netflix has more **Movies** than TV Shows  
✅ Rapid content growth started after **2015**  
✅ **United States** contributes highest content volume  
✅ Drama and International genres dominate catalog  
✅ Most movies are between **80–120 mins**  
✅ Most TV Shows have **1–2 seasons**  
✅ Netflix expanded global content significantly in recent years  

---

## 📌 Business Insights

- Increase investment in high-performing genres  
- Expand localized content in growing countries  
- Use ratings data for audience segmentation  
- Promote binge-worthy multi-season shows  
- Analyze underrepresented categories for growth opportunities  

---

## 🚀 How to Run This Project

```bash
# Clone repository
git clone <your-repo-link>

# Install required libraries
pip install pandas numpy matplotlib seaborn

# Open notebook
jupyter notebook Netflix_data_analysis.ipynb
