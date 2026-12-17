# Aspect-Based Sentiment Analysis and Recommendation for Amazon Cell Phone Reviews

A data mining project that mines Amazon cell phone reviews to produce feature-level ratings (camera, battery, price, performance, sound, build) and uses them to power a phone recommender where users set how much each feature matters to them.

**Live Demo:** [Phone Recommender Demo](https://elise5674.github.io/SI671Project/)

## Motivation

Online stores usually show a single star rating per phone. That one number mixes opinions about every feature (and about shipping and packaging), so it is hard to find a phone that is strong on the features you care about. This project asks:

*Can mining customer reviews measure how customers rate specific phone features, and can those feature-level scores be used to recommend phones that match what an individual buyer values most?*

## What the project does
1. Cleans and merges the review and item data (brand, title, price, average rating).
2. Extracts aspect sentences. Reviews are split into sentences and then into clauses at contrast words (but, however, although...), so "great camera but terrible battery" is scored per clause. Regex keyword lists assign each clause to one or more aspects.
3. Scores sentiment for each aspect clause with VADER and maps the compound score to a 1-5 scale.
4. Compares aspect ratings to overall star ratings using Spearman's rank correlation and mean gaps, and plots mean aspect rating by overall star level.
5. Builds phone profiles. Each phone gets a mean rating per aspect, shrunk toward the global mean so phones with few mentions are not over-ranked. Phones with too few reviews are dropped, and aspects are z-scored across phones.
6. Analyzes trends over time with quarterly aspect ratings by brand, to determine of weighting recent reviews more heavily is relevant.
7. Recommends phones. Users enter importance weights for each aspect, and phones are ranked by their weighted z-score. Cosine similarity is used to find phones with a similar profile.

## Layout
1. Data folder: datafiles.txt explains where to access all data files. Data csv files must be downloaded from the Kaggle source linked below. aspect_vs_overall.csv is an intermediate results file that outputs the significance of each phone aspect rating compared to the overall product rating. The csv file needed to run the recommender system notebook is output from running the preprocessing notebook file.
2. FinalProjectPreprocessing.ipynb: Notebook where all data preprocessing is completed
3. EliseHuhnRecommenderSystem.ipynb: Notebook where the time series plots and main recommender system implementation are produced
4. index.html: Website for the interactive phone recommender demo (main deliverable) 

## Data
* Source: [Amazon Cell Phones Reviews on Kaggle](https://www.kaggle.com/datasets/grikomsn/amazon-cell-phones-reviews?select=20191226-reviews.csv)
* Files used: 20191226-items.csv (listing info) and 20191226-reviews.csv (individual reviews), joined on product ASIN
* Size: about 68,000 reviews across ten brands (ASUS, Apple, Google, HUAWEI, Motorola, Nokia, OnePlus, Samsung, Sony, Xiaomi)
* Time range: 2003-2019, with most reviews from 2013 onward
