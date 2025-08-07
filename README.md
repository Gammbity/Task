# Task Project

A Django-based web application with user management and Celery integration.

## Features

- User authentication and management
- RESTful API endpoints
- Asynchronous task processing with Celery
- SQLite database for development

## Project Structure

## Setup

1. **Clone the repository:**
   ```sh
   git clone <repo-url>
   cd Task

python3 -m venv venv

source venv/bin/activate ## for Linux 
venv/Scripts/activate ## for Windows

pip install -r requirements.txt
python3 manage.py migrate
python3 manage.py createsuperuser # create admin user
python3 manage.py runserver

   ```celery -A config worker --loglevel=info
