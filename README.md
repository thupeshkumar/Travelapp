# Multi-Environment Application Containerized Deployment

A production-ready, containerized multi-environment architecture featuring isolated Flask microservices for development and production, connected to a localized MongoDB persistence cluster, and served via an interactive React web dashboard frontend.

---

## 🗺️ Extended System Architecture Mappings

The cluster environment isolates service routing logic completely across distinct local networking bounds:
* **Frontend Interactive Dashboard**: `http://localhost:3000`
* **Development Backend Service**: `http://localhost:3001`
* **Production Backend Service**: `http://localhost:3002`
* **Local Persistence Layer Database**: `mongodb://localhost:27017`

---

## 🛠️ Assignment Deployment & Verification Milestones

### Milestone 1: Automated Infrastructure Stack Verification
The complete multi-tier application environment compiles smoothly via the single orchestration blueprint configuration, launching all containers concurrently into safe, persistent background states.

```bash
# Evaluating runtime environment container status
docker ps
```
![Container Engine State Matrix](./screenshots/docker-ps-success.png)

---

### Milestone 2: Live Frontend Dashboard Access
The user interface parses route selectors dynamically across separate network targets, acting as the primary client portal for data submission.
![Frontend Dashboard Interface](./screenshots/frontend-dashboard-success.png)

---

### Milestone 3: Development Backend Pipeline Verification
The isolated dev backend container runs actively on port 3001, executing database state handshakes with the dev collection workspace without error.
![Development API Route State](./screenshots/backend-dev-success.png)

---

### Milestone 4: Production Backend Pipeline Verification
The isolated prod backend container operates on port 3002, fully segregated from dev connections to ensure zero-downtime microservice compliance.
![Production API Route State](./screenshots/backend-prod-success.png)

---

## 🚧 Challenges Faced & Engineering Solutions (Troubleshooting)

### Challenge 1: PowerShell Script Execution Safety Constraints
* **Hurdle**: Initial setup tracking threw an error stating `File npm.ps1 cannot be loaded because running scripts is disabled on this system`.
* **Root Cause**: Windows Execution Policies block non-trusted script commands by default to preserve shell security boundaries.
* **Resolution**: Executed `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` within an administrative console instance to securely grant appropriate script runner bounds.

### Challenge 2: Environment Variable Crash Loops (`MONGO_URI` Value Errors)
* **Hurdle**: Backend services continuously crashed, showing `ValueError: You must specify a URI or set the MONGO_URI Flask config variable`.
* **Root Cause**: The Python code dynamically expects connection references pointing to a data persistence layer. When those lines are omitted, the script loop terminates immediately.
* **Resolution**: Injected an official, highly optimized `mongo:5.0` database instance service block directly inside `docker-compose.yml` and wired up corresponding `MONGO_URI` environment arguments (`mongodb://mongodb:27017/db`) across both backends.

### Challenge 3: Missing Frontend Dependency Context Map
* **Hurdle**: The frontend Dockerfile building logic failed during copy routines trying to locate non-existent file structures.
* **Root Cause**: The codebase holds a comprehensive React structure containing localized descriptor profiles (`package.json`) requiring Node.js runtimes instead of default Python scripts.
* **Resolution**: Rebuilt `frontend/Dockerfile` on top of an agile `node:18-alpine` base image, leveraging `npm install` and `npm start` automation properties to load the frontend ecosystem seamlessly.

---

## 🚀 How To Initialize & Run Locally

### Prerequisites
* Ensure [Docker Desktop](https://docker.com) is launched on your machine.

### Local Setup Instructions
1. Navigate to the root directory folder:
   ```bash
   cd MultienvApp_Balu
   ```
2. Compile and launch the multi-container configuration cluster in detached background mode:
   ```bash
   docker compose up -d --build
   ```
3. Confirm that all four cluster layers read a functional `Up` runtime index state cleanly:
   ```bash
   docker ps
   ```
