**Day 12 — Dockerize Task‑Manager (Summary)**

**Overview**
- Goal: Dockerize a small full‑stack task‑manager (Node.js frontend + PostgreSQL) with a runnable compose setup and team code review artifacts.  
- Deliverables: Dockerfile for frontend, `database/init.sql`, `docker-compose.yml`, .dockerignore, README with run/test steps and code‑review checklist.

**Architecture**
- Flow: Browser → Frontend container (Node.js/Express) → PostgreSQL container.  
- Network: Services run on a compose network; frontend connects to Postgres by service name.

**Project Structure (example)**
- frontend: Node.js app and Dockerfile  
- database: initialization SQL (`init.sql`)  
- docker-compose.yml: orchestrates frontend + postgres + volumes  
- .dockerignore and README.md

**Run & Test (quick commands)**
- Build and start:
```bash
docker-compose up --build
```
- Stop and remove (including volumes):
```bash
docker-compose down -v
```
- Health check (frontend):
```bash
curl http://localhost:3000/health
```


