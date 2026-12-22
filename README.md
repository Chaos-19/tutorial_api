# Tutorial API

A Django REST API for managing programming tutorials, quizzes and interview questions. It supports multiple content languages, rich media through Cloudinary, and AI-assisted HTML to Markdown conversion.

Live demo: https://tutorial-api-7nw2.onrender.com

## Features

- Tutorial management organized by category, course, section and lesson
- Quiz system with questions and multiple-choice options
- Interview questions and answers
- Media management through Cloudinary
- HTML to Markdown conversion (Gemini API plus custom logic)
- Admin dashboard for content management
- Filtering and pagination
- CORS support
- Custom permissions (admin write, public read)
- Data seeding commands

## Tech stack

- Python 3.10+, Django 5.1, Django REST Framework
- drf-nested-routers, django-filter, django-cors-headers
- PostgreSQL through dj-database-url (SQLite works for development)
- Cloudinary for images and media
- Gunicorn and WhiteNoise for deployment
- google-genai for the Markdown conversion helper

## Project layout

```
tutorial_api/      # settings, root urls, wsgi
src/               # tutorials: categories, courses, sections, lessons
quiz/              # quizzes, questions, options
interview_question/# interview questions
Endpoints.md       # endpoint reference
build.sh           # deployment build script
```

## Getting started

1. Clone and create a virtual environment:

```bash
git clone https://github.com/Chaos-19/tutorial_api.git
cd tutorial_api
python -m venv venv
# Windows
venv\Scripts\activate
# Linux or macOS
source venv/bin/activate
pip install -r requirements.txt
```

2. Create `.env` in the project root:

```
DEBUG=True
SECRET_KEY=your-django-secret
DATABASE_URL=postgres://user:password@localhost:5432/dbname
CLOUD_NAME=your-cloudinary-cloud
API_KEY=your-cloudinary-api-key
API_SECRET=your-cloudinary-api-secret
ALLOWED_HOSTS=localhost,127.0.0.1
CORS_ALLOWED_ORIGINS=http://localhost:3000
```

3. Migrate, seed (optional) and run:

```bash
python manage.py migrate
python manage.py seed_db            # tutorials
python manage.py seed_quiz_db       # quizzes
python manage.py seed_interview_db  # interview questions
python manage.py runserver
```

API at `http://127.0.0.1:8000/`, admin at `/admin/`.

## Testing

```bash
python manage.py test
```

## Endpoints

See `Endpoints.md`, or the browsable API while the server runs.

## Deployment

- Set `DEBUG=False` and the production `ALLOWED_HOSTS`
- Use PostgreSQL in production
- Build with `build.sh`, serve with Gunicorn

## License

MIT
