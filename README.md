# Task Management API

A production-grade REST API for managing tasks with user authentication and status workflows.

Built with **Python**, **FastAPI**, **PostgreSQL**, and **SQLAlchemy**.

## Features

- **JWT Authentication** — register, login, protected routes
- **Full CRUD** — create, read, update, delete tasks
- **Status Workflow** — todo → in_progress → done (enforced transitions)
- **Priority Levels** — low, medium, high
- **Filtering** — filter tasks by status or priority
- **Auto Docs** — Swagger UI at `/docs`

## Tech Stack

- Python 3.11+
- FastAPI
- PostgreSQL
- SQLAlchemy (ORM)
- Pydantic (validation)
- JWT (python-jose)
- Bcrypt (passlib)
- Alembic (migrations)

## Project Structure

```
task-api/
├── app/
│   ├── core/
│   │   ├── auth.py        # JWT auth, password hashing
│   │   ├── config.py      # Environment settings
│   │   └── database.py    # DB connection, session
│   ├── models/
│   │   ├── user.py        # User SQLAlchemy model
│   │   └── task.py        # Task model + status/priority enums
│   ├── schemas/
│   │   ├── user.py        # Pydantic schemas for users
│   │   └── task.py        # Pydantic schemas for tasks
│   ├── routers/
│   │   ├── auth.py        # /auth/register, /auth/login
│   │   ├── tasks.py       # /tasks CRUD + status workflow
│   │   └── users.py       # /users/me
│   └── main.py            # App entry point
├── requirements.txt
└── .env.example
```

## Getting Started

### 1. Clone and install

```bash
git clone <repo-url>
cd task-api
pip install -r requirements.txt
```

### 2. Set up environment

```bash
cp .env.example .env
# Edit .env with your PostgreSQL credentials
```

### 3. Run the server

```bash
uvicorn app.main:app --reload
```

### 4. Open docs

```
http://localhost:8000/docs
```

## API Endpoints

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/register` | Register a new user |
| POST | `/auth/login` | Login and get JWT token |

### Tasks
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/tasks/` | Create a task |
| GET | `/tasks/` | Get all your tasks (filter by status/priority) |
| GET | `/tasks/{id}` | Get a single task |
| PATCH | `/tasks/{id}` | Update task details |
| PATCH | `/tasks/{id}/status` | Move task through workflow |
| DELETE | `/tasks/{id}` | Delete a task |

### Users
| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/users/me` | Get current user profile |

## Status Workflow

```
todo → in_progress → done
         ↑               |
         └───────────────┘
```

Transitions are enforced — you cannot skip steps.

## Author

**Chisom Worlu** — github.com/Chisomworlu12
