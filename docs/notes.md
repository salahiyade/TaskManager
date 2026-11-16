# Technical Notes

## 1. Biggest Docker Problem

One important issue to consider is keeping the task database when a Docker container is removed. A container's writable layer is not intended for permanent data storage.

The project uses a named Docker volume called `task_data`, mounted at `/app/instance`. This keeps the SQLite database outside the container so that task data remains available when the container is recreated.

## 2. Git/GitHub Lesson

This assignment helped me practise using Git to track project changes and GitHub to publish the repository. Meaningful commit messages make it easier to understand the progress of the project.
