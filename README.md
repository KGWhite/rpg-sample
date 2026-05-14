# RPG Sample Project

A full-stack application built with a Go (Gin) backend API, PostgreSQL database, and React frontend, orchestrated via Docker Compose.

## Tech Stack

| Layer    | Technology                    |
|----------|-------------------------------|
| Backend  | Go 1.26.2 + Gin v1.12.0       |
| Database | PostgreSQL 18.3 (Alpine)      |
| Frontend | React (Node.js)               |
| Proxy    | Nginx (serving frontend)      |

## Directory Structure

```
rpg-sample/
├── backend/
│   ├── api/                  # Go Gin API service
│   │   ├── Dockerfile
│   │   ├── go.mod
│   │   └── main.go
│   └── db/                   # PostgreSQL service
│       ├── Dockerfile
│       └── init/             # SQL init scripts (auto-executed on first run)
├── frontend/                 # React frontend
│   ├── Dockerfile
│   ├── package.json
│   ├── public/
│   └── src/
└── docker-compose.yml
```

## Quick Start

Ensure [Docker](https://www.docker.com/) and [Docker Compose](https://docs.docker.com/compose/) are installed.

Run the following command in the project root to build and start all services:

```bash
docker compose up --build
```

## Service Endpoints

| Service            | URL / Address        |
|--------------------|----------------------|
| Frontend (React)   | http://localhost:3000 |
| Backend API (Gin)  | http://localhost:8080 |
| Database (PostgreSQL) | localhost:5432     |

## Development Guide

### Backend API

The API service is located in `backend/api/`. It uses Go modules for dependency management. Since `go.sum` is auto-generated during Docker build via `go mod tidy`, no local Go installation is required to run it through Docker.

To run locally (requires Go 1.26.2+):

```bash
cd backend/api
go mod tidy
go run main.go
```

### Frontend

The frontend is located in `frontend/`. To run locally (requires Node.js):

```bash
cd frontend
npm install
npm start
```

### Database Initialization

SQL scripts placed in `backend/db/init/` are automatically executed by PostgreSQL on first startup (via Docker's `/docker-entrypoint-initdb.d` mechanism).
