# Investigating Netflix Movies

## Context
This project explores Netflix's movie catalog, focusing on movies released in the 1990s. The goal is to perform exploratory data analysis to uncover trends and insights relevant to a production company interested in nostalgic film styles.

## Objectives
- Analyze Netflix data to focus on movies from the 1990s
- Explore movie duration distributions and genre patterns
- Identify the most common movie duration and count specific types of movies (e.g., short action movies)

## Data Sources
- `netflix_data.csv`: Dataset containing information about Netflix shows and movies, including title, director, cast, country, release year, duration, genre, and more

## Key Techniques Used
- Data filtering and selection with pandas
- Visualization of movie duration distributions using matplotlib
- Aggregation and counting of movies by genre and duration

## Results
- Filtered the dataset to include only movies from the 1990s
- Visualized the distribution of movie durations for this decade
- Identified the most frequent movie duration
- Counted the number of short action movies (duration < 90 minutes) from the 1990s