# Tan Min Fai Micky — Data Science Portfolio

## About me

I am a Master of Science in Data Science student specializing in Artificial Intelligence Applications. I use data science and AI to investigate practical questions. My interests include machine learning, data visualization, and predictive analytics.

## Technical skills

- **Programming:** Python
- **Data analysis:** pandas, NumPy, data cleaning, exploratory data analysis
- **Visualization:** Matplotlib, seaborn
- **Workflow:** Jupyter Notebook, Git, GitHub, Markdown

## Featured project: Bike Sharing Demand Analysis

### Research question

How do season, weather conditions, and temperature relate to daily bike-sharing demand?

### Approach

I use daily Capital Bikeshare records from Washington, D.C. for 2011–2012. I group rentals by month and weather, then compare normalized feeling temperature with daily rentals. The project uses Python, pandas, NumPy, Matplotlib, and seaborn.

### Findings

The data shows a positive association between normalized feeling temperature and rentals (Pearson correlation: **0.63**). Average daily rentals were highest in September 2012 (**7,286**) and lowest in January 2011 (**1,232**). Clear or partly cloudy days had more rentals on average than light rain or snow days. The README and notebook contain the analysis methods and reproducibility steps.

### Monthly average daily rentals

![Average daily bike rentals by month](images/monthly_rentals.png)

*Each point shows the mean number of rentals per day in that month. Demand rises through spring and summer and falls toward winter.*

### Feeling temperature and daily rentals

![Feeling temperature and daily rentals](images/temperature_vs_rentals.png)

*Feeling temperature is on the dataset's normalized 0–1 scale. Each point is one day. The positive association does not show that temperature caused higher demand.*

- **Project repository:** [Bike Sharing Demand Analysis](https://github.com/TAN-MIN-FAI-MICKY/data-science-project)
- **Project status:** In progress. The analysis and figures are prepared. Reproducibility checks, peer review, and the feedback-based improvement are still pending.
- **Limitation:** This observational dataset covers one bike-sharing system and two years. Weather, calendar effects, and other factors vary together, so the results do not establish causation or generalize automatically to other locations.

## What I plan to improve

Next, I plan to compare weekday and hourly patterns and test whether a carefully evaluated model can predict rental demand. I will ask a classmate to review whether the project question, main finding, and limitation are clear, then document one improvement based on that feedback.

## Profile

- GitHub: [TAN-MIN-FAI-MICKY](https://github.com/TAN-MIN-FAI-MICKY)
