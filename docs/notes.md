# Technical Notes & VPS Deployment Challenges

## Deployment Environment
- **VPS Provider:** Akamai (Linode)
- **Plan & Specs:** Nanode 1 GB (1 vCPU, 1 GB RAM, 25 GB Storage)
- **Region:** DE, Frankfurt 2
- **Operating System:** Ubuntu 24.04 LTS
- **Public IP:** `104.105.28.91`
- **Exposed Port:** `5000`
- **Production URL:** `http://104.105.28.91:5000`

## Persistent Data & Docker Volume (`task_data`)
One important issue to consider is keeping the task database when a Docker container is removed. A container's writable layer is not intended for permanent data storage.

The project uses a named Docker volume called `task_data`, mounted at `/app/instance`. This keeps the SQLite database outside the container so that task data remains available when the container is recreated.

## Git/GitHub Workflow
This assignment helped me practise using Git to track project changes and GitHub to publish the repository. Meaningful commit messages make it easier to understand the progress of the project.

## VPS Deployment Challenges & Solutions

1. **Branch Selection (`main` vs `master`)**
   - **Challenge:** Cloning the default branch initially pulled an older version of the project (`src/main.py`) that exited immediately with an `EOFError` inside a non-interactive container.
   - **Solution:** Explicitly cloned the `master` branch (`git clone -b master https://github.com/salahiyade/TaskManager.git`), which contains the Flask web application (`src/app.py`) and the updated `Dockerfile`.

2. **Docker Build Context Path**
   - **Challenge:** Running `docker build -t taskmanager .` from the `/root` home directory failed because the `Dockerfile` was not located at `/root/Dockerfile`.
   - **Solution:** Navigated into the cloned repository directory (`cd ~/TaskManager`) before running the build command so Docker had the proper build context.

3. **SSH Session Disconnects & Persistent Background Execution**
   - **Challenge:** Running the container interactively or letting an idle SSH session disconnect could interrupt foreground execution or leave the terminal disconnected.
   - **Solution:** Reconnected via SSH (`ssh root@104.105.28.91`), ran the container in detached mode (`docker run -d -p 5000:5000 --name taskmanager-app taskmanager`), and verified its persistent `Up` status using `docker ps`.