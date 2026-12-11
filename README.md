<p align="center">
  <img src="docs/assets/header.svg" width="100%" alt="GitPulse - GitHub Analytics Dashboard">
</p>

<h1 align="center">GitPulse – GitHub Analytics Dashboard</h1>

<p align="center">
  Track GitHub traffic, followers, repository insights, profile views and contributions through one dashboard.
</p>

<p align="center">
  <a href="https://github.com/Kunal-web3/GitPulse-GitHub-Analytics">
    <img src="https://img.shields.io/github/stars/Kunal-web3/GitPulse-GitHub-Analytics?style=flat&logo=github&label=Stars" alt="GitHub Stars">
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/github/license/Kunal-web3/GitPulse-GitHub-Analytics?style=flat&label=License" alt="MIT License">
  </a>
  <img src="https://img.shields.io/badge/Next.js-15-black?logo=next.js" alt="Next.js">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react" alt="React">
  <img src="https://img.shields.io/badge/Python-3.13-3776AB?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi" alt="FastAPI">
</p>

---

## Overview

GitPulse is a GitHub analytics dashboard designed to help developers understand their GitHub activity beyond the standard statistics available on GitHub.

GitHub repository traffic statistics are available for only the last 14 days. GitPulse provides a way to preserve historical analytics and view repository activity, followers, contributions and other developer insights in one place.

This repository contains a locally configured and maintained version of the original GitPulse project, with development, dependency and testing improvements.

## Features

| Feature | Description |
|---|---|
| Traffic History | Track daily repository views, clones, referrers and popular pages. |
| Audience Analytics | Monitor followers, unfollowers and follow relationships. |
| Repository Insights | Explore stars, commits, languages, releases and repository statistics. |
| Profile Views | Track profile views using a profile README view counter. |
| Contributions | View contribution heatmaps, streaks and activity patterns. |
| Issues & Pull Requests | Monitor issues and pull requests that need attention. |
| Trends | Compare analytics across different time ranges. |
| Background Sync | Schedule synchronization and manually trigger updates. |
| Admin Console | Manage members, plans and usage information. |

## Tech Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript |
| Styling | Tailwind CSS |
| UI & Charts | Recharts, Framer Motion, Radix UI |
| Backend | Python 3.13, FastAPI |
| Database | MongoDB Atlas, PyMongo |
| Authentication | Firebase Authentication, GitHub OAuth |
| Infrastructure | AWS Lambda, AWS EventBridge |
| Testing | Pytest, Mongomock, TypeScript |

## Project Architecture

```mermaid
flowchart LR
    A[User] --> B[Next.js Frontend]
    B --> C[Firebase Authentication]
    B --> D[FastAPI Backend]
    D --> E[(MongoDB Database)]
    D --> F[Sync Worker]
    F --> G[GitHub API]
    F --> E
    E --> D
    D --> B
```

## Getting Started

Follow these steps to run GitPulse locally on Windows.

### Prerequisites

Make sure you have:

- Python 3.13
- Node.js 20 or later
- MongoDB database (MongoDB Atlas recommended)
- Firebase project with Authentication enabled
- GitHub OAuth application configured through Firebase

### 1. Clone the repository

```bash
git clone https://github.com/Kunal-web3/GitPulse-GitHub-Analytics.git
cd GitPulse-GitHub-Analytics
```

### 2. Configure the Backend

Open a PowerShell terminal:

```powershell
cd backend

python -m venv .venv

.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt

Copy-Item .env.example .env
```

Configure the required environment variables in `backend/.env`.

Start the backend:

```powershell
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

### 3. Configure the Frontend

Open another terminal:

```powershell
cd frontend

Copy-Item .env.example .env.local

npm.cmd ci
```

Configure the required Firebase settings and API origin in `frontend/.env.local`.

Start the frontend:

```powershell
npm.cmd run dev
```

Open the application:

**http://localhost:3000/gitpulse**

### 4. Run Tests

Backend tests:

```powershell
cd backend
.\.venv\Scripts\python.exe -m pytest -q
```

Frontend type checking:

```powershell
cd frontend
npm.cmd run typecheck
```

Frontend production build:

```powershell
npm.cmd run build
```

## Local Development & Verification

The following checks have been completed during local development:

- Backend test suite: 214 tests passed.
- Frontend TypeScript type checking: passed.
- Frontend production build: successful.
- npm dependency audit: zero reported vulnerabilities.
- Python dependency consistency check: passed.

## Project Structure

```text
GitPulse-GitHub-Analytics/
│
├── backend/
│   ├── app/
│   ├── tests/
│   ├── requirements.txt
│   └── requirements-dev.txt
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── docs/
├── infra/
├── scripts/
├── docker-compose.yml
├── template.yaml
├── LICENSE
└── README.md
```

## Documentation

Detailed project documentation is available in the `docs/` directory.

- [High-Level Design](docs/architecture/high-level-design.md)
- [Low-Level Design](docs/architecture/low-level-design.md)
- [System Documentation](docs/README.md)
- [Project Workflows](docs/product/workflows.md)
- [Future Scope](docs/product/future-scope.md)

## Security

- Never commit `.env`, `.env.local` or other files containing credentials.
- Keep Firebase keys, database credentials, GitHub tokens and encryption keys out of source control.
- Use the provided `.env.example` files as configuration templates.
- Review OAuth permissions before connecting a GitHub account.


## License

This project is distributed under the MIT License. See the [LICENSE](LICENSE) file for details.