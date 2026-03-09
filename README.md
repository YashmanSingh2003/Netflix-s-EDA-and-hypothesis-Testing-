🎬 Netflix Movies & TV Shows Clustering (Unsupervised ML)
📌 Project Overview

This project analyzes and clusters Netflix Movies and TV Shows using Unsupervised Machine Learning techniques.

Netflix hosts a massive content library across multiple countries, genres, and ratings. Understanding this content structure can help improve recommendation systems, identify global content trends, and guide data-driven decisions for content production.

The goal of this project is to explore the Netflix dataset and group similar titles using clustering algorithms.

📊 Dataset Information

The dataset contains:

7,787 records

12 features

Dataset Features
Column	Description
show_id	Unique identifier for each title
type	Movie or TV Show
title	Title of the content
director	Director of the movie/show
cast	Main actors
country	Country of production
date_added	Date added to Netflix
release_year	Year of release
rating	Content rating
duration	Movie duration or TV show seasons
listed_in	Genre
description	Short summary of the content
⚙️ Project Workflow

The project follows a structured Data Science workflow.

1️⃣ Data Collection

The Netflix Movies and TV Shows dataset was imported and explored.

2️⃣ Data Cleaning

Missing values were handled in the following columns:

director

cast

country

date_added

rating

Text preprocessing was also applied to the description column.

3️⃣ Exploratory Data Analysis (EDA)

EDA was performed to understand patterns within the dataset.

Key analyses included:

Distribution of Movies vs TV Shows

Most common ratings

Most common genres

Country-wise content distribution

Year-wise release trends

Duration distribution

Popular actors and directors

More than 15 visualizations were created following the UBM rule:

U → Univariate Analysis

B → Bivariate Analysis

M → Multivariate Analysis

🧠 Feature Engineering

Text data from the description column was transformed into numerical form using:

TF-IDF Vectorization

This method extracts important keywords and converts textual data into machine learning features.

🤖 Machine Learning Models

The project uses Unsupervised Learning algorithms.

1️⃣ K-Means Clustering

Groups Netflix titles based on similarity in text descriptions.

2️⃣ DBSCAN Clustering

A density-based clustering algorithm used to detect natural clusters and noise in the dataset.

📈 Model Evaluation

Clustering performance was evaluated using:

Silhouette Score

Measures how similar data points are within clusters.

Higher scores indicate better cluster separation.

🔍 Key Insights

Some important insights from the analysis include:

✔ Movies dominate Netflix's catalog compared to TV shows

✔ TV-MA and TV-14 are the most common ratings

✔ Most movies have durations between 80–120 minutes

✔ Netflix content production increased significantly after 2015

✔ United States, India, and United Kingdom contribute a large portion of Netflix content

✔ Clustering revealed groups of similar content such as:

🎭 Romantic films

😱 Horror movies

🔎 Thrillers

🎥 Documentaries

💼 Business Impact

The results from this project can help Netflix in:

📌 Improving recommendation systems

📌 Understanding viewer content preferences

📌 Identifying trending genres

📌 Supporting strategic content investments

Example:

If a particular genre cluster becomes highly popular, Netflix can invest more resources into producing similar content.

🛠 Technologies Used

Python

Pandas

NumPy

Matplotlib

Seaborn

Plotly

Scikit-learn

NLTK

📁 Project Structure
Netflix-Clustering-Project
│
├── Netflix_Movies_TV_Shows_Clustering.ipynb
├── dataset.csv
├── README.md
🏁 Conclusion

This project demonstrates how Exploratory Data Analysis, Natural Language Processing, and Unsupervised Machine Learning can be combined to extract valuable insights from large entertainment datasets.

Clustering techniques help identify similar content groups, enabling better content discovery and recommendation strategies.
