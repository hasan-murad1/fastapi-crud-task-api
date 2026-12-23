# Task API

A small to-do list API built with FastAPI. You can create, read, update and delete tasks (full CRUD). Tasks are stored in a SQLite database, so they survive a server restart.

Built for the FlyRank Internship, Backend Track, Weeks 2 and 3.

## How to run

You need Python 3.10 or newer.

```bash
git clone https://github.com/hasan-murad1/fastapi-crud-task-api.git
cd fastapi-crud-task-api
python -m venv venv
venv\Scripts\activate        # on Mac/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Start the server with one command:

```bash
fastapi dev main.py
```

The API runs at http://localhost:8000 and the interactive docs are at http://localhost:8000/docs.

### Database (Postgres in Docker)

```bash
docker run --name taskdb -e POSTGRES_PASSWORD=dev -e POSTGRES_DB=tasks -p 5433:5432 -v taskdata:/var/lib/postgresql -d postgres
```

Port 5433 is used because I already have a local PostgreSQL on 5432. The volume is mounted at `/var/lib/postgresql` because Postgres 18 and newer images no longer accept `/var/lib/postgresql/data`.

## Database

The API stores tasks in SQLite, using Python's built-in `sqlite3` module.

**Why SQLite:** the whole database is one file, there's no server to install or run, and the data stays after a restart. That's all a small API like this needs.

**Where it lives:** `tasks.db` in the project folder. It's created automatically the first time the server starts, along with the `tasks` table and three example tasks. The examples are only added when the table is empty, so restarting doesn't duplicate them. The file is in `.gitignore`, so every clone starts with a fresh database.

The `tasks` table:

| Column | Type | Notes |
|---|---|---|
| id | INTEGER | primary key, set by the database |
| title | TEXT | required |
| done | BOOLEAN | stored as 0 or 1, returned as true or false |

All queries use `?` placeholders, so user input is never pasted into the SQL text.

### Looking at the data

I opened `tasks.db` in DB Browser for SQLite:

![DB Browser](docs/db-browser.png)

One query I ran by hand:

```sql
SELECT COUNT(*) FROM tasks;
```

It returned 4: the three seeded tasks plus one I created through the API. After running `UPDATE tasks SET done = 1;` in DB Browser, `GET /tasks` showed every task as done straight away, without restarting the server, because the API and DB Browser read the same file.

## Endpoints

| Method | Path | What it does | Success | Errors |
|---|---|---|---|---|
| GET | `/` | Describes the API | 200 | |
| GET | `/health` | Checks that the server is running | 200 | |
| GET | `/tasks` | Lists all tasks | 200 | |
| GET | `/tasks/{id}` | Gets one task | 200 | 404 if the id doesn't exist |
| POST | `/tasks` | Creates a task. Body: `{"title": "Buy milk"}` | 201 | 400 if title is missing or empty |
| PUT | `/tasks/{id}` | Updates title and/or done. Body: `{"done": true}` | 200 | 404 unknown id, 400 empty body or empty title |
| DELETE | `/tasks/{id}` | Deletes a task | 204 | 404 if the id doesn't exist |

Every error comes back as JSON, for example `{"error": "Task 99 not found"}`.

## Example request

```
> curl -i -X POST http://localhost:8000/tasks -H "Content-Type: application/json" -d "{\"title\":\"Buy milk\"}"

HTTP/1.1 201 Created
date: Mon, 14 Dec 2026 07:54:38 GMT
server: uvicorn
content-length: 40
content-type: application/json

{"id":4,"title":"Buy milk","done":false}
```

On Windows, run curl commands in Command Prompt (`cmd`), not PowerShell. PowerShell breaks the quotes in the JSON body.

## Swagger UI

![Swagger UI](docs/swagger.png)

## What happens on restart

In Week 2 the tasks lived in a Python list, so a restart wiped them. Now they're saved in `tasks.db`. I created two tasks, restarted the server, and both were still there.