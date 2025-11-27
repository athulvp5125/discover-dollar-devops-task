# Discover Dollar — DevOps Assignment
Repository: discover-dollar-devops-task  
Author: Athul (GitHub: athulvp5125)

## Overview
This repository contains the MEAN application prepared for containerization and deployment:
- `backend/` — Node/Express backend (Dockerfile included)
- `frontend/` — Angular frontend (Dockerfile included)
- `docker-compose.yml` — Compose file for running mongo, backend, frontend and Nginx reverse proxy
- `nginx/default.conf` — Reverse proxy config
- `.github/workflows/deploy.yml` — CI/CD pipeline (GitHub Actions)

## How to run locally (build & test)
> (On your local machine with Docker running)

### 1. Build images (optional)
```bash
docker build -t athulvp5125/dd-backend:latest -f backend/Dockerfile backend
docker build -t athulvp5125/dd-frontend:latest -f frontend/Dockerfile frontend
