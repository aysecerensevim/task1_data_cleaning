# task1_data_cleaning
Task 1 - Data Cleaning and Preprocessing using Excel
# Task 1 Progress Report – Data Cleaning and Preprocessing

## Internship Setup and Initial Planning

At the beginning of the internship, I reviewed the Task 1 PDF and understood that the objective was to clean and preprocess a raw dataset containing missing values, duplicates, and inconsistent formatting. The deliverables required were a cleaned dataset and a short summary of the performed changes. 

Since I already had experience with Excel and R, I decided to complete the task using Excel instead of Python. The task guidelines allowed the use of either Excel or Python (Pandas). 

# GitHub Repository Setup

I created my first GitHub account and started building my portfolio for the internship tasks.

Then, I created a public repository for Task 1 with the following details:

- Repository Name: task1_data_cleaning
- Description: Task 1 - Data Cleaning and Preprocessing using Excel

I also enabled the README file option to document the project properly.

# Dataset Selection

The task PDF suggested several Kaggle datasets, including:

- Customer Personality Analysis
- Medical Appointment No Shows
- Mall Customer Segmentation Data
- Netflix Movies and TV Shows
- Sales Data

After evaluating the options, I selected the Netflix Movies and TV Shows dataset because:

- it is suitable for beginner-level data cleaning,
- it contains real-world inconsistencies and missing values,
- it is portfolio-friendly,
- and it can later be expanded into SQL, Power BI, or Python projects.

I downloaded the dataset file:
netflix_titles.csv

# Importing the Dataset into Excel

When I first opened the CSV file in Excel, all the data appeared in a single column because the CSV delimiter was not automatically recognized.

To fix this issue, I performed the following steps:

1. Selected Column A.
2. Opened:
   Data → Text to Columns
3. Chose:
   Delimited
4. Selected:
   Comma as the delimiter.
5. Clicked:
   Finish

After completing these steps, the dataset was properly separated into columns. NB: I use a MacBook. 

The dataset contained the following columns:

- show_id
- type
- title
- director
- cast
- country
- date_added
- release_year
- rating
- duration
- listed_in
- description

# Duplicate Record Checking

As part of the data cleaning process, I checked the dataset for duplicate records.

Steps performed:

1. Selected the entire dataset.
2. Opened:
   Data → Remove Duplicates
3. Kept all columns selected.
4. Confirmed the operation.

Excel returned the message:

> “No duplicate values found.”

This confirmed that the dataset did not contain duplicate rows.

# Current Progress

Completed so far:

- Reviewed task requirements
- Created GitHub account
- Created Task 1 repository
- Selected and downloaded dataset from Kaggle
- Imported CSV correctly into Excel
- Structured dataset into columns
- Checked for duplicate values
- Confirmed no duplicate rows exist
