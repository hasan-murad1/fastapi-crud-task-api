# Task API

A small to-do list API built with FastAPI. You can create, read, update and delete tasks (full CRUD). Tasks are stored in memory, so they reset every time the server restarts.

Built for the FlyRank Internship, Backend Track, Week 2.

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

I created a few tasks, restarted the server, and called `GET /tasks` again. Only the 3 starting tasks were left, because the list lives in the program's memory and is rebuilt from the code every time the server starts. A database would keep the data on disk, which is what Week 3 is for.