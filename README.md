# Task Manager

I chose the Task Manager project because of my extensive experience and familiarity with building similar projects in previous semesters, and because it is significantly more dynamic and interactive than the other options

## Project Overview

Task Manager is a simple web application built with Python and Flask. It allows users to add tasks, view their tasks, mark tasks as completed, and delete tasks. Task information is stored in an SQLite database.

## Tech Stack

- Python 3.12
- Flask
- Flask-SQLAlchemy
- SQLite
- HTML and CSS
- Docker

## Project Structure

```text
TaskManager/
├── src/
│   ├── app.py
│   ├── models.py
│   ├── templates/index.html
│   └── static/style.css
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
├── README.md
└── docs/
    ├── screenshots/
    └── notes.md
```

## Run Locally

Python 3.12 is recommended.

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\\Scripts\\activate
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Start the application:

```bash
python src/app.py
```

Open `http://127.0.0.1:5000` in your browser.

## Build and Run Using Docker

Build the image from the project root:

```bash
docker build -t task-manager .
```

Run the container:

```bash
docker run -d --name task-manager -p 5000:5000 -v task_data:/app/instance task-manager
```

Open `http://localhost:5000` in your browser.

The named Docker volume `task_data` stores the SQLite database outside the container. This keeps task data when the container is removed and recreated.

## Stop and Clean Up

Stop the container:

```bash
docker stop task-manager
```

Remove the container:

```bash
docker rm task-manager
```

To remove the stored task data as well:

```bash
docker volume rm task_data
```

Removing the volume permanently deletes the tasks stored in it.

## Configuration Notes

- Application port: `5000`
- Container working directory: `/app`
- Database location in the container: `/app/instance/tasks.db`
- Docker volume: `task_data`
- Required environment variables: None

If port 5000 is already in use, use `-p 5001:5000` and open `http://localhost:5001`.

## How to Test

1. Open the application in your browser.
2. Add a task using the input field.
3. Confirm that the task appears in the list.
4. Select Complete to change its status.
5. Select Undo to mark it as pending again.
6. Select Delete to remove the task.
7. Restart the container and confirm that saved tasks remain.

## Attribution

This project was created for Operating Systems Lab Assignment 2. The application code was written for this project.
