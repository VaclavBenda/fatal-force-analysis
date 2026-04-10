# Fatal Force Analysis

---

## Preview

<h3>Number of Police Killings Over Time</h3>
<img src="assets/police_killings_over_time.png" alt="Police killings over time graph">

<h3>Average Poverty Rate by US State</h3>
<img src="assets/poverty_rate_by_state.png" alt="Poverty rate by state graph">

<h3>Poverty Rate vs High School Graduation Rate</h3>
<img src="assets/poverty_vs_graduation.png" alt="Poverty vs graduation graph">

---

## Overview

This project is an exploratory data analysis of fatal police shootings in the United States using data from The Washington Post together with several demographic and socieoeconomic datasets.

The analysis combines information about police shootings with state and city level data related to:
- household income
- poverty rate
- high school graduation rate
- racial composition

The goal of this project was to explore patterns in the data and examine how police killings vary across:
- time
- states
- cities
- age groups
- gender
- race
- socioeconomic indicators

---

## Questions Explored

- How do poverty rates differ across US states?
- How do high school graduation rates differ across states?
- Is there a relationship between poverty rate and graduation rate?
- How does racial composition vary by state?
- What is the racial distribution of victims in the dataset?
- Were most victims recorded as armed or unarmed?
- What does the age distribution of victims look like?
- Which cities recorded the highest number of cases?
- Which states recorded the highest number of cases?
- Did the number of police killings change over time?

---

## Key Insights

- Poverty rates and high school graduation rates showed a clear negative relationship.
- The number of recorded police killings varied noticeably across states and cities.
- Most victims in the dataset were male.
- Most cases were recorded as involving armed individuals while unarmed and unknown cases formed a much smaller share.
- The age distribution was concentrated mostly among younger and middle aged adults.
- The racial distribution of victims differed across the top cities in the dataset.
- Monthly totals fluctuated over time but the overall trend appeared relatively stable within the covered period.

---

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

---

## Data Cleaning and Preparation

Before starting the analysis I cleaned and prepared the datasets by:

- handling missing values in multiple datasets
- converting numeric columns from strings to proper numeric types
- converting the date column to datetime format
- replacing missing categorical values such as race, armed status and flee status
- grouping and aggregating state level and city level data
- merging datasets to compare poverty and graduation rates
- mapping abbreviated race labels to readable category names

---

## Dataset

This project uses fatal police shooting data from The Washington Post together with additional demographic datasets.

The files included in the project are:
- `Deaths_by_Police_US.csv`
- `Median_Household_Income_2015.csv`
- `Pct_People_Below_Poverty_Level.csv`
- `Pct_Over_25_Completed_High_School.csv`
- `Share_of_Race_By_City.csv`

These datasets were used to compare police shooting data with income, poverty, education and race related statistics.

---

## Project Structure
```bash
fatal-force-analysis/
│
├── Fatal_Force.ipynb
├── Deaths_by_Police_US.csv
├── Median_Household_Income_2015.csv
├── Pct_People_Below_Poverty_Level.csv
├── Pct_Over_25_Completed_High_School.csv
├── Share_of_Race_By_City.csv
├── requirements.txt
├── .gitignore
├── assets/
│   ├── police_killings_over_time.png
│   ├── poverty_rate_by_state.png
│   └── poverty_vs_graduation.png
└── README.md
```

---

## How to Run
1. Clone this repository
```bash
git clone https://github.com/VaclavBenda/fatal-force-analysis.git
cd fatal-force-analysis
```
2. Install the required libraries
```bash
pip install -r requirements.txt
```
3. Open the notebook
```bash
jupyter notebook
```
4. Run the cells in order

---

## What I Practiced

Through this project I practiced:
- cleaning and preparing multiple real word datasets
- handling missing values and inconsistent data types
- grouping and aggregating data with pandas
- merging datasets for comparative analysis
- building visualizations with Matplotlib, Seaborn and Plotly
- interpreting patterns in sensitive real world data carefully
- writing cleaner conclusions based on exploratory analysis

---

## Conclusion
My biggest takeaway from this project is that data can reveal important patterns but it cannot explain everything on its own.
The charts highlight differences across states, cities, age groups and racial groups but stronger conclusions would require additional context such as population size, local policing practices and socioeconomic conditions.
Overall this project was a valuable way to practice data cleaning, combining datasets, building visualizations and interpreting a sensitive real world topic carefully.