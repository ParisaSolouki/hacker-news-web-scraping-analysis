# 📰 Hacker News – Web Scraping & Engagement Analysis

## 📌 Project Overview

This mini project focuses on extracting, processing, and analyzing Hacker News post data using Python, BeautifulSoup, and pandas.

The project combines multi-page web scraping with exploratory data analysis to examine post popularity and user engagement.

The main objectives are to:

- Collect structured data from multiple web pages
- Clean and transform extracted data
- Categorize posts based on popularity
- Analyze user engagement across popularity categories
- Export structured data and analytical summaries

---

## 🧠 Key Techniques

- Multi-page web scraping
- HTTP requests
- HTML parsing
- Pagination handling
- Data extraction
- Data cleaning and transformation
- Feature extraction
- Exploratory data analysis (EDA)
- Data segmentation and aggregation
- CSV export

---

## 🔍 Data Source

- **Website:** [Hacker News](https://news.ycombinator.com/)
- **Data format:** HTML
- **Collection method:** Multi-page web scraping

The scraper collects post-level information across multiple Hacker News pages.

---

## 📊 Data Extracted

For each Hacker News post, the following fields are collected:

| Field | Description |
|---|---|
| Rank | Position of the post |
| Title | Post headline |
| Link | Article URL |
| Score | Number of upvotes |
| Author | Username of the submitter |
| Age | Time since submission |
| Comments | Number of comments |

### Derived Features

- `Score_num` — Numeric representation of post scores
- `Comments_num` — Numeric representation of comment counts
- `Score_Category` — Post popularity classification (High, Medium, Low)

---

## 🛠 Tools & Technologies

- **Python** — Data extraction, processing, and analysis
- **requests** — HTTP requests
- **BeautifulSoup** — HTML parsing and data extraction
- **pandas** — Data cleaning, transformation, and aggregation

---

## 🔄 Project Workflow

### 1. Data Collection

- Retrieve HTML content from Hacker News
- Navigate through multiple pages
- Extract relevant post-level information

### 2. Data Preparation

- Clean extracted text fields
- Handle missing values
- Convert scores and comment counts into numeric values
- Organize records into a structured pandas DataFrame

### 3. Popularity Segmentation

- Sort posts by score
- Classify posts into High, Medium, and Low popularity categories
- Prepare categorized data for comparative analysis

### 4. Exploratory Data Analysis

- Calculate the number of posts in each popularity category
- Calculate average comment counts by category
- Compare user engagement across popularity levels

### 5. Data Export

- Export structured post data to CSV
- Export aggregated engagement statistics by popularity category

---

## 📈 Analysis Objectives

The analysis focuses on answering the following questions:

- Which posts receive the highest scores within the collected dataset?
- How are posts distributed across popularity categories?
- How does average user engagement vary across popularity categories?

---

## 📋 Project Summary

This project demonstrates a multi-page web scraping and data analysis workflow, from extracting unstructured HTML content to generating structured datasets and analytical summaries.

The analysis focuses on understanding post popularity and comparing user engagement across different popularity levels on Hacker News.
