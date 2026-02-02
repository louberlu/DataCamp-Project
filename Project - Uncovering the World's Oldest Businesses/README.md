# Uncovering the World's Oldest Businesses

## Context
This project investigates the world's oldest businesses, exploring what characteristics have enabled them to survive for centuries. The analysis is based on data compiled by BusinessFinancing.co.uk, which researched the oldest company still in business in almost every country.

## Objectives
- Combine and clean data from multiple sources about historic businesses, countries, and business categories
- Identify the oldest businesses by continent
- Detect countries with missing business data
- Analyze which business categories have lasted the longest across continents

## Data Sources
- `data/businesses.csv` and `data/new_businesses.csv`: Information on business names, founding years, categories, and countries
- `data/countries.csv`: Country names, codes, and continents
- `data/categories.csv`: Business category codes and descriptions

## Key Techniques Used
- Data merging and joining with pandas
- Grouping and aggregation to find oldest businesses by continent and category
- Identification of missing data through outer joins and indicators
- Concatenation of multiple datasets for comprehensive analysis

## Results
- Listed the oldest business on each continent
- Identified countries with missing business data
- Analyzed which business categories have the greatest longevity by continent
