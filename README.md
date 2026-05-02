# MSDS-597 Project

Group: 10

## Project summary

Our project summary can be found:

- as a notebook on `nbviewer`

https://nbviewer.org/gist/varun-11i/3f60c633c17ea27c27f5273b56d2c513/group10-project_summary.ipynb

## Project overview

This project analyzes the top 500 movies from Letterboxd using movie metadata retrieved from the OMDb API. The goal of the project was to build a complete data pipeline, starting from data collection and cleaning, followed by exploratory data analysis and visualization.

The analysis focuses on understanding patterns across highly rated movies, including IMDb ratings, audience votes, genres, movie certifications, directors, actors, release years, runtime, and financial attributes such as box office or revenue-related fields where available.

The project combines web scraping, API-based data collection, data preprocessing, and visual storytelling to summarize trends in popular and highly rated films.

## Accessing data

Our raw data can be downloaded here:

https://drive.google.com/drive/folders/1wfFu3a-Du1hKoyHuV_vCUNoKtIpeiHLC?usp=drive_link 

Our processed data can be downloaded here:

https://drive.google.com/drive/folders/1W9o3JFsgOi_Tv2V2JgvGGsZK0hNNay6o?usp=drive_link


## Python scripts / notebooks

The following scripts/notebooks were used produce the summary:

- `Web-Scraping-API.ipynb`: Scraped the top 500 movie titles from Letterboxd and retrieved detailed metadata from the OMDb API. Processed and saved the data in CSV format for downstream analysis.
- `EDA-and-Visualizations.ipynb`: Performed exploratory data analysis on the top 500 IMDb movies using summary statistics and visualizations. Included interactive and static plots to highlight trends across ratings, genres, and other key attributes.

## Analysis performed

The project includes exploratory analysis across several movie-related attributes:

- Distribution of IMDb ratings, runtime, votes, and other numeric movie features.
- Breakdown of movie certifications to understand the most common audience rating categories.
- Identification of frequently appearing actors among the top 500 movies.
- Analysis of actor and director patterns across highly rated films.
- Exploration of the most common movie genres in the dataset.
- Correlation analysis between numeric variables.
- Trend analysis of votes across release years.
- Genre-based comparison across the top movie records.
- Comparison between audience voting behavior and financial performance where available.
- Analysis of IMDb ratings by directors, actors, and release years.

## Visualizations

The project summary includes several visual outputs, including:

- Histograms for key numeric variables.
- Movie certification distribution.
- Top actor frequency charts.
- Actor-director relationship visualizations.
- Common genre analysis.
- Correlation heatmap.
- Vote trends over time.
- Top genre breakdowns.
- Votes versus money-related analysis.
- IMDb rating comparisons by director.
- Rating comparisons by actor.
- Rating trends by year.
- Git commit activity summary.

These visualizations were used to support the final project summary and highlight major trends in the movie dataset.

## Data workflow

The general workflow followed in this project was:

1. Scrape the top 500 movie titles from Letterboxd.
2. Use the OMDb API to collect additional movie metadata.
3. Save the raw collected data.
4. Clean and preprocess the dataset.
5. Create a processed dataset for analysis.
6. Perform exploratory data analysis.
7. Generate visualizations.
8. Summarize the findings in the final project notebook.

## Reproducibility

- `requirements.txt` file with packages and versions of all python packages to run the analysis is included in the GitHub repo.

To reproduce the project, install the required packages and run the notebooks in the following order:

1. `Web-Scraping-API.ipynb`
2. `EDA-and-Visualizations.ipynb`

The first notebook creates the movie dataset, while the second notebook performs the analysis and generates the visualizations.