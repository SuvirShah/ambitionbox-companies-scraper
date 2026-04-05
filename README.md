# AmbitionBox Companies Dataset
### A Python web scraper to extract company ratings and workplace insights from AmbitionBox

## About
This project scrapes 9,980+ companies listed on AmbitionBox — one of India's 
largest employee review platforms — using Python. The final dataset is structured 
and exported as a CSV file, capturing key workplace metrics including employee 
ratings, industry sectors, headquarters city, and sentiment tags.

## Dataset Columns
| Column               | Type   | Description                                      |
|----------------------|--------|--------------------------------------------------|
| Name                 | string | Company name                                     |
| Rating               | string | Overall employee rating out of 5                 |
| Review Count         | string | Total reviews (e.g., 1.1L, 72.9k)               |
| Company Sector       | string | Industry (e.g., IT Services, Banking)            |
| Headquarters         | string | Primary city of the company                      |
| Highly Rated For     | string | Positively rated workplace aspects               |
| Critically Rated For | string | Negatively rated workplace aspects               |

## Tools & Libraries
- `requests` — HTTP requests with browser-mimicking headers
- `BeautifulSoup (bs4)` — HTML parsing and data extraction
- `pandas` — Data structuring and CSV export

## How to Run
1. Clone this repository:
   git clone https://github.com/your-username/ambitionbox-companies-scraper.git
2.Install Dependecy
  pip install requests beautifulsoup4 pandas lxml
3.Open Notebook
  jupyter notebook companies_dataset_web_scraping.ipynb
Notes
-Rating is stored as string to preserve original format.
-Convert using: df['Rating'] = pd.to_numeric(df['Rating'], errors='coerce')
-Highly Rated For and Critically Rated For may be empty for some companies
  where no feedback tags were available.
-Headquarters may be empty where location data was missing or inconsistent.

Potential Use Cases
-Sector-wise employee satisfaction analysis
-City-wise company distribution

-NLP on workplace sentiment tags

-ML model to predict company rating category
