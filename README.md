# Ishtiyaq Alam Django Portfolio

This repository contains the Django portfolio application for Ishtiyaq Alam. The deployable project lives in `django_portfolio/`.

## Live site

https://ishtiyaq.vercel.app/

## Project structure

- `django_portfolio/` contains the Django project, portfolio app, templates, static files and deployment configuration.
- `.github/workflows/` contains repository automation.

## Run locally

```bash
cd django_portfolio
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Then visit `http://127.0.0.1:8000/`.
