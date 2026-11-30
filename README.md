# Social Media Engagement Analysis Using Python

## Project Overview

This project focuses on analyzing social media engagement data to understand user interaction patterns, evaluate content performance, and identify factors associated with audience engagement.

Using Python-based data analytics libraries, the project explores how post types, content categories, user demographics, countries, devices, and sentiment relate to engagement metrics such as likes, comments, shares, impressions, watch time, and engagement rate.

The analysis combines data preprocessing, exploratory data analysis, statistical methods, and data visualization to extract meaningful insights from a dataset containing 5,000 social media records.

## Objectives

- Analyze social media engagement patterns and audience behavior.
- Identify post types and content categories with higher engagement.
- Examine engagement trends across countries and age groups.
- Compare engagement between verified and non-verified users.
- Investigate the relationship between sentiment and user interactions.
- Explore device usage and posting-time patterns.
- Present findings through statistical analysis and visualizations.

## Dataset Description

The dataset contains 5,000 records with information about users, posts, and their engagement activities.

**Key attributes include:**
- User information: Age, gender, country, follower count, and verification status.
- Post information: Post ID, post type, content category, posting date, and hashtags.
- Engagement metrics: Likes, comments, shares, impressions, watch time, and engagement rate.
- Behavioral information: Device type and sentiment.

## Technologies and Libraries

- **Python** – Core programming language
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Plotly** – Interactive visualizations
- **Jupyter Notebook** – Development and analysis environment

## Project Workflow

### 1. Data Import and Setup
- Imported the dataset using Pandas.
- Inspected the dataset structure, dimensions, columns, and data types.
- Converted the posting date column into an appropriate datetime format.
- Performed basic numerical operations using NumPy.

### 2. Data Cleaning
- Identified and handled missing values.
- Applied median and mode imputation where appropriate.
- Detected and removed duplicate records.
- Standardized categorical values and data formats.
- Checked for invalid negative values in engagement metrics.

### 3. Exploratory Data Analysis
- Examined dataset structure and descriptive statistics.
- Analyzed unique values and category distributions.
- Used grouping and aggregation to compare engagement metrics.
- Investigated relationships between numerical variables using correlation analysis.

### 4. Data Wrangling
- Created a new engagement score by combining likes, comments, and shares.
- Performed grouping and aggregation across post types, countries, and sentiment categories.
- Applied numerical transformations to selected engagement metrics.

### 5. Statistical Analysis
- Calculated mean, median, mode, standard deviation, and variance.
- Examined quartiles and percentiles.
- Analyzed skewness and kurtosis to understand data distributions.

### 6. Data Visualization

**Matplotlib**
- Likes vs. impressions scatter plot
- Daily engagement trend
- Number of posts by category
- Gender distribution
- Age distribution
- Engagement rate box plot

**Seaborn**
- Post type count plot
- Average likes by category
- Follower count by sentiment
- Pair plot of numerical features
- Correlation heatmap
- Engagement score by device type

**Plotly**
- Interactive daily engagement trend
- Interactive average likes by category
- Bubble chart of impressions and engagement
- Interactive scatter plot of likes vs. impressions

## Key Findings

The analysis revealed several patterns in the dataset:

1. **Post Type:** Video posts recorded the highest average engagement score of approximately 12,664.58.
2. **Content Category:** Music was the highest-performing category, with an average engagement score of approximately 12,788.54.
3. **Country:** Brazil recorded the highest average engagement rate, approximately 1.54.
4. **Age Group:** Users aged 49 recorded the highest average engagement score, approximately 14,162.18.
5. **Verification Status:** Non-verified users showed a higher average engagement score than verified users.
6. **Posting Time:** Posts published at midnight recorded the highest average impressions, approximately 50,013.73.
7. **Device Type:** Mobile users recorded the highest average watch time of approximately 4,087.83 seconds.
8. **Sentiment:** Negative-sentiment posts recorded the highest average engagement score, approximately 12,731.48.
9. **Sentiment Comparison:** Negative-sentiment posts had higher average likes, shares, impressions, and watch time than neutral posts, while neutral posts recorded slightly more comments.

## Conclusion

This project demonstrates how data analytics techniques can be applied to social media data to uncover engagement patterns and audience behavior.

The analysis highlights differences in engagement across content categories, post types, demographics, countries, devices, and sentiment. The findings can support data-driven decisions related to content planning and audience engagement strategies.

## Repository Contents

- `social_media_engagement_analysis.ipynb` – Jupyter Notebook containing the complete analysis.
- `social_media_engagement_5000.csv` – Dataset used for the analysis, if included.
- `social_media_engagement_summary.pdf` – Project summary and key findings.

## Skills Demonstrated

Python Programming | Data Cleaning | Data Wrangling | Exploratory Data Analysis (EDA) | Statistical Analysis | Data Visualization | Data Interpretation

---

**Note:** The findings represent patterns observed in the available dataset and do not establish causal relationships.
