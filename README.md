# San Francisco Movies Map API

A full-stack application that visualizes San Francisco movie filming locations on an interactive map.

## Architecture
This project implements the Back-end track requirement utilizing a REST-like JSON API built with Django and Django REST Framework, paired with a lightweight frontend using Leaflet.js.

## Setup & Running Locally
1. `python -m venv venv`
2. Activate your environment: `source venv/bin/activate` (Mac/Linux) or `venv\Scripts\activate` (Windows)
3. `pip install -r requirements.txt`
4. Place `Film_Locations_in_San_Francisco_20260823.csv` in this root directory.
5. Apply database migrations: `python manage.py migrate`
6. Ingest the dataset: `python manage.py load_movies`
7. Start the server: `python manage.py runserver`

## Developer Details
* **Name**: Archit Kumar Dhar
* **Role**: Systems Analyst / Backend Developer
