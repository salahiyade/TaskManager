# Task Manager

I chose the Task Manager project because of my extensive experience and familiarity with building similar projects in previous semesters, and because it is significantly more dynamic and interactive than the other options.

## Production URL

- **Live Application:** http://104.105.28.91:5000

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
.venv\Scripts\activate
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

## Build and Run Using Docker (Local)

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

## VPS Deployment Instructions (Production)

The application is deployed on an **Akamai (Linode)** Ubuntu 24.04 LTS VPS (`104.105.28.91`) using Docker.

### 1. Connect to the VPS & Install Git and Docker

```bash
ssh root@104.105.28.91
sudo apt update && sudo apt upgrade -y
sudo apt install -y git docker.io
sudo systemctl enable --now docker
git --version
docker --version
```

### 2. Clone the Repository (`master` branch)

```bash
git clone -b master [https://github.com/salahiyade/TaskManager.git](https://github.com/salahiyade/TaskManager.git)
cd TaskManager
```

### 3. Build the Docker Image

```bash
docker build -t taskmanager .
```

### 4. Run the Container in Detached Mode

```bash
docker run -d -p 5000:5000 --name taskmanager-app taskmanager
docker ps
```

### 5. Access the Live Application

Open `http://104.105.28.91:5000` in any web browser.

## Stop and Clean Up

Stop the container:

```bash
docker stop taskmanager-app
```

Remove the container:

```bash
docker rm taskmanager-app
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
- Required environment variables: None

If port 5000 is already in use, use `-p 5001:5000` and open `http://localhost:5001`.

## How to Test

1. Open the application in your browser (`http://104.105.28.91:5000`).
2. Add a task using the input field.
3. Confirm that the task appears in the list.
4. Select Complete to change its status.
5. Select Undo to mark it as pending again.
6. Select Delete to remove the task.
7. Refresh the page and confirm that saved tasks remain.

## Attribution

This project was originally built for Operating Systems Lab Assignment 2 and extended with cloud VPS Docker deployment for Assignment 3.