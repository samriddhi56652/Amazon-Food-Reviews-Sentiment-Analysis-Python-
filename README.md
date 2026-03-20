# Project Overview

This project focuses on analyzing customer reviews of Amazon food products using Natural Language Processing (NLP) techniques. The objective is to extract meaningful insights from textual data, understand customer sentiment, and evaluate how review text aligns with star ratings.

The project combines exploratory data analysis (EDA), rule-based sentiment analysis using VADER, and transformer-based models to provide a comprehensive understanding of customer feedback patterns.

# Objectives

Analyze customer review behavior and rating distribution

Perform sentiment analysis on textual reviews

Compare sentiment scores with user-provided ratings

Identify patterns in positive and negative feedback

Extract meaningful business insights from unstructured data

# Dataset Description

The dataset contains Amazon food product reviews with the following attributes:

Id: Unique identifier for each review

ProductId: Unique identifier for each product

UserId: Unique identifier for each user

ProfileName: Reviewer name

HelpfulnessNumerator / Denominator: Review usefulness metrics

Score: Rating provided by the user (1 to 5)

Time: Timestamp of the review

Summary: Short review summary

Text: Full review text

The dataset includes a large number of reviews, enabling meaningful statistical and NLP-based analysis.

# Tools and Libraries

Python

Pandas and NumPy for data manipulation

Matplotlib and Seaborn for visualization

NLTK (VADER) for rule-based sentiment analysis

Hugging Face Transformers for advanced NLP

WordCloud for text visualization

tqdm for progress tracking

# Methodology
1. Data Preprocessing

Loaded the dataset using Pandas

Handled missing values in text fields

Converted timestamp into datetime format

Created additional features such as review year

2. Exploratory Data Analysis (EDA)

Analyzed distribution of review scores

Identified skewness toward higher ratings

Examined number of reviews over time

Visualized rating trends using bar plots and line charts

3. Sentiment Analysis using VADER

Applied SentimentIntensityAnalyzer to compute:

Positive score

Negative score

Neutral score

Compound score

Stored sentiment scores for each review

Merged sentiment results with the main dataset

4. Sentiment vs Rating Analysis

Compared compound sentiment scores with star ratings

Calculated correlation between sentiment and ratings

Identified alignment between textual sentiment and user ratings

5. Product-Level Sentiment Analysis

Aggregated sentiment scores at the product level

Identified most positively reviewed products

Identified products receiving negative feedback

6. Time-Based Analysis

Analyzed number of reviews per year

Studied trends in average sentiment over time

Evaluated changes in customer feedback patterns

7. Text Analysis and Visualization

Generated word clouds to identify frequently used terms

Compared vocabulary used in positive and negative reviews

Highlighted key themes in customer feedback

8. Transformer-Based NLP (Advanced)

Implemented pretrained transformer models (RoBERTa)

Demonstrated use of deep learning techniques for sentiment analysis

Compared traditional (VADER) and modern NLP approaches

# Key Findings

The dataset shows a strong bias toward positive reviews, with a majority of ratings being 4 and 5

Sentiment scores derived from review text show a moderate to strong positive correlation with star ratings

Negative reviews tend to be longer and more detailed compared to positive reviews

Frequently occurring words in reviews highlight themes such as taste, quality, and product satisfaction

Product-level sentiment analysis helps identify high-performing and underperforming products

Sentiment trends over time indicate consistent customer satisfaction with slight variations across periods

# Skills Demonstrated

Natural Language Processing (NLP)

Sentiment Analysis using VADER

Working with Transformer Models

Data Cleaning and Feature Engineering

Exploratory Data Analysis

Data Visualization

Business Insight Generation from Text Data

# Future Enhancements

Build a supervised sentiment classification model

Perform topic modeling to identify key discussion themes

Improve text preprocessing (lemmatization, stopword removal)

Develop an interactive dashboard for sentiment insights

Deploy the model as a web application
