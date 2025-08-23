# Project Title
Movie Market Analysis for Studio Launch

## Overview
This project combines Box Office Mojo (revenue data) with IMDb (metadata, genres, ratings) to understand which types of films deliver the most consistent success.
We clean, normalize, and merge both datasets, then analyze movies by genre, worldwide revenue, domestic vs. international share, and audience ratings.

The goal is to translate data into clear recommendations for what genres a new studio should prioritize in its first production slate.

I have added the files including:

-notebook (ipynb) as phas2 just practice final

-PDF versions of the Non-technical presentation and

-Tableau 

Please refer my tableau Dashboard: https://public.tableau.com/app/profile/neha.singh3498/viz/WorldwideMovieGenreInsights/WorldwideMovieGenreInsightsRevenuevsRatings

## Business Understanding
Our company is entering the movie industry without prior production experience.
Big studios succeed because they know what works — genres, budgets, timing, and target markets.

The business need is to identify:

Which genres deliver reliable returns,

Where the audience appeal lies (domestic vs. international), and

How ratings align (or don’t) with revenue.

Key Question:
What film types should our new studio greenlight first to maximize return on investment while managing risk?

## Data Understanding and Analysis
Data Sources:

Box Office Mojo (BOM): Domestic, foreign, worldwide grosses by year.

IMDb: Titles, release years, genres, ratings, vote counts.

Steps Taken:

Data Cleaning & Normalization – Converted titles to lowercase, removed punctuation, collapsed spaces.

Merging – Matched BOM with IMDb on normalized title + release year; added ratings.

Worldwide Gross – Computed as domestic + foreign revenue.

Exploded Genres – Multi-genre films were split so each genre could be analyzed separately.

Aggregations & Metrics – Calculated:

Median worldwide gross per genre,

Domestic vs. international revenue share,

Average IMDb ratings per genre.

Visualizations:

Stacked bar → Domestic vs International Revenue by Genre.

Bar chart → Average IMDb Rating for top-grossing genres.

Scatter plot → Rating vs Worldwide Revenue by Genre.

Findings:

Comedy / Drama: Low-budget friendly, steady domestic returns, Drama often earns higher ratings.

Animation: Higher investment, but strong global family appeal and reliable ratings.

Action / Adventure: Drives the biggest global box office, but requires the largest budgets and carries the most risk 
.

## Conclusion

For a new studio:

Comedy & Drama are attractive for entry — lower production costs, dependable returns, and positive ratings.

Animation is a strong global play but requires more capital — best once the studio stabilizes.

Action / Adventure should be a long-term target — massive returns but only feasible with deep budgets and brand presence.

Recommendation:
Begin with Comedy/Drama projects for reliable ROI, explore Animation for family appeal as the studio grows, and keep Action/Adventure as a future expansion strategy.

Refere Tableau Dashboard : https://public.tableau.com/app/profile/neha.singh3498/viz/WorldwideMovieGenreInsights/WorldwideMovieGenreInsightsRevenuevsRatings


