# Password Security Tool — Backend

A lightweight Flask backend that powers a password strength checker and secure password generator, serving a static frontend from the same app.

## Features

- **Strength check** — scores a password out of 7 based on length, uppercase/lowercase mix, digits, and special characters, and returns human-readable feedback for each criterion.
- **Common password detection** — flags passwords found in `common_passwords.txt`.
- **Secure generation** — generates random passwords using Python's `secrets` module (cryptographically secure), with configurable length.
- **Static frontend serving** — serves the `frontend/` folder (HTML/CSS/JS) directly from Flask.

## Project structure

```
backend/
├── app.py                  # Flask app and routes
├── password_checker.py     # Strength scoring + common password check
├── password_generator.py   # Secure password generator
├── common_passwords.txt    # Wordlist used for the common-password check
├── requirements.txt        # Python dependencies
├── Procfile                 # For deployment (e.g. Heroku) via gunicorn
└── frontend/
    ├── index.html
    ├── style.css
    └── script.js
```

## Requirements

- Python 3.8+
- pip

## Setup

1. Clone the repo and move into the backend folder:
   ```bash
   git clone https://github.com/keerthi418/password-security-tool.git
   cd password-security-tool/backend
   ```

2. (Recommended) create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate   # Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Make sure `common_passwords.txt` is present in the `backend/` folder (used by the common-password check).

## Running locally

```bash
python app.py
```

The app starts at **http://127.0.0.1:5000** and serves both the API and the frontend UI.

## API Endpoints

### `POST /check`
Checks the strength of a password.

**Request body:**
```json
{ "password": "YourPassword123!" }
```

**Response:**
```json
{
  "strength": "STRONG",
  "score": 7,
  "feedback": [
    "✓ Good length",
    "✓ Contains uppercase letters",
    "✓ Contains lowercase letters",
    "✓ Contains numbers",
    "✓ Contains special characters"
  ],
  "common_check": "✓ Not in common passwords database",
  "is_unique": true
}
```

### `POST /generate` (also accepts `GET`)
Generates a secure random password.

**Request body (optional):**
```json
{ "length": 16 }
```

**Response:**
```json
{
  "password": "kX9!mQ2@pL7#vN4z",
  "strength": "STRONG",
  "score": 7
}
```

### `GET /`
Serves the frontend UI (`frontend/index.html`).

## Deployment

The included `Procfile` runs the app with `gunicorn` for platform-as-a-service deployment (e.g. Heroku, Render):

```
web: gunicorn app:app
```

## Notes

- CORS is enabled (`flask-cors`) so the frontend can be served separately if needed.
- The frontend's `script.js` currently points to `http://127.0.0.1:5000` — update this if you deploy the backend elsewhere.
