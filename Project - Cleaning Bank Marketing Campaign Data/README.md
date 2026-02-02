# Cleaning Bank Marketing Campaign Data

## Context
This project involves cleaning and restructuring data collected from a bank's recent marketing campaign aimed at promoting personal loans. The cleaned data will be used to set up a PostgreSQL database, enabling easy import of future campaign data.

## Objectives
- Clean and reformat the raw campaign data (`bank_marketing.csv`)
- Split the data into three structured CSV files: `client.csv`, `campaign.csv`, and `economics.csv`
- Ensure all columns conform to specified data types and formats for database integration

## Data Sources
- `bank_marketing.csv` : Raw campaign data provided by the bank
- `campaign.csv` : Cleaned client information
- `client.csv` : Cleaned campaign details
- `economics.csv` : Cleaned economic indicators


## Key Techniques Used
- Data cleaning and transformation with pandas and numpy
- Conversion of categorical variables to boolean types
- Handling missing and unknown values
- Date formatting and construction from multiple columns
- Exporting cleaned data to CSV files

## Results
- Three CSV files generated, ready for PostgreSQL import
- Data conforms to the required structure and types for future campaigns