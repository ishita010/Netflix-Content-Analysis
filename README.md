# Netflix Content Analysis (Up to 2025)

## Project Overview

This project analyzes Netflix’s content library using the latest available data up to 2025.
The goal is to understand content distribution, growth trends, audience reception,
and strategic focus areas using exploratory data analysis (EDA).

## Problem Definition

With the rapid growth of OTT platforms, it is important to understand:

- What type of content Netflix produces
- How its content library has evolved over time
- How audiences respond to different content types

This project aims to extract data-driven insights that reflect Netflix’s content strategy
and audience preferences.

## Key Questions Addressed

1. How is Netflix’s content distributed between Movies and TV Shows?
2. Which genres dominate Netflix’s content library?
3. How has Netflix’s content grown over the years?
4. How do users rate Netflix content?
5. Does higher rating always imply higher popularity?

## Solution Approach

- Cleaned and merged separate Movies and TV Shows datasets
- Handled missing values carefully to avoid misleading insights
- Performed feature-level exploratory analysis
- Used visualizations to convert data into business insights
- Focused only on reliable and meaningful columns for analysis

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook (VS Code)

## Dataset Description

- Source: Netflix Movies & TV Shows (up to 2025)
- Records include:
  - Content type (Movie / TV Show)
  - Release year
  - Genres
  - User ratings
  - Popularity metrics

## Key Analysis Performed

- Movies vs TV Shows comparison
- Genre-based content analysis
- Year-wise content growth trends
- Popularity comparison by content type
- User rating distribution analysis

## Key Insights

- Netflix maintains a balanced focus on Movies and TV Shows.
- Genre analysis shows strong investment in multi-genre and family-friendly content.
- Netflix’s content library expanded rapidly after 2015.
- Most content is rated between 6 and 8, indicating good overall quality.
- High ratings do not always guarantee high popularity, showing the impact of reach and visibility.

## Conclusion

The analysis highlights Netflix’s data-driven content expansion strategy.
By combining consistent growth, diverse genres, and audience-focused content,
Netflix has positioned itself as a leading global OTT platform.

## Project Structure

NetflixContentAnalysis/
├── Netflix_Content_Analysis.ipynb
├── README.md
├── netflix_movies_2025.csv
└── netflix_tv_shows_2025.csv
