# Google Play Store App Market Analysis

Exploring how apps are spread across categories, how users rate them and how pricing relates to performance, using 10,800+ Google Play listings.

Final project for Data Visualization and Exploration, University of Central Oklahoma (Spring 2026).

## Data
[Google Play Store Apps dataset](https://www.kaggle.com/datasets/yusufdelikkaya/google-play-store-apps-dataset/data) (Kaggle): 10,841 apps, 13 variables.

## Data cleaning
- Converted installs (`"10,000+"`), prices (`"$4.99"`) and review counts from text to numbers
- Parsed update dates
- Removed a corrupted record with an invalid category

## Visualizations
1. Top app categories by number of apps
2. Distribution of ratings
3. Median rating by year of last update
4. Reviews vs. rating, by free and paid
5. Ratings of free vs. paid apps
6. Ratings across the top categories
7. Price distribution of paid apps
8. Free vs. paid apps by category
9. Bubble chart of average installs, average rating and app count by category

## Key findings
- Family and Game categories dominate the store by number of apps.
- Most ratings fall between 4 and 5, and free and paid apps have similar median ratings.
- Free apps greatly outnumber paid apps in every top category, and most paid apps cost under $5.
- **Popularity and quality don't always match.** Communication and Game apps have the most installs, but Education has the highest average rating.

## Tools
R (base graphics, `ggplot2`, `ggrepel`, `dplyr`), Quarto

## Files
- `analysis.qmd`: code
- `analysis.html`: rendered report
- `google_play_store_dataset.csv`: data
- `DVE Infographics.png`: summary infographic
