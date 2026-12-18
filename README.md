# Smart Task Manager

> **Live demo:** <https://momenelagamy.pythonanywhere.com>
>
> Demo login - Email: `demo@demo.com` | Password: `Demo1234!`
>
> Seeded with realistic data so every page has something to show.



A Django project for managing projects and tasks with a REST API, a server-rendered web UI, team chat models and an optional AI assistant.

## What is in the code

| Area | What exists |
|---|---|
| `users` | Custom user model (`CustomUser`) and `UserProfile`; register, login, logout, profile, team and invite endpoints; JWT token endpoints |
| `projects` | `Project` model, REST API at `/projects/api/`, HTML page |
| `tasks` | `Task`, `Comment`, `Attachment` and `Tag` models; REST API at `/tasks/api/` (tasks, comments, attachments, tags) |
| `chat` | Chat rooms, messages and reactions models and API; AI chat and team chat pages |
| `analytics`, `dashboard` | Report, productivity, time-tracking and dashboard models with API endpoints |
| `notifications` | Notification model and list, count and mark-read endpoints |
| `ai_assistant` | Endpoints for AI chat, task suggestions, productivity report, project summary and task generation. They call Groq or OpenAI and need an API key |
| `payments`, `integrations` | Routes for Stripe, PayPal, Mada, Google Calendar and Slack. Not verified; treat as unfinished |
| `audit` | `AuditLog` model |

Authentication is JWT (Simple JWT) plus Django sessions. The database is SQLite.

## Tech stack

Python, Django 5.2, Django REST Framework, Simple JWT, python-dotenv, SQLite, plus the `openai` and `groq` client libraries.

## Setup

Requirements: Python 3.10+.

```bash
git clone https://github.com/Momen-elagamy/smart_task_manager.git
cd smart_task_manager
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Configure the environment **before running the server**. There is no `.env.example`. The app reads a `.env` file in the project root and will not start without `SECRET_KEY`. Use your own values:

```env
SECRET_KEY=your-secret-key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
# Optional, for the AI assistant:
GROQ_API_KEY=
GROQ_CHAT_MODEL=
OPENAI_API_KEY=
```

Then:

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000/.

## Main routes

- Web pages: `/`, `/tasks/`, `/projects/`, `/chat/`, `/analytics/`, `/dashboard/`, `/ai/`, `/notifications/page/`
- Auth API: `/api/users/register/`, `/api/users/login/`, `/api/users/token/`, `/api/token/refresh/`
- Resource APIs: `/tasks/api/`, `/projects/api/`, `/chat/api/`, `/analytics/api/`

API routes require authentication by default.

## Tests

```bash
python manage.py test
```

Current result: 24 tests run, 16 fail or error, all in `tasks/test_week2_features.py` (attachments and comments). The failing tests report `405 Method Not Allowed` on POST to the comment and attachment endpoints, and the `Attachment` model lacks the size and file-type limits those tests check. Treat attachments and comments as incomplete. The other tests pass.

## Verification note

Checked on Python 3.10 in a clean virtual environment with `pip install -r requirements.txt`, using the repository's own SQLite settings (nothing swapped). `migrate` completed, the server started, `/` and `/api/users/login/` returned HTTP 200 and `/tasks/api/tasks/` returned 401 without a token. The test result above comes from the same environment. AI, payment, Google Calendar and Slack features were not tested.
