# Myntra Review Scraper Project

## Project Detail/Summary
<img width="1914" height="926" alt="Screenshot 2025-12-03 192505" src="https://github.com/user-attachments/assets/77597682-97f4-4f30-939f-efb0ad535cf9" />
<img width="1919" height="914" alt="Screenshot 2025-12-03 192539" src="https://github.com/user-attachments/assets/9411eba2-f85a-43fe-a342-f7388a91dad6" />
<img width="1919" height="923" alt="Screenshot 2025-12-03 192637" src="https://github.com/user-attachments/assets/2f531ce6-0049-4d5c-a8c6-5313354cb4ab" />
<img width="1912" height="922" alt="Screenshot 2025-12-03 192648" src="https://github.com/user-attachments/assets/6cabde02-2c5d-4a05-aeec-2b5f50a6e353" />
<img width="1910" height="922" alt="Screenshot 2025-12-03 192704" src="https://github.com/user-attachments/assets/f70618d1-b495-44ed-a368-c492571d8b60" />
<img width="1919" height="922" alt="Screenshot 2025-12-03 192715" src="https://github.com/user-attachments/assets/340f225d-5419-4222-97d4-5dba6592a778" />

This pr![Uploading Screenshot 2025-12-03 192637.png…]()
oject is a Myntra re![Uploading Screenshot 2025-12-03 192505.png…]()
view scraper that allows users to extract and analyze customer reviews from the Myntra website. The scraper collects valuable information, such as product ratings, reviews, and user feedback, providing insights into customer sentiments and preferences.

## How to Setup Locally

To set up the project locally, follow these steps:

1. Clone the repository:
   ```bash
   git clone https://github.com/PWskills-DataScienceTeam/myntra-review-scrapper.git
   cd myntra-review-scraper
   ```

2. Create a new conda environment and activate it
```bash
conda create -p ./env python=3.10 -y
#to activate the environment
conda activate ./env 
#or 
source activate ./env
```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Replace the environment variable in `.env` file
    Add the MongoDB environment variable in the `.env` file

4. Run the Streamlit application:
   ```bash
   streamlit run app.py
   ```

5. Access the application in your web browser at [http://localhost:8501](http://localhost:8501).

## Dependencies

The project relies on the following dependencies:

- Streamlit: A Python library for creating interactive web applications with ease.
- MongoDB: A NoSQL database used to store and manage extracted data.
- database-connect: A package used to simplify the connection to MongoDB.

## Replacing chromedriver.exe with ChromeDriver Binary

The decision to replace `chromedriver.exe` with the `ChromeDriver binary pypi package` was made to provide better compatibility and flexibility across different operating systems. By using the binary, users can easily switch between operating systems without the need to manage different driver versions.

## MongoDB Connection

The project utilizes MongoDB as the backend database for storing scraped data. The `database-connect` package is employed to streamline the connection process, making it easier for developers to interact with MongoDB in their applications.

Feel free to explore the codebase and customize the scraper to suit your specific requirements. If you encounter any issues or have suggestions for improvement, please open an issue on the GitHub repository.

Happy scraping! 🕵️‍♂️🚀
