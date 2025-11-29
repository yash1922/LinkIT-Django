# Bulk Mailer (Django)

Send personalized bulk emails using your own Gmail SMTP with templates and recipients from an Excel (.xlsx) or CSV file. Users can:
- Create and save multiple templates with placeholders like `{{first_name}}`
- Upload a contacts file with at least an `email` column
- Enter their Gmail address and App Password to send emails

## Quickstart (Windows / PowerShell)

1) Create and activate a virtual environment
```
py -m venv .venv
.venv\Scripts\Activate.ps1
```

2) Install dependencies
```
pip install -r requirements.txt
```

3) Initialize the database
```
python manage.py makemigrations
python manage.py migrate
```

4) (Optional) Create an admin user
```
python manage.py createsuperuser
```

5) Run the dev server
```
python manage.py runserver
```
Open http://127.0.0.1:8000/

## Using Gmail SMTP (App Password)

Do NOT use your normal Gmail password. You must enable 2‑Step Verification and create an App Password:
1. Go to your Google Account → Security
2. Enable 2‑Step Verification if not already
3. Open “App passwords”, create a new one for Mail
4. Copy the 16‑character password
5. In “Send Bulk Emails” page, set:
   - SMTP Host: `smtp.gmail.com`
   - SMTP Port: `587`
   - Use TLS: checked
   - From: your Gmail address
   - Password: the App Password

## File Format
- Supported: `.xlsx`, `.csv`
- Must include a column named `email`
- Any additional columns may be used in templates: e.g., `{{first_name}}`, `{{company}}`

## Database
SQLite is configured by default for simplicity (`db.sqlite3`). For production, switch to PostgreSQL by updating `DATABASES` in `bulkmailer/settings.py`.


