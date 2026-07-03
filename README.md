# 💉 Global Vaccination Data Analysis

An end-to-end Data Analytics project that analyzes global vaccination coverage, disease incidence, reported cases, vaccine introduction, and vaccination schedules using **Python, MySQL, SQL, and Power BI**.

---

# 📌 Project Overview

Vaccination plays a vital role in preventing infectious diseases worldwide. This project analyzes WHO vaccination datasets to understand vaccination trends, disease incidence, vaccine coverage, and public health insights across different countries and WHO regions.

The project demonstrates the complete Data Analytics lifecycle:

- Data Collection
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Database Design using MySQL
- SQL Analysis
- Interactive Dashboard using Power BI

---

# 🎯 Objectives

- Analyze global vaccination coverage over time.
- Identify countries with the highest vaccination coverage.
- Study disease incidence across countries.
- Analyze reported disease cases.
- Compare vaccination coverage across WHO regions.
- Store cleaned data in MySQL.
- Perform SQL-based analysis.
- Build an interactive Power BI dashboard.

---

# 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- MySQL
- SQLAlchemy
- MySQL Connector
- Power BI
- Jupyter Notebook

---

# 📂 Project Structure

```
Vaccination-Data-Analysis/
│
├── data/
│
├── cleaned_data/
│   ├── coverage_cleaned.csv
│   ├── incidence_cleaned.csv
│   ├── reported_cleaned.csv
│   ├── introduction_cleaned.csv
│   └── schedule_cleaned.csv
│
├── notebooks/
│   ├── 01_Data_Cleaning.ipynb
│   ├── 02_Exploratory_Data_Analysis.ipynb
│   ├── 03_MySQL_Database.ipynb
│   └── 04_SQL_Analysis.ipynb
│
├── sql/
│   ├── create_database.sql
│   └── analysis_queries.sql
│
├── powerbi/
│   └── Vaccination_Dashboard.pbix
│
├── report/
│   ├── data_dictionary.md
│   └── Project_Report.pdf
│
├── images/
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

# 📊 Datasets Used

The project uses five WHO vaccination datasets:

1. Vaccination Coverage
2. Disease Incidence
3. Reported Disease Cases
4. Vaccine Introduction
5. Vaccination Schedule

---

# 🧹 Data Cleaning

The following preprocessing steps were performed:

- Removed duplicate records
- Checked missing values
- Verified data types
- Standardized column names
- Exported cleaned datasets as CSV files

---

# 📈 Exploratory Data Analysis

The project includes:

- Dataset Overview
- Statistical Summary
- Missing Value Analysis
- Vaccination Coverage Trend
- Top 10 Countries by Vaccination Coverage
- Top Vaccines by Coverage
- Disease Incidence Analysis
- Reported Disease Cases Analysis
- Vaccination Coverage vs Disease Incidence
- WHO Region Analysis

---

# 🗄️ MySQL Database

Created database:

```
vaccination_db
```

Imported all cleaned datasets into MySQL.

Tables:

- coverage
- incidence
- reported_cases
- vaccine_introduction
- vaccine_schedule

---

# 💻 SQL Analysis

SQL queries performed include:

- Total Records
- Top Countries by Vaccination Coverage
- Vaccination Coverage by Year
- Top Diseases by Reported Cases
- Countries with Highest Disease Incidence
- Vaccination Coverage by WHO Region
- Vaccine Introduction Analysis
- Top Vaccines by Coverage

---

# 📊 Power BI Dashboard

The Power BI dashboard contains:

### Dashboard 1
Executive Overview

- Total Countries
- Average Coverage
- Average Disease Incidence
- Total Reported Cases

### Dashboard 2
Vaccination Analysis

- Vaccination Trend
- Top Countries by Coverage
- Top Vaccines
- Coverage Distribution

### Dashboard 3
Disease Analysis

- Disease Trend
- Top Diseases
- Top Countries by Disease Incidence
- WHO Region Distribution
- Map Visualization

---

# 📷 Dashboard Screenshots

Add screenshots here after exporting them from Power BI.

Example:

```
images/
│
├── dashboard1.png
├── dashboard2.png
└── dashboard3.png
```

Then include:

```markdown
## Dashboard 1

![Dashboard 1](images/dashboard1.png)

## Dashboard 2

![Dashboard 2](images/dashboard2.png)

## Dashboard 3

![Dashboard 3](images/dashboard3.png)
```

---

# 🚀 How to Run the Project

## Clone Repository

```bash
git clone https://github.com/yourusername/Vaccination-Data-Analysis.git
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run Jupyter Notebook

```bash
jupyter notebook
```

---

## MySQL

Create database:

```sql
CREATE DATABASE vaccination_db;
```

Run the SQL scripts inside the **sql/** folder.

---

## Open Power BI

Open:

```
Vaccination_Dashboard.pbix
```

---

# 📌 Key Insights

- Vaccination coverage has improved globally over time.
- European countries generally maintain the highest vaccination coverage.
- African countries exhibit comparatively lower vaccination coverage.
- Higher vaccination coverage is generally associated with lower disease incidence.
- Disease incidence varies significantly across countries and WHO regions.

---

# 📚 Skills Demonstrated

- Data Cleaning
- Data Wrangling
- Exploratory Data Analysis
- SQL
- Database Design
- Power BI Dashboard Development
- Data Visualization
- Business Insights
- End-to-End Data Analytics Workflow

---

# 👩‍💻 Author

**Ramya Kulkarni**

LinkedIn: *https://www.linkedin.com/in/ramya-kulkarni-593998253/*

GitHub: *https://github.com/rockramya*


# ⭐ If you found this project useful, please consider giving it a star!