# 🛒 Customer Feedback Miner: E-Commerce Review Extraction & Analysis System

## ⭐ Project Overview

The **Customer Feedback Miner** is a fully automated, general-purpose system designed to extract and analyze real customer reviews, product details, and pricing information from online shopping platforms. It converts messy, unstructured web data into clean, analyzable datasets and presents actionable visual insights via an **interactive Streamlit dashboard**.

This tool is invaluable for businesses, analysts, and developers who require structured customer feedback for market analysis, product development, and competitor benchmarking, eliminating the need for manual data collection.

**⚠️ Note:** While built as a universal scraper, the current configuration is set up for demonstration using **Myntra** product pages.

---

## 🎯 Key Features & Objectives

| Category | Description |
| :--- | :--- |
| **Universal Scraping** | Core design goal to build a scraper capable of targeting **any** e-commerce site. |
| **Data Extraction** | Scrapes essential feedback metrics: **Product Ratings**, **Review Text**, and **User Feedback** (e.g., product size, fit details). |
| **User Interface** | Provides a **simple, non-technical UI** using Streamlit, allowing users to input a keyword and fetch product insights instantly. |
| **Advanced Analysis** | Analyzes the extracted data to generate comprehensive graphs, summaries, and product comparisons (e.g., average rating, price distribution). |
| **Data Utility** | Offers easily **downloadable** structured data and insights for immediate business integration. |

---

## 🛠️ Technologies Used

The project is built on a robust Python ecosystem, utilizing specialized libraries for each stage of the data pipeline.

### Core Stack

| Layer | Tools | Purpose |
| :--- | :--- | :--- |
| **Language** | **Python 3.10+** | Primary development language. |
| **Web Scraping** | **Requests**, **BeautifulSoup**, **Selenium** | Used for fetching page content, parsing static HTML, and handling dynamic content (JavaScript rendering), respectively. |
| **Data Processing** | **Pandas** | Essential for data cleaning, transformation, structuring (DataFrame format), and analysis. |
| **Backend / UI** | **Streamlit** | Powers the rapid development of the interactive web dashboard and user interface. |
| **Visualizations** | **Plotly**, **Matplotlib** | Used to create dynamic, insightful, and publication-ready graphs and charts. |
| **Data Storage** | **MongoDB (Pymongo)** | Used for persistent, structured storage of the scraped review data (Review Collection). |
| **Deployment** | **Gunicorn**, **Streamlit Cloud** | Tools for serving the application in a production environment. |
| **Environment** | **Conda** | Manages project dependencies and environment isolation. |

---

## 🧩 Workflow Architecture

The system follows a sequential, multi-stage data processing pipeline:



### Detailed Steps:

1.  **User Input:** The user provides a product keyword (e.g., "Puma shoes") into the Streamlit UI.
2.  **Product Search:** The scraper fetches the URLs and basic information for the top **N** product results from the target e-commerce platform.
3.  **Review Extraction:** For each product, the system navigates to the individual page and extracts:
    * Product Ratings
    * Review Text and Dates
    * Pricing and other product-specific details.
4.  **Data Structuring:** The raw, extracted data is immediately converted into a clean, tabular **Pandas DataFrame**.
5.  **Data Persistence (Local):** The structured data is saved to a **CSV file** locally, serving as a rapid backup and export option.
6.  **Data Persistence (Cloud/DB):** The cleaned dataset is then inserted into a **MongoDB** database, ensuring data integrity and allowing for easy retrieval.
7.  **Dashboard Integration:** The data is retrieved from MongoDB and loaded back into a DataFrame for real-time analysis within the Streamlit application.
8.  **Visualization & Insights:** The final stage displays the data on the dashboard, generating graphs, summaries, and actionable insights.

---

## 📊 Data Analysis & Visualization

The interactive Streamlit dashboard provides a high-level and detailed view of the aggregated customer feedback:

### Global Visualizations

1.  **Average Rating Comparison (Pie Chart):** Visualizes the distribution of overall customer ratings across all selected products, providing an at-a-glance sentiment comparison.
2.  **Price Comparison (Bar Chart):** Displays the price points of the analyzed products, helping users identify high-value, budget, and premium options.

### Product-Specific Insight Blocks

The dashboard generates a dedicated card or block for **each product** scraped, consolidating all relevant information:

* **Average Rating:** The mean customer rating.
* **Average Price:** The mean price (useful for products with price fluctuations).
* **Top Positive Reviews:** Highlights the most frequent positive feedback patterns or key quotes.
* **Direct Product Link:** A hyperlink for quick navigation back to the original e-commerce page.

---

## ⚙️ Setup and Installation

### Prerequisites

* Python 3.10+
* Conda (Recommended for environment management)
* MongoDB (A running instance or connection string for MongoDB Atlas)

### Local Setup

1.  **Clone the repository:**
    ```bash
    git clone [YOUR_REPO_URL]
    cd customer-feedback-miner
    ```

2.  **Create and activate the Conda environment:**
    ```bash
    conda create -n feedback_miner python=3.10
    conda activate feedback_miner
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure MongoDB:**
    * Set your MongoDB connection string as an environment variable (e.g., in a `.env` file).
    ```bash
    export MONGO_URI="mongodb+srv://<username>:<password>@<cluster_name>/..."
    ```

5.  **Run the Streamlit application:**
    ```bash
    streamlit run app.py
    ```
    The application will automatically open in your web browser.
