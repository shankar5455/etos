# ETOS — Employee Training & Onboarding System

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Django](https://img.shields.io/badge/Django-5.x-0C4B33)
![Status](https://img.shields.io/badge/status-active-success)

A role-based Django web application for managing employee onboarding and training workflows across **HR**, **Trainer**, and **Employee** personas.

## Features

- Role-aware login/redirect flow (HR, Trainer, Employee)
- Course lifecycle management (create, list, edit, delete)
- Trainer assignment to courses
- Employee self-registration to available courses
- Trainer view of assigned courses and enrolled employees
- Material upload for courses
- Trainer feedback capture
- Basic chatbot endpoint powered by Google Generative AI

## Tech Stack

| Category | Technologies |
|---|---|
| Backend | Python, Django (project generated with Django 5.1.x) |
| Database | SQLite (default `db.sqlite3`) |
| Frontend | Django Templates, HTML/CSS, Bootstrap (CDN), Font Awesome (CDN) |
| AI Integration | `google-generativeai` (Gemini model usage in `hr/views.py`) |
| Package Management | `pip` + `requirements.txt` |
| Runtime/Server Interface | WSGI (`ETOS/wsgi.py`), ASGI (`ETOS/asgi.py`) |

## Project Structure

```text
/home/runner/work/etos/etos
├── ETOS/                  # Django project config (settings, URLs, ASGI/WSGI)
├── hr/                    # HR domain: auth flow, course management, chatbot, feedback form handling
├── employee/              # Employee domain: course registration/dashboard
├── trainer/               # Trainer domain: assigned courses and enrolled employee views
├── templates/             # UI templates grouped by domain
├── media/                 # Uploaded materials
├── manage.py              # Django CLI entrypoint
├── requirements.txt       # Python dependencies
└── README.md
```

## Installation

1. Clone the repository and move into the project root:

```bash
git clone https://github.com/pillyigshankar/etos.git
cd etos
```

2. Create and activate a virtual environment:

```bash
python -m venv .venv
# Unix/macOS
source .venv/bin/activate
# Windows
.venv\Scripts\activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

4. Ensure Django is installed (the app requires Django; if missing from your environment):

```bash
pip install "Django>=5.1,<5.2"
```

5. Apply migrations and run the app:

```bash
python manage.py migrate
python manage.py runserver
```

## Environment Variables

> Current codebase primarily uses hardcoded settings; the table below documents what is effectively required/recommended for production readiness.

| Variable | Required Now | Purpose | Example |
|---|---|---|---|
| `DJANGO_SETTINGS_MODULE` | Optional (set by `manage.py`) | Django settings module | `ETOS.settings` |
| `SECRET_KEY` | Not env-driven currently (recommended) | Django cryptographic secret | `your-strong-secret` |
| `DEBUG` | Not env-driven currently (recommended) | Debug mode toggle | `False` |
| `ALLOWED_HOSTS` | Not env-driven currently (recommended) | Allowed host/domain list | `localhost,127.0.0.1` |
| `DATABASE_URL` | Not used currently (recommended) | External DB config for production | `postgres://...` |
| `GEMINI_API_KEY` | Not env-driven currently (recommended) | API key for chatbot integration | `AIza...` |

## Running the Project

```bash
# Development server
python manage.py runserver

# Create/apply migrations
python manage.py makemigrations
python manage.py migrate

# Django checks
python manage.py check
```

## Build Instructions

This project does not define a separate build pipeline. For production, typical Django packaging steps are:

```bash
python manage.py collectstatic --noinput
python manage.py migrate
```

## Docker Setup

No `Dockerfile` or `docker-compose.yml` was found in this repository.

## API Documentation

This is primarily a server-rendered Django app (template-driven), not a REST API service.

### Notable routes

- `/` → landing page
- `/register/`, `/login/`, `/logout/` → authentication flow
- `/create-course/`, `/courses/` → HR course management
- `/employee/available_courses/` → employee course discovery
- `/trainer/trainer/courses/` → trainer-assigned courses
- `/chatbot_view/` → chatbot endpoint (returns JSON on POST)

## Database Setup

- Default DB: SQLite (`db.sqlite3`)
- ORM models live in:
  - `hr/models.py`
  - `employee/models.py`
  - `trainer/models.py` (currently minimal)

Commands:

```bash
python manage.py makemigrations
python manage.py migrate
```

## Testing

```bash
python manage.py test
```

Current repository tests are placeholder files (`tests.py` in each app) with no real assertions.

## Deployment

No explicit deployment config (Procfile, container config, IaC, CI release workflow) was detected.

A typical production deployment path would include:
- Gunicorn/Uvicorn app server
- Reverse proxy (Nginx)
- Environment-based settings
- PostgreSQL instead of SQLite
- Static/media handling via object storage or CDN

## Screenshots / Demo

No screenshot assets were found.

- `docs/screenshots/home.png` *(placeholder)*
- `docs/screenshots/course-list.png` *(placeholder)*
- `docs/screenshots/trainer-dashboard.png` *(placeholder)*

## Troubleshooting

- **`ModuleNotFoundError: No module named 'django'`**
  - Install Django explicitly: `pip install "Django>=5.1,<5.2"`
- **Chatbot unavailable message**
  - Gemini configuration can fail if API key/model setup is invalid.
- **Static files not loading in production**
  - Run `collectstatic` and configure static serving.
- **Media uploads not accessible**
  - Ensure `MEDIA_ROOT` exists and media serving is configured.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make focused changes with tests (where possible)
4. Run checks locally
5. Open a pull request with context and screenshots (if UI changes)

## License

No `LICENSE` file was detected. Treat the project as **all rights reserved** until a license is added.

## Author

- **Shankar** (GitHub: `pillyigshankar`; recent commit author alias: `shankar5455`) inferred from repository metadata.

---

## Recommendations (Project Improvements)

### 1) Project structure improvements

- Add a dedicated `static/` directory (referenced in settings but not present)
- Split `hr/views.py` into smaller modules (auth, courses, chatbot, feedback)
- Introduce a `docs/` folder for architecture and setup references

### 2) Missing documentation

- Add architecture overview (role flows and data model)
- Add endpoint/route catalog with expected methods and auth
- Add contributor setup guide (dev prerequisites, coding standards)

### 3) Missing scripts/configuration

- Add `requirements-dev.txt` (formatting, linting, test tooling)
- Add task runner targets (e.g., `Makefile` with `run`, `test`, `lint`)
- Pin Django and other core runtime dependencies explicitly

### 4) Security concerns

- **Critical:** hardcoded Django `SECRET_KEY` in `ETOS/settings.py`
- **Critical:** hardcoded Gemini API key in `hr/views.py`
- `DEBUG=True` in committed settings
- No environment-based secret management (`.env.example` missing)

### 5) CI/CD recommendations

- Add GitHub Actions workflow for:
  - dependency install
  - `python manage.py check`
  - `python manage.py test`
  - optional lint/format checks
- Add deployment workflow once hosting target is defined

