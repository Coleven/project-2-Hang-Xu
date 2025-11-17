# Project 2 – Air Pollution Data Cleaning & Visualization  
**Author:** Hang Xu  
**Course:** BIOSTAT 721  
**Date:** November 17, 2025  

---

## **Files Included**
- `final project 2.Rproj`  
- `Project 2 document.Rmd`  
- `Project-2-document.docx` (knitted Word output)  
- `AQ_2018.csv`  
- `AQ_2019.csv`  
- `AQ_2020.csv`  
- `coding.docx`  
- `README.md` (this file)

---

## **Overview**
This project processes daily air quality measurements (CO, O3, PM2.5) from the EPA monitoring station at RDU Airport for 2018–2020.  
A custom function is written to:
- clean the data  
- fix date formats  
- remove duplicates  
- correct negative values  
- compute daily averages  

Processed datasets are merged and used to generate two plots:

1. **Monthly Average CO & O3 Across 2018–2020** (with 95% CI ribbons)  
2. **Monthly PM2.5 Trends by Year**  

All analysis is performed in R using an RMarkdown (`.Rmd`) file that knits to a Word document.

---

## **Function Summary**
The project includes a custom function `process_air()` that performs:
- variable renaming  
- date formatting  
- duplicate removal  
- negative value correction  
- daily averaging  

This ensures consistent and clean datasets before merging.

---

## **Plots Generated**
**Figure 1:** Monthly CO & O3 (2018–2020)  
- Includes 95% confidence intervals  
- Follows academic formatting  

**Figure 2:** Monthly PM2.5 by month for each year  
- Color-coded by year  
- Uses clean axis labels, titles, and legends  

---
