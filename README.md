# Logistica Simplica – Proof of Concept

A simple, local prototype of the proposed Logistica Simplica shipment-management system. It demonstrates the main workflow: shipment booking, driver assignment, delivery-status updates, proof-of-delivery upload, customer tracking, and basic reports.

> **Note:** This is a classroom Proof of Concept, not a production-ready logistics platform. It runs locally on one computer and uses SQLite for its database.

## What you need

- Windows 10 or Windows 11
- Python 3.10 or newer
- Internet connection for installing the Python packages the first time
- Google Chrome, Microsoft Edge, or another web browser

## Get the project

You can either download the repository as a ZIP from GitHub (**Code → Download ZIP**) and extract it, or clone it using Git:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd logistica-simplica-poc
```

Replace `YOUR_GITHUB_REPOSITORY_URL` with the URL of your GitHub repository.

## Run it on Windows (easiest way)

1. Open the project folder you downloaded or cloned.
2. If Python is not installed, download it from <https://www.python.org/downloads/windows/>. During installation, tick **Add Python to PATH**.
3. Double-click **`run_windows.bat`**.
4. Wait for the Command Prompt window to install Flask and start the app.
5. Keep that Command Prompt window open while using the system.
6. Open your browser and visit **<http://127.0.0.1:5000>**.
7. Log in using one of the demo accounts below.

**Do not double-click `app.py`.** Start the application with `run_windows.bat`.

## Alternative: run it using Command Prompt

Open Command Prompt inside the project folder and enter:

```bat
py -m pip install -r requirements.txt
py app.py
```

If the `py` command is not available, try `python` instead:

```bat
python -m pip install -r requirements.txt
python app.py
```

Then open <http://127.0.0.1:5000> in your browser.

## Demo accounts

| Role | Username | Password |
|---|---|---|
| Office Staff | `office` | `office123` |
| Dispatcher | `dispatch` | `dispatch123` |
| Driver | `driver1` | `driver123` |
| Support | `support` | `support123` |
| Customer | `customer` | `customer123` |
| Admin | `admin` | `admin123` |

These are demonstration credentials only. Do not use them for a real deployment.

## Suggested demo workflow

1. Sign in as **Office Staff** (`office`) and create a shipment.
2. Sign out, then sign in as **Dispatcher** (`dispatch`) and assign the shipment to `driver1`.
3. Sign out, then sign in as **Driver** (`driver1`) and update the shipment status.
4. Upload a sample Proof of Delivery file when completing the delivery.
5. Sign in as **Customer** (`customer`) and track the shipment using its tracking number.
6. Sign in as **Admin** (`admin`) to view reports and recorded activities.

## Stop the application

Return to the Command Prompt window running the app and press **Ctrl + C**. Close the window after the application stops. To run it again, double-click `run_windows.bat` and revisit <http://127.0.0.1:5000>.

## Troubleshooting

### `ModuleNotFoundError: No module named 'flask'`

Open Command Prompt in the project folder and run:

```bat
py -m pip install -r requirements.txt
```

Then start the app with `py app.py` or double-click `run_windows.bat`.

### `'py' is not recognized`

Install Python from <https://www.python.org/downloads/windows/> and make sure **Add Python to PATH** is checked. Reopen Command Prompt after installation. You can also try using `python` instead of `py`.

### The browser cannot open the page

- Make sure the Command Prompt window is still open.
- Check that the app started without an error message.
- Confirm the address is exactly <http://127.0.0.1:5000>.

## Technology used

- **Python / Flask:** application backend and web routes
- **SQLite:** local database
- **HTML/CSS:** browser interface rendered by the application

The prototype uses simplified local implementations in place of some enterprise architecture components described in the project documentation. It is intended to demonstrate core workflows, not to claim that every proposed production component has been deployed.

## Repository contents

```text
logistica-simplica-poc/
├── app.py              # Main Flask application
├── requirements.txt    # Python dependencies
├── run_windows.bat     # Windows launcher
├── README.md           # Setup and usage guide
└── .gitignore          # Excludes local/runtime files
```
