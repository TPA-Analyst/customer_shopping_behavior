# Data Analytics Project

## Overview

This project demonstrates an end-to-end **data analytics workflow**, from data loading and exploration in Python to SQL analysis, visualization, reporting, and presentation.

The project uses **Python for data preparation and EDA, SQL Server for data analysis, and Power BI for interactive dashboard development**. The final insights are summarized in a report and presentation created with Gamma.

## Dataset

The dataset contains business-related records used to analyze trends, performance, and key metrics.

The dataset was:

* Loaded and explored using Python
* Cleaned and prepared for analysis
* Imported into SQL Server for querying
* Connected to Power BI for visualization

## Tools

| Tool                | Purpose                                                     |
| ------------------- | ----------------------------------------------------------- |
| **Python**          | Data loading, cleaning, and Exploratory Data Analysis (EDA) |
| **Pandas**          | Data manipulation and preparation                           |
| **SQL Server**      | Data storage and SQL-based analysis                         |
| **Power BI**        | Interactive dashboard and data visualization                |
| **Gamma**           | Project presentation                                        |
| **Microsoft Excel** | Supporting data review and analysis                         |

## Project Steps

### 1. Data Loading

* Imported the dataset into Python using Pandas.
* Reviewed the dataset structure, columns, data types, and basic statistics.

### 2. Exploratory Data Analysis

* Analyzed distributions and trends.
* Identified missing values and potential data quality issues.
* Examined relationships between important variables.
* Generated insights to guide further analysis.

### 3. Data Cleaning

* Handled missing and inconsistent values.
* Removed duplicate records where necessary.
* Corrected data types and formatting.
* Prepared the dataset for SQL analysis and visualization.

### 4. SQL Analysis

The cleaned dataset was imported into **SQL Server**.

SQL queries were used to:

* Calculate key performance metrics
* Aggregate data by relevant categories
* Identify trends and patterns
* Compare business performance across different dimensions
* Answer key business questions

### 5. Power BI Dashboard

The analyzed data was connected to Power BI to create an interactive dashboard.

The dashboard includes:

* KPI cards
* Trend analysis
* Category comparisons
* Interactive filters and slicers
* Charts and visualizations highlighting key insights

### 6. Report & Presentation

The key findings and recommendations were summarized in a project report.

A **Gamma presentation** was also created to communicate the analysis, insights, and business recommendations in a concise and visual format.

## Dashboard

The Power BI dashboard provides an interactive overview of the most important business metrics and trends.

**Key features:**

* Executive-level KPI overview
* Time-based performance analysis
* Category and segment comparisons
* Interactive filtering
* Data-driven insights for decision-making

> My Power BI dashboard:
> <img width="1416" height="795" alt="Screenshot 2026-08-17 121004" src="https://github.com/user-attachments/assets/3e630108-c81f-4505-9c86-8674f1d0022e" />


## Results

The project demonstrates the ability to:

* Transform raw data into analysis-ready datasets
* Perform EDA and identify data quality issues
* Write SQL queries to extract meaningful insights
* Build an interactive Power BI dashboard
* Communicate analytical findings through reports and presentations
* Translate data into actionable business insights

## How to Run

### Python

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

3. Open the Python/Jupyter Notebook.
4. Update the dataset path if necessary.
5. Run the notebook from start to finish.

### SQL Server

1. Open SQL Server Management Studio (SSMS).
2. Create or select the project database.
3. Import the cleaned dataset.
4. Run the SQL scripts included in the `SQL` folder.

### Power BI

1. Open the `.pbix` file.
2. Update the data source if required.
3. Refresh the dataset.
4. Explore the interactive dashboard.

## Project Structure

```text
Data-Analytics-Project/
│
├── data/
│   ├── raw/
│   └── cleaned/
│
├── python/
│   └── EDA_and_Data_Cleaning.ipynb
│
├── sql/
│   └── analysis_queries.sql
│
├── powerbi/
│   └── dashboard.pbix
│
├── report/
│   └── analysis_report.pdf
│
├── presentation/
│   └── project_presentation.pdf
│
└── README.md
```

## Key Skills Demonstrated
**Python · Pandas · EDA · Data Cleaning · SQL · SQL Server · Power BI · Data Visualization · Business Analysis · Data Storytelling**

