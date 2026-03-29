# LogCLI

> CLI log viewer with filtering, search, and tail from remote sources

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Go, Cobra, SQLite

## 🏗️ Architecture
Backend service with Go, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/logcli
cd logcli

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
