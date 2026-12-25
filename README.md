# Nemo

Nemo is a campus lost-and-found web application for university and college students. Students can report lost or found items, browse and filter open listings, and message reporters without exposing personal contact details on the public site.

## Features

- **Report lost or found items:** Fill out a short form on `/report` with what happened (`Lost` or `Found`), category, place, date, description, and your phone or email.
- **Secret code to check your inbox:** After you report an item, Nemo gives you a one-time **secret code**. Keep this code safe—you need to enter it on the item's page to open your inbox, read messages sent to you, and mark the item as returned.
- **Send messages without showing contact info:** Anyone who finds or recognizes an item can send a message on the item's page. Your phone or email is never shown on the website (only the admin can see it).
- **Search and filter items:** On the home page (`/`), search by keyword and filter by type (`Lost and found`, `Lost`, or `Found`) or category (`Electronics`, `ID and cards`, `Keys`, `Books and notes`, `Bags`, `Clothing`, `Other`).
- **Possible matches:** Each item page automatically suggests similar opposite-type items (for example, a matching found item on a lost item's page).
- **Admin dashboard (`/admin`):** Protected by an admin PIN so staff can view all items, see how many messages each item has, delete posts, or download a CSV file (`/admin/export.csv`).
- **JSON item feed (`/api/items`):** Lets other tools read open items in JSON format without any private contact details or secret codes.

## Setup

### Prerequisites (on a fresh laptop)

- **Python 3.10+** (on Windows, check **"Add Python to PATH"** during install)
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

4. **Create your `.env` settings file:**
   - Windows (PowerShell):
     ```powershell
     Copy-Item .env.example .env
     ```
   - macOS / Linux:
     ```bash
     cp .env.example .env
     ```
   Open `.env` and set your own `SECRET_KEY` and `ADMIN_PIN`.

5. **Create the database:**
   ```bash
   python setup_db.py --sample
   ```
   *(Run `python setup_db.py` without `--sample` if you want an empty database.)*

6. **Start the server:**
   ```bash
   python run.py
   ```

7. **Open in your browser:**
   Visit `http://127.0.0.1:5050`.

## Settings

All settings live in your `.env` file (copied from `.env.example`). If `SECRET_KEY` or `ADMIN_PIN` is missing, `run.py` will not start.

| Setting | Required | Default | What it does |
|---|---|---|---|
| `SECRET_KEY` | Yes | — | Keeps browser login cookies and status messages secure and tamper-proof. Set this to any long random text. |
| `ADMIN_PIN` | Yes | — | The PIN you enter at `/admin/login` to open the admin dashboard and download the CSV report. |
| `PORT` | No | `5050` | The port number the website runs on (for example, `5050` opens at `http://127.0.0.1:5050`). |
| `HIDE_AFTER_DAYS` | No | `30` | How many days an unreturned item stays visible on the home page. Older items are hidden from public view after this many days. |

## Project Structure

```text
nemo/
├── app/
│   ├── static/
│   │   └── style.css          # Stylesheet
│   ├── templates/             # HTML pages
│   ├── __init__.py            # App setup and configuration
│   ├── admin.py               # Admin login, dashboard, delete, and CSV export
│   ├── db.py                  # SQLite database helpers
│   ├── items.py               # Public pages, inbox messages, and /api/items
│   ├── matcher.py             # Finds possible matching lost/found items
│   └── schema.sql             # Database table definitions
├── data/
│   └── sample_items.csv       # Sample items loaded by setup_db.py --sample
├── docs/
│   └── screenshots/           # App screenshots
├── tests/
│   └── test_app.py            # Automated tests
├── .env.example               # Example settings file
├── .gitignore                 # Files ignored by Git
├── LICENSE                    # MIT License
├── requirements.txt           # Python packages (Flask, python-dotenv)
├── run.py                     # Starts the web server
└── setup_db.py                # Creates the SQLite database
```

## Screenshots

### Home Page
![Home Page](docs/screenshots/home.png)

### Filter by Type (Lost / Found)
![Filter by Type](docs/screenshots/type-filter.png)

### Filtered Results (Found Items)
![Filtered Results](docs/screenshots/filtered-found.png)

### Report an Item
![Report an Item](docs/screenshots/report.png)

### Send a Message on an Item Page
![Send a Message](docs/screenshots/claim-message.png)

### Check Inbox with Secret Code
![Secret Code Inbox](docs/screenshots/item-detail.png)

## License

This project is licensed under the [MIT License](LICENSE).
