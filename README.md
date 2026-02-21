# AsyncJob Manager API

A **full-stack, production-ready asynchronous job execution platform** built with FastAPI, Celery, PostgreSQL, and React — deployed on AWS with a complete CI/CD pipeline via CodeBuild and CodeDeploy.

---

## What It Does

Handles long-running or resource-heavy shell jobs without blocking the HTTP request cycle. Clients submit jobs via REST API, get back a job ID, and poll for status or stream output — all while the server remains fully responsive.

**Use cases:** background data processing, report generation, scheduled scripts, or any task that should not block a web request.

---

## Architecture

```
AsyncJob-Manager-API/
├── app/                  # FastAPI backend
│   ├── api/              # REST endpoints (submit, status, cancel, output)
│   ├── models/           # PostgreSQL models (job state, metadata)
│   ├── tasks/            # Celery task definitions (shell job execution)
│   └── core/             # Config, DB session, app factory
├── frontend/             # React UI (job submission, monitoring, cancellation)
├── tests/                # Pytest test suite (unit + integration)
├── deploy/               # AWS deployment scripts and configs
├── Dockerfile            # Containerized app + worker
├── buildspec.yml         # AWS CodeBuild CI pipeline
└── appspec.yml           # AWS CodeDeploy CD pipeline
```

### How the async flow works

```
Client → POST /jobs → FastAPI → Celery task queue → Worker executes shell job
                                                          ↓
Client ← GET /jobs/{id} ←── PostgreSQL (job state + output) ←──────────────┘
```

1. Client submits a job via `POST /jobs` — returns `job_id` instantly
2. Celery worker picks it up, executes the shell command, and streams stdout/stderr to PostgreSQL
3. Client polls `GET /jobs/{id}/status` or fetches output via `GET /jobs/{id}/output`
4. Client can cancel a running job via `DELETE /jobs/{id}`

---

## Key Design Decisions

| Decision | Reasoning |
|---|---|
| **Celery over threading** | Process-level isolation; worker crashes don't take down the API server |
| **PostgreSQL for job state** | Persistent job history survives restarts; supports querying job logs |
| **REST over WebSockets** | Simpler client integration; polling is sufficient for job status use cases |
| **Docker for both API + worker** | Single image, run as separate services — easy to scale workers independently |
| **AWS CodeBuild + CodeDeploy** | Full CI/CD: build → test → deploy on every push, no manual steps |

---

## Features

- **Non-blocking job dispatch** — submit shell jobs without holding HTTP connections open
- **Real-time status tracking** — PENDING → RUNNING → COMPLETED / FAILED states persisted in PostgreSQL
- **Output streaming** — fetch stdout and stderr per job after completion
- **Job cancellation** — cancel in-flight jobs via REST
- **Full test coverage** — Pytest suite covering API routes and Celery task logic
- **React frontend** — submit jobs, view status, stream output, cancel jobs from UI
- **CI/CD pipeline** — AWS CodeBuild runs tests on every commit; CodeDeploy ships passing builds
- **Dockerized** — API server and Celery worker in containers; PostgreSQL for storage

---

## API Reference

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/jobs` | Submit a new shell job |
| `GET` | `/jobs/{id}` | Get job metadata and current status |
| `GET` | `/jobs/{id}/status` | Poll job status (PENDING/RUNNING/COMPLETED/FAILED) |
| `GET` | `/jobs/{id}/output` | Retrieve stdout/stderr output |
| `DELETE` | `/jobs/{id}` | Cancel a running job |
| `GET` | `/jobs` | List all jobs |

### Submit a job

```bash
curl -X POST http://localhost:8000/jobs \
  -H "Content-Type: application/json" \
  -d '{"command": "python3 process_data.py --input data.csv"}'
# Returns: {"job_id": "abc-123", "status": "PENDING"}
```

### Poll for status

```bash
curl http://localhost:8000/jobs/abc-123/status
# Returns: {"job_id": "abc-123", "status": "RUNNING", "started_at": "2026-01-15T10:30:00Z"}
```

### Fetch output

```bash
curl http://localhost:8000/jobs/abc-123/output
# Returns: {"stdout": "Processed 10000 rows...", "stderr": "", "exit_code": 0}
```

---

## Quick Start

### 1. Clone and install

```bash
git clone https://github.com/uma-1510/AsyncJob-Manager-API.git
cd AsyncJob-Manager-API
pip install -r requirements.txt
```

### 2. Run with Docker

```bash
docker build -t asyncjob-api .
docker run -p 8000:8000 asyncjob-api
```

### 3. Run tests

```bash
pytest tests/ -v
```

---

## CI/CD Pipeline (AWS)

Every push to `main` triggers:

1. **CodeBuild** (`buildspec.yml`) — installs dependencies, runs Pytest, builds Docker image, pushes to ECR
2. **CodeDeploy** (`appspec.yml`) — pulls the new image, stops old containers, starts updated services on EC2

Zero manual deployment steps after a passing test run.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python 3.11, FastAPI |
| Task Queue | Celery |
| Database | PostgreSQL |
| Frontend | React |
| Testing | Pytest |
| Containerization | Docker |
| CI/CD | AWS CodeBuild + CodeDeploy |
| Deployment | AWS EC2 |

---

## Author

**Uma Maheswari Chinnam**  
M.S. Computer Science, Clark University  
[GitHub](https://github.com/uma-1510) · [LinkedIn](https://linkedin.com/in/uma-maheswari-chinnam)
