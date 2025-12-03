# Customer Feedback Miner

A fully automated E-Commerce Review Extraction & Analysis System designed to scrape real customer reviews, product details, and pricing information from online shopping platforms. The system converts messy, unstructured web data into clean, analyzable datasets and visual insights using an interactive Streamlit dashboard.

⚠️ Note:
This project is built as a general-purpose review mining tool capable of scraping any e-commerce platform.
For demonstration and testing, the scraper has been configured using Myntra product pages.

##⭐ 1. Project Overview

The E-Commerce Review Scraper automates the extraction of customer reviews from online shopping platforms.
It is designed for businesses, analysts, researchers, and developers who need structured feedback data without manual copy-paste work.

The scraper extracts:
⭐ Product Ratings
📝 Review Text
👤 User Feedback

##🎯 2. Objectives

Build a universal scraper for extracting reviews from any e-commerce site.
Create a simple UI for non-technical users to fetch product insights.
Analyze extracted data to produce graphs, summaries, and comparisons.
Offer downloadable insights for business usage.

##🛠️ 3. Technologies Used

| Layer                | Tools                                         |
| -------------------- | --------------------------------------------- |
| **Language**         | Python 3.10                                   |
| **Scraping**         | **Requests**, **BeautifulSoup**, **Selenium** |
| **Data Processing**  | **Pandas**                                    |
| **Backend / UI**     | **Streamlit**                                 |
| **Visualizations**   | **Plotly**, **Matplotlib**                    |
| **Deployment Ready** | **Gunicorn**, **Streamlit Cloud**             |
| **Environment**      | **Conda**                                     |

##🧩 4. Workflow Architecture
              ┌─────────────────────────┐
              │     User inputs keyword │
              │   (e.g., "Puma shoes")  │
              └──────────────┬──────────┘
                             ▼
              ┌─────────────────────────┐
              │ Fetch top N product     │
              │ results from website    │
              └──────────────┬──────────┘
                             ▼
              ┌─────────────────────────┐
              │ Extract ratings, price, │
              │ product details,        │
              │ and customer reviews    │
              └──────────────┬──────────┘
                             ▼
              ┌─────────────────────────┐
              │ Convert raw extracted   │
              │ data into Pandas        │
              │ DataFrame format        │
              └──────────────┬──────────┘
                             ▼
              ┌─────────────────────────┐
              │ Store structured data   │
              │ into CSV file locally   │
              │ for backup/export       │
              └──────────────┬──────────┘
                             ▼
              ┌─────────────────────────┐
              │ Insert cleaned dataset  │
              │ into MongoDB database   │
              │ (Review Collection)     │
              └──────────────┬──────────┘
                             ▼
              ┌─────────────────────────┐
              │ Retrieve stored data    │
              │ from MongoDB for        │
              │ analysis & dashboard    │
              └──────────────┬──────────┘
                             ▼
              ┌─────────────────────────┐
              │ Visualization Dashboard │
              │ - Rating comparison     │
              │ - Price comparison      │
              │ - Product distribution  │
              │ - Review highlights     │
              └──────────────┬──────────┘
                             ▼
              ┌─────────────────────────┐
              │ Generate insights &     │
              │ summaries like:         │
              │ - Best product ranking  │
              │ - Top positive reviews  │
              │ - General feedback      │
              │   patterns              │
              └─────────────────────────┘
📊 5. Data Analysis & Visualization

After scraping, the system performs:

1. Average Rating Comparison (Pie Chart)

Shows distribution of ratings across selected products.

2. Price Comparison (Bar Chart)

Helps identify expensive or budget-friendly products.

3. Product Sections (Insight Blocks)

Each product includes:

Average Rating
Average Price
Top Positive Reviews
Direct Product Link

## 6 .Project Overview
<img width="1914" height="926" alt="Screenshot 2025-12-03 192505" src="https://github.com/user-attachments/assets/77597682-97f4-4f30-939f-efb0ad535cf9" />
<img width="1919" height="914" alt="Screenshot 2025-12-03 192539" src="https://github.com/user-attachments/assets/9411eba2-f85a-43fe-a342-f7388a91dad6" />
<img width="1919" height="923" alt="Screenshot 2025-12-03 192637" src="https://github.com/user-attachments/assets/2f531ce6-0049-4d5c-a8c6-5313354cb4ab" />
<img width="1912" height="922" alt="Screenshot 2025-12-03 192648" src="https://github.com/user-attachments/assets/6cabde02-2c5d-4a05-aeec-2b5f50a6e353" />
<img width="1910" height="922" alt="Screenshot 2025-12-03 192704" src="https://github.com/user-attachments/assets/f70618d1-b495-44ed-a368-c492571d8b60" />
<img width="1919" height="922" alt="Screenshot 2025-12-03 192715" src="https://github.com/user-attachments/assets/340f225d-5419-4222-97d4-5dba6592a778" />

