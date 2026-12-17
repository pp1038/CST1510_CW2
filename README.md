# CST1510_CW2
# COVID-19 Country Data Dashboard

A Python and Streamlit web app for viewing, comparing and managing COVID-19 statistics for countries around the world. Built for CST1510 Coursework 2.

## Features

- Register and log in, with passwords hashed using bcrypt
- Search and sort country records
- Compare two or more countries with interactive charts
- Add, edit and delete records
- Pages are hidden from anyone who is not logged in

## Data

The data comes from the [disease.sh API](https://disease.sh/v3/covid-19/countries) and covers 231 countries. The app keeps five columns: country, cases, deaths, recovered and active. Rows with a missing country name or active case number are removed.

## Built with

Python, Streamlit, pandas, requests, SQLite and bcrypt.

## Installation

You need Python 3 and Git.

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
python -m venv .venv
```

Activate the virtual environment:

```bash
.venv\Scripts\activate          # Windows
source .venv/bin/activate       # macOS / Linux
```

Install the packages:

```bash
pip install streamlit pandas requests bcrypt
```

## How to run

Run these commands from the project folder, in this order:

```bash
python fetch_data.py      # download and clean the data into DATA/raw.csv
python load_data.py       # load the CSV into the SQLite database
streamlit run main.py     # start the app
```

The app opens at `http://localhost:8501`. Fetching the data needs an internet connection.

## How to use

1. Register an account on the main page, then log in.
2. Choose a page from the sidebar:
   - **Data:** search and sort country records.
   - **Dashboard:** choose what to group by, a number to measure (such as cases) and the countries to compare.
   - **Manage:** add, edit or delete records.

## Project structure

```
.
├── main.py           # Start page: register and log in
├── users.py          # Registers users and checks login details
├── session.py        # Remembers who is logged in
├── record.py         # Gives the pages access to the records
├── fetch_data.py     # Downloads and cleans the data
├── load_data.py      # Loads the CSV into SQLite
├── pages/
│   ├── dashboard.py  # Charts and comparisons
│   ├── data.py       # Search and sort
│   └── manage.py     # Add, edit and delete
├── DATA/
│   └── raw.csv       # Cleaned data
└── .gitignore
```

## Database

| Table   | Purpose                | Columns                                  |
|---------|------------------------|------------------------------------------|
| users   | Stores accounts        | id, username (unique), password_hash     |
| records | Stores COVID-19 figures | country, cases, deaths, recovered, active |

SQL queries use `?` parameters to prevent SQL injection.

## Testing

Start the app and check the following by hand:

| Test                                   | Expected result                  |
|----------------------------------------|----------------------------------|
| Register a new account, then log in    | Login succeeds                   |
| Log in with a wrong password           | An error message is shown        |
| Open a page by URL without logging in  | A warning is shown and data is hidden |
| Select two countries on the Dashboard  | Charts compare the two countries |
| Add, edit and delete a record on Manage | Each change appears in the data |

## Limitations and future improvements

- Any logged-in user can change records. Administrator-only editing is planned.
- The figures are country totals from the time the data was fetched and do not update automatically.
- Data on other pandemics may be added later.

## Author

Priyesh Parekh (M01138773), BSc Data Science and Artificial Intelligence, 2026/27.