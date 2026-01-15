# 📰 Hacker News Web Scraping & Simple Analysis (Python)

## 📌 Project Overview

This project demonstrates how to scrape real-world data from a live website using Python.
It started as a **single-page web scraping exercise** and was later extended to support
**multi-page scraping, data cleaning, and simple analysis**.

The goal of this project is to practice:
- Web scraping fundamentals
- Understanding real HTML structures
- Handling missing and messy data
- Performing basic exploratory data analysis

---

## 🚀 Project Evolution

- **Initial version**
  - Scraped the Hacker News front page (single page)
  - Extracted structured data and saved it to CSV

- **Current version**
  - Supports scraping multiple pages dynamically
  - Cleans text data and extracts numeric features
  - Sorts posts by popularity (score)
  - Categorizes posts into High / Medium / Low popularity
  - Performs simple groupby analysis on user engagement (comments)
  - Exports analytical summary to CSV

This evolution reflects a progression from pure data collection
to basic data understanding and analysis.

---

## 🔍 Data Extracted

For each Hacker News post, the script collects:

- **Rank** – Position of the news item
- **Title** – News headline
- **Link** – URL of the article
- **Score** – Number of upvotes (text + numeric)
- **Author** – Username of the submitter
- **Age** – Time since submission
- **Comments** – Number of comments (text + numeric)

Additional engineered features:
- `Score_num`
- `Comments_num`
- `Score_Category` (High / Medium / Low)

---

## 📊 Analysis Performed

- Sorting posts by score
- Categorizing posts by popularity
- Counting posts per category
- Calculating average number of comments per category

These analyses provide basic insights into post popularity
and user engagement on Hacker News.

---

## 🛠 Tools & Libraries Used

- Python
- `requests`
- `BeautifulSoup` (`bs4`)
- `pandas`

---

## 📂 Project Structure

```text
Hacker-News-Web-Scraping/
│
├── hackernews_single_page.py      # initial version
├── hackernews_analysis.py         # multi-page scraping + analysis
├── summary_by_score_category.csv  # analysis output
└── README.md
