# Amazon Price Tracker

## Project Overview
Amazon Price Tracker is a Python automation project that monitors the price of a selected Amazon product and sends an email notification when the product price drops below a predefined target price.

## Features
- Extracts product title from Amazon.
- Scrapes product price using BeautifulSoup.
- Compares the current price with the target price.
- Sends an email alert when the price drops below the target price.
- Uses environment variables to protect email credentials.

## Technologies Used
- Python
- BeautifulSoup
- Requests
- SMTP
- Python-dotenv

## How It Works
1. Sends an HTTP request to the Amazon product page.
2. Parses the HTML using BeautifulSoup.
3. Extracts the product title and price.
4. Compares the price against the target price.
5. Sends an email notification if the price is below the target.

## Installation

Clone the repository:

```bash
git clone https://github.com/SonalChinkate02/Amazon-Price-Tracker.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file and configure:

```env
SMTP_ADDRESS=your_smtp_server
EMAIL_ADDRESS=your_email
EMAIL_PASSWORD=your_email_password
```

Run the project:

```bash
python main.py
```

