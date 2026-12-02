# Django Authentication Website

A small Django project with:
- Registration (first name, last name, username, email, password)
- Login
- Logout confirmation page
- Protected home page
- A separate customized CSS file for each page
- Navigation bar and logout button on the home page

## Run locally

1. Install Python 3.10+.
2. Open a terminal in this project folder.
3. Create and activate a virtual environment (recommended):
   - Windows: `py -m venv venv` then `venv\Scripts\activate`
   - macOS/Linux: `python3 -m venv venv` then `source venv/bin/activate`
4. Install dependencies: `pip install -r requirements.txt`
5. Create the database: `python manage.py migrate`
6. Start the server: `python manage.py runserver`
7. Visit http://127.0.0.1:8000/

Create a superuser if you want to use Django's admin:
`python manage.py createsuperuser`

## Pages

- `/` — protected home page (redirects to login if signed out)
- `/login/` — login
- `/register/` — create an account
- `/logout/` — logs out and displays the logout page

## Upload to GitHub

Create a new GitHub repository, then upload the contents of this folder (not just the ZIP).
Do not upload your local `venv/`, database file, or secret production credentials.
Before deploying publicly, set a secure `SECRET_KEY`, set `DEBUG = False`, and configure `ALLOWED_HOSTS`.
