# Nemo

Nemo is a campus lost-and-found web application for university and college students. Students can report lost or found items, browse and filter open listings, and message reporters without exposing personal contact details on the public site.

## Features

- **Report lost or found items (`/report`):** Submit an item's type (`Lost` or `Found`), category, place, date, description, and private contact info. After submitting, you receive a one-time **secret code**.
- **Search and filter (`/`):** Search open items by keyword and filter by type (`Lost and found`, `Lost`, `Found`) or category (`Electronics`, `ID and cards`, `Keys`, `Books and notes`, `Bags`, `Clothing`, `Other`).
- **Automatic match suggestions (`/items/<id>`):** Each item page suggests potential matching opposite-type items based on category and keywords.
- **Private contact & claim messages:** Reporter phone/email is never shown publicly (only visible to the admin). Anyone can leave a claim message on an item page; the reporter uses their **secret code** to read messages and mark the item as returned.
- **Admin dashboard (`/admin`):** Protected by `ADMIN_PIN` to view all items and claim counts, delete listings, or export data as CSV (`/admin/export.csv`).
- **Public JSON endpoint (`/api/items`):** Returns open items in JSON format with public fields only.

## Setup

### Prerequisites (on a fresh laptop)

- **Python 3.10+** (during Windows installation, check **"Add Python to PATH"**)
- **Git**

### Installation Steps

1. **Clone the repository and enter the folder:**
   ```bash
   git clone https://github.com/PannagaBhat71/nemo.git
   cd nemo
   ```

2. **Create and activate a virtual environment:**
   - Windows (PowerShell):
     ```powershell
     python -m venv .venv
     .\.venv\Scripts\Activate.ps1
     ```
   - macOS / Linux:
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   - Windows (PowerShell):
     ```powershell
     Copy-Item .env.example .env
     ```
   - macOS / Linux:
     ```bash
     cp .env.example .env
     ```
   Open `.env` and set your own `SECRET_KEY` and `ADMIN_PIN`.

5. **Initialize the SQLite database:**
   ```bash
   python setup_db.py --sample
   ```
   *(Use `python setup_db.py` without `--sample` to start with an empty database.)*

6. **Start the server:**
   ```bash
   python run.py
   ```

7. **Open in your browser:**
   Visit `http://127.0.0.1:5050`.

## Settings

Configured in `.env` (see `.env.example`). If `SECRET_KEY` or `ADMIN_PIN` is missing, `run.py` will not start.

| Variable | Required | Default | Description |
|---|---|---|---|
| `SECRET_KEY` | Yes | — | Secret key used by Flask (`app/__init__.py`) to sign session cookies and flash messages. |
| `ADMIN_PIN` | Yes | — | PIN checked at `/admin/login` (`app/admin.py`) to access `/admin` and CSV export. |
| `PORT` | No | `5050` | Local port on `127.0.0.1` that `run.py` listens on. |
| `HIDE_AFTER_DAYS` | No | `30` | Days an unreturned item stays visible in public listings, `/api/items`, and match suggestions (`app/items.py`). |

## Project Structure

```text
nemo/
├── app/
│   ├── static/
│   │   └── style.css          # Stylesheet
│   ├── templates/             # Jinja2 HTML templates
│   ├── __init__.py            # Flask app factory and config
│   ├── admin.py               # Admin routes (login, list, delete, CSV export)
│   ├── db.py                  # SQLite connection and item helpers
│   ├── items.py               # Public routes, claims, secret-code management, /api/items
│   ├── matcher.py             # Lost/found matching logic
│   └── schema.sql             # SQLite database schema
├── data/
│   └── sample_items.csv       # Sample items loaded by setup_db.py --sample
├── docs/
│   └── screenshots/           # App screenshots
├── tests/
│   └── test_app.py            # Automated tests
├── .env.example               # Example environment configuration
├── .gitignore                 # Git ignore rules
├── LICENSE                    # Project license
├── requirements.txt           # Python dependencies (Flask, python-dotenv)
├── run.py                     # Server entry point
└── setup_db.py                # Database setup and sample data script
```

## Screenshots

### Home Page (Open Items & Filters)
![Home Page](docs/screenshots/home.png)

### Report an Item
![Report an Item](docs/screenshots/report.png)

### Item Detail & Secret-Code Messages
![Item Detail](docs/screenshots/item-detail.png)
