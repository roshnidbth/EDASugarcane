# Sugarcane Production EDA

This project performs **Exploratory Data Analysis (EDA)** on a global sugarcane production dataset to understand production patterns, yield efficiency, acreage distribution, and regional trends across countries and continents.

---

## Objectives
- Analyze sugarcane production by country and continent
- Clean and standardize numeric data with mixed formats
- Handle missing values and inconsistent columns
- Perform univariate and multivariate analysis
- Identify outliers and dominant producers
- Visualize distributions and relationships between variables

---

## Dataset
The dataset contains country-wise sugarcane production statistics, including:
- Country
- Continent
- Production (Tons)
- Production per Person (Kg)
- Acreage (Hectare)
- Yield (Kg/Hectare)

> Note: The dataset contained mixed numeric formats (US and European), which were handled using custom parsing logic to prevent data corruption.

---

## Project Structure
Sugarcane-Production-EDA/
│
├── notebooks/
│ └── sugarcane_eda.ipynb
│
├── data/
│ └── sugarcane.csv
│
├── .gitignore
├── README.md
└── requirements.txt
---

## Data Cleaning Steps
- Removed unnecessary index columns
- Converted numeric columns with mixed separators (`,` and `.`)
- Handled missing values by removing non-informative rows
- Standardized column names for consistency
- Verified data types after cleaning

---

## Analysis Performed
- Univariate analysis of production, yield, and acreage
- Continent-wise country count analysis
- Distribution analysis using histograms and KDE plots
- Outlier detection using boxplots
- Correlation analysis between production variables
- Ranking of top-producing and high-yield countries

---

## Key Insights
- Sugarcane production is highly right-skewed due to a few dominant producers
- Acreage has a strong relationship with total production
- Yield distribution is relatively stable compared to production
- Africa has the highest number of producing countries but lower average output
- Top producers act as structural outliers rather than data errors

---

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## How to Run the Project
```bash
pip install -r requirements.txt
jupyter notebook
