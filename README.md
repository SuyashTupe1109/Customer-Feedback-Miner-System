# 🛒 Customer Feedback Miner: E-Commerce Review Extraction & Analysis System

## ⭐ Project Overview

The **Customer Feedback Miner** is a fully automated, general-purpose system designed to extract and analyze real customer reviews, product details, and pricing information from online shopping platforms. It converts messy, unstructured web data into clean, analyzable datasets and presents actionable visual insights via an **interactive Streamlit dashboard**.

This tool is invaluable for businesses, analysts, and developers who require structured customer feedback for market analysis, product development, and competitor benchmarking, eliminating the need for manual data collection.

**⚠️ Note:** While built as a universal scraper, the current configuration is set up for demonstration using **Myntra** product pages.

---

## 🎯 Key Features & Objectives

Build a universal scraper for extracting reviews from any e-commerce site. 

Create a simple UI for non-technical users to fetch product insights.

Analyze extracted data to produce graphs, summaries, and comparisons.

Offer downloadable insights for business usage.

---

## 🛠️ Technologies Used

The project is built on a robust Python ecosystem, utilizing specialized libraries for each stage of the data pipeline.


| Layer | Tools | Purpose |
| :--- | :--- | :--- |
| **Language** | **Python 3.10+** | Primary development language. |
| **Web Scraping** | **Requests**, **BeautifulSoup**, **Selenium** | Used for fetching page content, parsing static HTML, and handling dynamic content (JavaScript rendering), respectively. |
| **Data Processing** | **Pandas** | Essential for data cleaning, transformation, structuring (DataFrame format), and analysis. |
| **Backend / UI** | **Streamlit** | Powers the rapid development of the interactive web dashboard and user interface. |
| **Visualizations** | **Plotly**, **Matplotlib** | Used to create dynamic, insightful, and publication-ready graphs and charts. |
| **Data Storage** | **MongoDB ** | Used for persistent, structured storage of the scraped review data (Review Collection). |


---

## 🧩 Workflow Architecture

The system follows a sequential, multi-stage data processing pipeline:

<img width="1024" height="1536" alt="ChatGPT Image Dec 3, 2025, 10_39_36 PM" src="https://github.com/user-attachments/assets/e0526a69-b989-4b84-8ef7-058c46fadee3" />


---

## 📊 Data Analysis & Visualization

After scraping, the system performs: 
### 1. Average Rating Comparison (Pie Chart) 

Shows distribution of ratings across selected products. 

### 2. Price Comparison (Bar Chart) 

Helps identify expensive or budget-friendly products. 

### 3. Product Sections (Insight Blocks) 

Each product includes:

Average Rating 

Average Price 

Top Positive Reviews 

---

## Project Overview

<img width="1914" height="926" alt="Screenshot 2025-12-03 192505" src="https://github.com/user-attachments/assets/77597682-97f4-4f30-939f-efb0ad535cf9" /> <img width="1919" height="914" alt="Screenshot 2025-12-03 192539" src="https://github.com/user-attachments/assets/9411eba2-f85a-43fe-a342-f7388a91dad6" /> <img width="1919" height="923" alt="Screenshot 2025-12-03 192637" src="https://github.com/user-attachments/assets/2f531ce6-0049-4d5c-a8c6-5313354cb4ab" /> <img width="1912" height="922" alt="Screenshot 2025-12-03 192648" src="https://github.com/user-attachments/assets/6cabde02-2c5d-4a05-aeec-2b5f50a6e353" /> <img width="1910" height="922" alt="Screenshot 2025-12-03 192704" src="https://github.com/user-attachments/assets/f70618d1-b495-44ed-a368-c492571d8b60" /> <img width="1919" height="922" alt="Screenshot 2025-12-03 192715" src="https://github.com/user-attachments/assets/340f225d-5419-4222-97d4-5dba6592a778" />
