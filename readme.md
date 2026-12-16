# Clothing Shop SQL Query Assistant

A natural-language-to-SQL web application built with **Streamlit**, **LangChain**, **Google Gemini (`gemini-3.6-flash`)**, and **MySQL**. Ask inventory and discount questions in plain English, and the app generates a MySQL query, runs it against the `mystore2` database, and summarizes the results.

## Project Files
- `newly_tshirt_1.py` — Main Streamlit interface and LangChain + Gemini SQL pipeline.
- `db_creation_t_shirts.sql` — MySQL script that creates the `mystore2` database (`t_shirts` and `discounts` tables) and populates sample inventory.
- `requirements.txt` — Python dependencies required to run the app.
- `.env.example` — Template showing the required database and API key environment variables.

## Prerequisites
- Python 3.10+
- MySQL Server (running locally on port `3306`) and MySQL Workbench
- A Google Gemini API key from Google AI Studio

## Setup Instructions

### 1. Initialize the MySQL Database
Open `db_creation_t_shirts.sql` in MySQL Workbench and execute the full script (or run `mysql -u root -p < db_creation_t_shirts.sql` in your terminal) to create and populate the `mystore2` database.

### 2. Create a Virtual Environment & Install Packages
```bash
python -m venv venv
# Windows PowerShell:
.\venv\Scripts\Activate.ps1
# macOS / Linux:
source venv/bin/activate

pip install -r requirements.txt