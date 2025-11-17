Project 2 – Air Pollution Data Cleaning & Visualization
Author: Hang Xu
Course: BIOSTAT 721
Date: November 17, 2025

File included
final project 2.Rproj
Project 2 document.Rmd
Project-2-document.docx      ← knitted Word output
AQ_2018.csv
AQ_2019.csv
AQ_2020.csv
coding.docx
README.md                    ← (this file)

Overview
This project processes daily air quality measurements (CO, O3, PM2.5) from the EPA monitoring station at RDU Airport for the years 2018–2020.
A function is written to clean the data, fix date formats, remove duplicates, correct negative values, and compute daily averages.
Processed datasets are merged and used to create two required plots:
Monthly Average CO & O3 Across 3 Years (with 95% CI error bands)
Monthly PM2.5 Trends by Year
The analysis is implemented in an RMarkdown (.Rmd) document that knits to a Word file.

Function Summary
The project uses a custom function process_air() which performs:
Variable renaming
Date formatting
Duplicate removal
Negative value correction
Daily averaging
This ensures all datasets are cleaned consistently before merging.
Plots Generated
Figure 1: Monthly CO & O3 (2018–2020), with 95% confidence intervals
Figure 2: Monthly PM2.5 levels by months each year
Both plots follow academic formatting with labeled axes, titles, and color coding.
