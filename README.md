# Task API

A small to-do list API built with FastAPI. You can create, read, update and delete tasks (full CRUD). Tasks are stored in PostgreSQL, and the app and database run together in Docker with one command.

Built for the FlyRank Internship, Backend Track, Weeks 2 and 3. The storage changed three times: a Python list (W2), a SQLite file (W3 A2), and now Postgres in Docker (W3 A3). The API stayed the same.

## How to run

You need Docker Desktop.

```bash
git clone https://github.com/hasan-murad1/fastapi-crud-task-api.git
cd fastapi-crud-task-api
cp .env.example .env        # on Windows cmd: copy .env.example .env
docker compose up --build
```

The API runs at http://localhost:8000 and the docs are at http://localhost:8000/docs. The table and three example tasks are created on first start.

## Settings

Copy `.env.example` to `.env` and set:

| Variable | What it is |
|---|---|
| `POSTGRES_PASSWORD` | Password for the Postgres user. Docker Compose reads it from `.env`. |
| `DATABASE_URL` | Used only when running the app outside Docker. Inside Docker Compose the app gets its own URL that points at the `db` service. |

`.env` is in `.gitignore`, so the real password never goes to GitHub.

## How the code is laid out

- `main.py`: the routes and validation
- `postgres_repo.py`: every Postgres query
- `sqlite_repo.py`: the same functions for SQLite, kept from A2 for comparison

Both repository files have the same functions: `init_db`, `list_tasks`, `get_task`, `create_task`, `update_task`, `delete_task`.

**What changed in the routes, honestly:** in A2 my SQL was written inside the routes. So before adding Postgres, I moved it into `sqlite_repo.py` (commit "Move SQLite code into a repository module"). After that, switching to Postgres changed one line in `main.py`:

```python
import postgres_repo as repo   # was: import sqlite_repo as repo
```

No route, validation or status code changed. The same curl checks pass on both.

## Docker setup

- `Dockerfile`: builds the app image from `python:3.12-slim`
- `compose.yaml`: two services, `api` and `db`
  - the app reaches the database at `db:5432`, not `localhost`
  - the password comes from `.env`, not from the compose file
  - a healthcheck makes the app wait until Postgres is ready
  - the volume `taskdata` keeps the data

The volume is mounted at `/var/lib/postgresql`, not `/var/lib/postgresql/data`. Postgres 18 and newer refuse to start with the old path. I found this when my first container stopped straight away and `docker logs` explained why.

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
> curl -i -X POST http://localhost:8000/tasks -H "Content-Type: application/json" -d "{\"title\":\"Survive restart\"}"

HTTP/1.1 201 Created
date: Wed, 23 Dec 2026 14:40:09 GMT
server: uvicorn
content-length: 47
content-type: application/json

{"id":4,"title":"Survive restart","done":false}
```

On Windows, run curl in Command Prompt (`cmd`), not PowerShell. PowerShell breaks the quotes in the JSON body.

## Proof that data survives a restart

1. Started the stack with `docker compose up`.
2. Created a task called "Survive restart" (the request above).
3. Ran `docker compose down`, which removes both containers.
4. Ran `docker compose up` again.
5. `GET /tasks` still returned "Survive restart", because the rows live in the `taskdata` volume, not in the containers.

The data in Postgres:

![Postgres data](docs/postgres.png)

## Swagger UI

![Swagger UI](docs/swagger.png)