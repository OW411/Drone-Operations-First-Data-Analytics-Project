# Drone Operations Data Analysis Project

## Project Overview

This project is an exploratory data analysis of a drone service operations using Python, Pandas and Matplotlib.

The aim was to analyse a mock dataset of drone jobs, identify patterns in service demand and quoted job values and explore how data could be used to understand and manage business operations.

I completed this project as the final capstone of my introductory pandas learning roadmap, applying the skills I had developed throug a series of smaller exercises.

## Technology Used
1. Python - Data processing and analysis
2. Pandas - Data cleaning, manipulation and aggregation
3. Matplotlib - Data visualisation
4. Jupyter Notebook - Interactive analysis and documentation
5. VS Code/ Ubuntu WSL - Development environment

## Dataset
The project uses two synthetic CSV datasets containing drone job records from Q1 and Q2 of 2026.
The datasets include information about:
1. Drone service types
2. Job statuses and priorities
3. Quoted job amounts (AUD)
4. Job request and scheduled dates
5. Assigned pilots and site identifiers

The datasets contain intentional inconsistencies to practise real-world data cleaning.
Note: The dataset is fictional and does not represent any actual financial results.

## Methodology
1. Data preparation - import and concatenated the two quarterly CSV files using Pandas, and then cleaned the dataset by addressing missing values, duplicate records, inconsistent category names and data types.
2. Data Analysis - used filtering, grouping and aggregation to investigation: the frequency of different drone services, total and average quoted job values, differences in quoted values between services, job status distributions, jobs requiring further attention and created a custom urgency classification using functions and pandas to categorse jobs based on their status and priority.
3. Data Visualisation - created three visualisations using Matplotlib including: jobs by service (bar chart), job status distribution (pie chart) and quatoed job value distribution (histogram).

## Key Findings
The cleaned dataset produced the following results:
1. 35 job records were included in the final analysis.
2. The combined quoted job value was $99,280 AUD.
3. The average quoted job value was approximately $2,836 AUD.
4. 6 ongoing jobs were identified by the urgency filtering logic as requiring attention.
These findings demonstrate how relatively simple data analysis techniques can provide useful information about service activity, job values and operational priorities.

## Limitations
The dataset contains inconsistent date formats, including ambiguous day/month ordering. These inconsistencies prevented reliable date-based analysis, so temporal trends were excluded from the final findings.
Additionally, quoted job values do not necessarily represent completed sales or revenue received.
Because the dataset is synthetic and relatively small, its results should be treated as a demonstration of analytical techniques rather than real business insights.

## Running the project
1. Download or clone this repository.
2. Install the required Python packages:
    pip install -r requirements.txt
3. Open first_data_analysis_project.ipynb in Jupyter Notebook or VS Code.
4. Ensure the source CSV files are available in the data/ folder.
5. Run the notebook cells in order.

## What I learned
This project helped me develop a better understand of the fundementals of a data analysis workflow, from importing and cleaning raw data to extracting insights and presenting results visually. It also taught me the importance of checking the quality of data, choosing appropriate and relevant statistical and analysis methods and ensuring conclusions are support by the underlying data.
My next learning goal is to build on these foundations through SQL and more advance python and data analysis projects.