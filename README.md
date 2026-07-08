# Task Manager REST API

A beginner-friendly backend project built with Python, Django, Django REST Framework, and SQLite.

## Features
- Create tasks
- View all tasks or one task
- Update tasks
- Delete tasks
- Status and priority fields
- Due dates
- Search, status filtering, and priority filtering
- Input validation
- SQLite persistence

## Setup

```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

## Endpoints
- GET/POST `/api/tasks/`
- GET/PUT/PATCH/DELETE `/api/tasks/<id>/`

Examples:
- `/api/tasks/?status=TODO`
- `/api/tasks/?priority=HIGH`
- `/api/tasks/?search=python`

## Resume Description
**Task Manager REST API | Python, Django, Django REST Framework, SQLite**
- Developed RESTful CRUD APIs for task management with status, priority, due-date tracking, filtering, and search.
- Implemented Django ORM-based persistence, serializer validation, and structured error handling for reliable API operations.
