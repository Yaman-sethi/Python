
# Google Play Store Data Analysis using Python

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) and Feature Engineering of the Google Play Store dataset using Python.

The objective is to understand the distribution of applications across different categories, analyse app-related attributes, clean raw data, and identify patterns in the application marketplace.

## Dataset Information
- Original Records: 10,841
- Original Columns: 13
- Final Records after cleaning and duplicate removal: 9,659
- Final Columns: 16

Dataset Source:
https://github.com/krishnaik06/playstore-Dataset

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

### 1. Data Collection
- Imported the Google Play Store dataset.
- Loaded the dataset using Pandas.
- Examined its structure, dimensions, and data types.

### 2. Data Cleaning
- Identified missing values.
- Removed an invalid record.
- Converted Reviews into integer format.
- Cleaned Size values and converted them into numeric format.
- Removed special characters from Installs and Price columns.
- Converted Installs and Price into appropriate numeric data types.
- Converted Last Updated into datetime format.
- Identified and removed duplicate application records.

### 3. Feature Engineering
Extracted three additional features from the Last Updated column:
- Day
- Month
- Year

### 4. Exploratory Data Analysis (EDA)
Performed:
- Univariate analysis of numerical features.
- Analysis of categorical variables.
- Distribution analysis using KDE plots.
- Category-wise application count analysis.
- Pie chart visualisation.
- Top 10 app category analysis using bar charts.

## Key Insights

1. Family is the most common app category, with 1,832 applications.
2. Games is the second-largest category, with 959 applications.
3. Tools ranks third, with 827 applications.
4. Beauty has the lowest number of applications, with 53 records.
5. The dataset contained 1,181 duplicate app records before deduplication.
6. Numerical features such as Reviews, Size, Installs, and Price show right-skewed distributions in the notebook's analysis.


## How to Run the Project

1. Clone this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Run the notebook cells sequentially.

Install dependencies: 

pip install pandas numpy matplotlib seaborn jupyter

## Conclusion

This project demonstrates practical experience in Python-based data cleaning, data preprocessing, feature engineering, exploratory data analysis, and data visualisation.

It provides insights into Google Play Store application distribution and helps understand the structure and characteristics of app marketplace data.
