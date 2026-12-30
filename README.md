# Automated Competitor Price Monitoring Pipeline

## Business Problem
E-commerce and retail companies lose margin competitiveness because tracking competitor pricing manually is slow, error-prone, and unscalable. This pipeline automates the extraction, cleaning, and alerting of market pricing data, enabling dynamic pricing strategies and saving dozens of manual hours per week.

## Architecture & Data Flow
The system operates as an automated ETL (Extract, Transform, Load) pipeline:
1. Extract: Asynchronous web scraping using BeautifulSoup and Selenium (Headless mode) to bypass basic anti-bot protections.
2. Transform: Data cleaning and normalization via Pandas. Handles missing values, currency standardization, and outlier detection.
3. Load & Alert: Stores historical data in a local SQLite database (or CSV) and triggers real-time alerts via Telegram Bot API when a competitor drops prices below a defined threshold.

## Technical Stack
* Language: Python 3.10+
* Scraping: BeautifulSoup4, Selenium WebDriver, Undetected-Chromedriver
* Data Processing: Pandas, NumPy
* Database: SQLite3
* Automation & Alerts: Telegram Bot API, Python-dotenv
* Scheduling: Cron / GitHub Actions

## Key Engineering Features
* Resilience & Error Handling: Implements automatic retries with exponential backoff for network failures and DOM structure changes.
* Headless Execution: Configured to run in headless mode for seamless deployment on remote Linux servers or CI/CD pipelines.
* Logging: Comprehensive logging system (INFO, WARNING, ERROR) to monitor pipeline health without manual inspection.

## Legal & Ethical Scraping Compliance
This project is built with strict adherence to ethical scraping practices:
* Respects `robots.txt` directives of target domains.
* Implements randomized delays and strict rate-limiting to avoid overloading target servers.
* Uses rotating User-Agents to mimic standard organic traffic.
* Designed for educational and authorized market research purposes only.

## Setup and Execution

1. Clone the repository:
`git clone [your-repo-link]`

2. Create a virtual environment and install dependencies:
`python -m venv venv`
`source venv/bin/activate`
`pip install -r requirements.txt`

3. Configure environment variables:
Create a `.env` file and insert your Telegram Bot Token and Chat ID.

4. Run the pipeline:
`python main.py`

## Future Scalability
The current architecture is designed to be containerized via Docker and deployed on AWS Lambda or Google Cloud Run for serverless, event-driven execution.
