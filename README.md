# FIE-Analysis

# Global Fencing Rankings Analysis

## Project Overview

This project explores the competitive landscape of international fencing using data scraped from the International Fencing Federation ([FIE](https://fie.org/)) website. The analysis focuses on the top 32 senior individual fencers in each of the six fencing disciplines during the 2025–2026 season: men's and women's foil, epee, and sabre.

The goal is to better understand country representation, ranking point differences, country strengths across disciplines, and the relationship between athlete age and ranking points. As a competitive fencer, I wanted to combine my interest in fencing with the web scraping and data analysis techniques learned in my Unstructured Data Analytics course.

## Data Collection

The data is collected using `requests` and `BeautifulSoup` from the FIE rankings and individual athlete profile pages. Regular expressions are used to identify athlete profile links and extract ages.

The scraped data is combined into a pandas DataFrame and saved as `fie_rankings_2026.csv` so the analysis can be reproduced without scraping the website again.

The target dataset contains 192 ranking entries (32 per discipline) and the following variables:

| Variable | Description |
| --- | --- |
| Rank | Athlete's world ranking |
| Name | Athlete's name |
| Country | FIE nationality or federation code |
| Weapon | Foil, Epee, or Sabre |
| Gender | Men or Women |
| Points | Total world ranking points |
| Profile_URL | Link to the athlete's FIE profile |
| Age | Athlete's age as reported on their profile |

## Data Analysis

### 1. Country Representation

Count the number of top-32 fencers from each country across all six disciplines and visualize the results with a bar chart.

### 2. Ranking Points Comparison

Compare the ranking points of the No. 1 and No. 16 fencers in each discipline to examine differences in the top-16 ranking threshold and the gap between the two positions.

### 3. Country Strength Heatmap

Create a heatmap showing the distribution of top-32 fencers across the six disciplines for the six countries with the highest overall representation.

### 4. Age and Ranking Points

Calculate the average ranking points for each age and visualize the relationship using a scatterplot.

## Tools and Libraries

- Python
- `requests` – HTTP requests
- `BeautifulSoup` – Web scraping and HTML parsing
- `re` – Regular expressions
- `urllib.parse` – URL handling
- `pandas` – Data manipulation and analysis
- `matplotlib` – Data visualization
- `seaborn` – Statistical visualization

## How to Run

### 1. Install the required libraries

```bash
pip install requests beautifulsoup4 pandas matplotlib seaborn
```

### 2. Collect and save the data

Run the web scraping section to collect FIE rankings and athlete ages, subject to FIE's permissions for automated data collection.

Save the dataset as a CSV file:

```python
df.to_csv('fie_rankings_2026.csv', index=False)
```

### 3. Load the dataset

If the CSV file already exists, skip the web scraping section and load the dataset directly:

```python
df = pd.read_csv('fie_rankings_2026.csv')
```

### 4. Run the analysis

Run the four analysis sections to generate the tables and visualizations.

There is no need to scrape the FIE website again unless the dataset needs to be updated.

## Limitations

- The dataset only includes top-32 fencers and does not represent the entire fencing population.
- Some athlete profiles may contain missing information.
- Athlete ages reflect the information available at the time of data collection.
- Ranking point differences alone do not determine the competitiveness of a discipline.
- The relationship between age and ranking points does not necessarily indicate an athlete's career peak.

## Data Source

- International Fencing Federation (FIE): https://fie.org/

## Author

**James Chen**

University of Notre Dame

Master of Science in Business Analytics

Unstructured Data Analytics – Final Project
