# Neo Auth Django Example

A simple Django project demonstrating authentication with a neomorphic visual style.

## Features
- User sign up, login, and logout powered by Django's authentication system.
- Protected dashboard view requiring authentication.
- Neomorphism-inspired styling for cards, forms, and buttons.

## Getting Started
1. Create a virtual environment and install dependencies:
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
2. Apply database migrations and create a superuser if desired:
   ```bash
   python manage.py migrate
   python manage.py createsuperuser  # optional
   ```
3. Run the development server:
   ```bash
   python manage.py runserver
   ```
4. Visit `http://127.0.0.1:8000/` to explore the site.

## Styling
The neomorphic look is implemented in `core/static/core/styles.css`. Adjust colors, shadows, or spacing to customize the theme.
