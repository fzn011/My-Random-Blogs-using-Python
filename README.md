# My Random Blogs (Flask)

A simple multi-user blog web application built with Flask. Users can register, log in, and comment on posts. The first registered user becomes the admin and can create, edit, or delete blog posts via protected routes.

## Features
- User registration and login (secure password hashing with PBKDF2)
- Admin-only blog post management (create/edit/delete)
- Rich text editor for posts using Flask-CKEditor
- Comment system for each post
- Gravatar profile images for commenters
- SQLite database for local development
- Gunicorn-ready for production deployment

## Tech Stack
- **Backend:** Flask 2.3.x, Flask-Login, Flask-SQLAlchemy
- **Frontend:** Jinja2 templates, Bootstrap-Flask, custom CSS
- **Database:** SQLite (local), optional Postgres for deployment
- **Deployment:** Gunicorn, Render / Heroku-style setup

## Project Structure
├── main.py
├── forms.py
├── requirements.txt
├── Procfile
├── runtime.txt / .python-version
├── templates/
└── static/

