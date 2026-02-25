# Web Scraping: Indiana Job Market Analysis

An automated data extraction tool built in Python to scrape and analyze job market data from the Indiana Department of Workforce Development.

## 🛠️ Tech Stack & Libraries
* **Requests:** For handling HTTP protocols and fetching raw HTML.
* **BeautifulSoup:** For parsing HTML and navigating the DOM tree.
* **lxml & XPath:** For precise element targeting and complex logical queries.
* **Pandas:** For structuring scraped data into professional CSV reports.

## 🚀 Key Features
* **HTML Persistence:** Functionality to save raw web states to text files for offline auditing.
* **XPath Querying:** Implemented logic to filter elements based on text patterns (e.g., words starting with "s" and containing "manager").
* **Automated Pagination:** A custom function that navigates through multiple result pages to gather a larger dataset.
* **Data Extraction:** Captured specific metrics including Job Titles, Typical Experience, Average Salaries, and INDemand Rankings.
* **Structured Output:** Data cleaning and conversion into a refined `job.csv` for downstream analysis.
