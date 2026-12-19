# LogicFast Day 2 – Data Cleaning & Spreadsheet Automation

## Overview
This project was completed for Day 2 of the LogicFast AI Automation Internship. It demonstrates how Excel formulas and data validation can turn inconsistent contact records into a cleaner, more reliable dataset without macros or VBA.

## Workbook
**File:** `LogicFast_Day2_Data_Cleaning_Automation.xlsx`

The workbook contains three worksheets:

1. **Messy Data** – 30 fictional Pakistani contact records with inconsistent name formatting, extra spaces, mixed phone-number formats, mixed date formats, three additional duplicate entries, two missing phone numbers, and two invalid phone numbers. A Status dropdown provides `New`, `Contacted`, and `Done`.
2. **Clean Data** – Formula-driven cleaning and quality checks. Names are trimmed and converted to proper case; phone numbers are normalised where possible; missing and invalid numbers are identified; repeated records are flagged without deleting data. The summary reports the number of source rows, additional duplicate entries, missing phone numbers, and clean rows ready to use.
3. **Notes** – Plain-language explanations of the formulas and workbook behaviour.

## Quality-check results
- Total contact records: **30**
- Additional duplicate entries: **3**
- Missing phone numbers: **2**
- Clean rows ready to use: **23**

The workbook is macro-free and uses Excel formulas, formatting, and data validation.

## Skills demonstrated
- Spreadsheet data cleaning
- Formula-based text and phone-number normalisation
- Duplicate detection
- Missing and invalid data checks
- Excel data validation
- Documentation and quality assurance

## Important note
All contact records are fictional and were created for learning and demonstration purposes. The workbook is an educational automation exercise, not a live customer database.
