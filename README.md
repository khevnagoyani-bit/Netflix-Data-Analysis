
# 🎬 Netflix Dataset Cleaning and Analysis Project

## 📌 1. Project Introduction

This project is about **Netflix Dataset Cleaning and Data Analysis** using Microsoft Excel.

The main purpose of this project is to learn how to clean raw data, identify missing values, remove duplicate records, correct spelling differences, format dates and numbers, and analyze useful information from a dataset.

This project helps us understand the basic concepts of Data Cleaning and Data Analysis.

---

## 🎯 2. Project Objectives

The main objectives of this project are:

- To download a free dataset from Kaggle.
- To understand the structure of the dataset.
- To identify and remove duplicate records.
- To find and fix blank or missing cells.
- To check and correct spelling differences.
- To make date and number formats consistent.
- To create five analytical questions.
- To use Excel formulas to find answers.
- To prepare a clean dataset for further analysis.

---

## 📂 3. Dataset Information

| Details | Information |
|---|---|
| Dataset Name | Netflix Movies and TV Shows |
| Dataset Source | Kaggle |
| Total Records | 8,807 |
| Total Columns | 12 |
| File Format | CSV / Excel |
| Software Used | Microsoft Excel |
| Project Type | Data Cleaning and Analysis |

### 🔗 Dataset Download Link

https://www.kaggle.com/datasets/shivamb/netflix-shows

---

## 📖 4. Dataset Description

The Netflix dataset contains information about movies and TV shows available on Netflix.

It includes the title, director, cast, country, date added, release year, rating, duration, genre and description of each title.

The dataset contains 8,807 records and 12 columns.

It helps us understand Netflix content based on different countries, years, genres and content types.

This dataset is useful for learning data cleaning, data organization and basic data analysis.

---

## 📋 5. Dataset Columns Explanation

The dataset contains the following 12 columns:

| No. | Column Name | Description |
|---|---|---|
| 1 | show_id | Unique ID of each title |
| 2 | type | Movie or TV Show |
| 3 | title | Name of the movie or show |
| 4 | director | Director's name |
| 5 | cast | Actors and actresses |
| 6 | country | Country of production |
| 7 | date_added | Date added to Netflix |
| 8 | release_year | Year of release |
| 9 | rating | Content rating |
| 10 | duration | Movie duration or TV show seasons |
| 11 | listed_in | Genre or category |
| 12 | description | Short description of the title |

---

## 🧹 6. Data Cleaning Process

Data Cleaning means finding and correcting errors in a dataset to make it more accurate and organized.

I performed the following cleaning activities using Microsoft Excel.

### Step 1: Remove Duplicate Records

**What is a Duplicate?**

A duplicate record means the same data is repeated more than once.

**How I checked it:**
1. Opened the Netflix Dataset in Excel.
2. Selected the dataset.
3. Opened the Data tab.
4. Selected Remove Duplicates.
5. Checked all columns.

**Result:** The full-row duplicate check showed 0 duplicate records.

### Step 2: Fix Blank Cells

**What are Blank Cells?**

Blank cells are empty cells that do not contain any information.

**How I checked them:**
1. Opened the filter option.
2. Selected the required column.
3. Checked the blank values.
4. Used "Not Available" for missing information where appropriate.

**Purpose:** To make missing information easier to identify.

### Step 3: Correct Spelling Differences

**What is Spelling Correction?**

Sometimes the same word can be written in different ways. This can create problems during data analysis.

**How I checked it:**
1. Checked the Country column.
2. Checked the Type column.
3. Checked the Rating column.
4. Checked the Genre column.
5. Reviewed inconsistent text values.

**Purpose:** To maintain consistency in the dataset.

### Step 4: Standardize Date Format

**What is Date Formatting?**

Date formatting means displaying dates in a consistent format.

**Changes made:**
- Selected the date_added column.
- Opened Format Cells.
- Selected Date format.
- Used DD-MM-YYYY format for valid date values.

**Purpose:** To make dates easier to read and understand.

### Step 5: Standardize Number Format

**What is Number Formatting?**

Number formatting means displaying numerical values in a consistent way.

**Changes made:**
- Selected the release_year column.
- Opened Format Cells.
- Selected Number.
- Set Decimal Places to 0.

**Purpose:** To display release years without decimal values.

---

## 📊 7. Data Analysis – Five Questions

After cleaning the dataset, I prepared five questions to understand the Netflix data.

### Q1. How many movies and TV shows are available on Netflix?

**Excel Formula:**

`=COUNTA('Netflix Dataset'!C2:C8808)`

**Answer:** 8,807 Titles.

### Q2. Which country has the highest number of Netflix titles?

**Answer:** United States.

**Count:** 3,690 titles.

The Country column contains multiple countries in some cells. Therefore, country names need to be separated and counted correctly before comparing them.

### Q3. Which year has the highest number of movie releases?

**Excel Formula for 2017:**

`=COUNTIFS('Netflix Dataset'!B2:B8808,"Movie",'Netflix Dataset'!H2:H8808,2017)`

**Excel Formula for 2018:**

`=COUNTIFS('Netflix Dataset'!B2:B8808,"Movie",'Netflix Dataset'!H2:H8808,2018)`

**Answer:**
- 2017 – 767 Movies
- 2018 – 767 Movies

Both years have the highest number of movie releases.

### Q4. What is the most common genre on Netflix?

**Answer:** International Movies.

**Count:** 2,752 entries.

The Genre column contains multiple genres in some cells. To find the most common genre, the individual genre names must be separated and counted.

### Q5. Which type is more common on Netflix: Movies or TV Shows?

**Excel Formula for Movies:**

`=COUNTIF('Netflix Dataset'!B2:B8808,"Movie")`

**Excel Formula for TV Shows:**

`=COUNTIF('Netflix Dataset'!B2:B8808,"TV Show")`

**Results:**
- Movies – 6,131
- TV Shows – 2,676

**Answer:** Movies are more common on Netflix.

---

## 🛠️ 8. Tools and Technologies Used

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning and analysis |
| Kaggle | Dataset downloading |
| GitHub | Project storage and documentation |

---

## 📁 9. Project Files

The repository contains the following project files:

1. `Netflix_Dataset_Final.xlsx` – Excel workbook containing the dataset and analysis.
2. `Netflix_Dataset_Cleaning_Final_Report.docx` – Final project report.

---

## 📸 10. Project Screenshots

Add your actual project screenshots below:

### Before Data Cleaning
Insert the original dataset screenshot here.

### After Data Cleaning
Insert the cleaned dataset screenshot here.

### Data Analysis
Insert screenshots of your Excel questions, formulas and answers here.

---

## 📚 11. What I Learned

Through this project, I learned:

- How to download datasets from Kaggle.
- How to work with large datasets in Excel.
- How to remove duplicate records.
- How to identify and handle missing values.
- How to check spelling differences.
- How to format dates and numbers.
- How to use Excel formulas such as COUNTA, COUNTIF and COUNTIFS.
- How to prepare questions and analyze data.
- How to upload and document a project on GitHub.

---

## 📝 12. Conclusion

This project helped me understand the importance of Data Cleaning and Data Analysis.

By using Microsoft Excel, I learned how to organize raw data, handle missing information, check duplicate records, standardize formats and find useful insights.

The Netflix dataset provided a practical example of how data can be cleaned and analyzed.

This project improved my basic Excel skills and helped me understand the fundamentals of data processing and analysis.

---

**Project Name:** Netflix Dataset Cleaning and Analysis

**Subject:** Data Processing and Analysis

**Dataset Source:** Kaggle

**Created For:** College Academic Project
