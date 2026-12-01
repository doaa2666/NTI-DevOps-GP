```markdown
# NTI DevOps GP - Deployment Guide

## Task 1: Local Docker Deployment

This guide explains how to run and test the Flask application with PostgreSQL locally using Docker Compose.

## 1. Prerequisites

- Git
- Docker Desktop
- Docker Compose

Verify the installation:

```powershell
git --version
docker --version
docker compose version
```

## 2. Clone the Repository

```powershell
git clone https://github.com/doaa2666/NTI-DevOps-GP.git
cd NTI-DevOps-GP
git checkout task-1
```

## 3. Environment Configuration

Create the local `.env` file:

```powershell
Copy-Item .env.example .env
```

The application uses the following environment variables:

```env
PORT=3000
DB_HOST=db
DB_PORT=5432
DB_USER=appuser
DB_PASSWORD=change-me
DB_NAME=appdb
```

The `.env` file must not be committed to Git.

Inside Docker Compose, the database host is:

```text
db
```

The value is `db` instead of `localhost` because the application and PostgreSQL run in separate containers.

## 4. Docker Architecture

```text
Client
  |
  | http://localhost:3000
  |
Flask Application Container
  |
  | Docker internal network
  |
PostgreSQL Container
  |
PostgreSQL Persistent Volume
```

The stack contains:

- `app`: Flask application running with Gunicorn.
- `db`: PostgreSQL database.
- `postgres_data`: Persistent PostgreSQL volume.

The application runs with:

```bash
gunicorn --bind 0.0.0.0:3000 --workers 2 app:app
```

Two workers are used because this is a small lab application and two workers are sufficient for local testing.

## 5. Build and Start the Stack

```powershell
docker compose up --build -d
```

Check the running services:

```powershell
docker compose ps
```

Expected result:

```text
app  Up (healthy)
db   Up (healthy)
```

## 6. Application Tests

### Root Endpoint

```powershell
curl.exe http://localhost:3000/
```

Expected response:

```text
Welcome to the Python App!
```

### Application Health Check

```powershell
curl.exe -i http://localhost:3000/healthz
```

Expected response:

```text
HTTP/1.1 200 OK
OK
```

The `/healthz` endpoint confirms that the application process is running.

### Database Health Check

```powershell
curl.exe -i http://localhost:3000/db-check
```

Expected response:

```text
HTTP/1.1 200 OK
DB connection successful
```

The `/db-check` endpoint executes a real query against PostgreSQL.

## 7. Health Check Design Decision

### Container Health Check

The container health check uses:

```text
/healthz
```

The `/healthz` endpoint checks the application process only and does not depend on PostgreSQL.

If PostgreSQL has a short outage, the application container should not immediately be considered unhealthy.

### Database Monitoring

Database connectivity is checked using:

```text
/db-check
```

This endpoint checks the real connection between the Flask application and PostgreSQL.

It returns:

```text
200
```

when the database is reachable, and:

```text
500
```

when the database connection fails.

## 8. Database Failure Test

Stop only the PostgreSQL container:

```powershell
docker compose stop db
```

Test the application health endpoint:

```powershell
curl.exe -i http://localhost:3000/healthz
```

Observed result:

```text
HTTP/1.1 200 OK
OK
```

Test the database endpoint:

```powershell
curl.exe -i http://localhost:3000/db-check
```

Observed result:

```text
HTTP/1.1 500 INTERNAL SERVER ERROR
Database connection failed
```

This proves that:

- The Flask application remains running.
- `/healthz` remains healthy.
- `/db-check` detects the database failure.
- The application does not need to be restarted.

Start PostgreSQL again:

```powershell
docker compose start db
```

Check the service status:

```powershell
docker compose ps
```

Test the database connection again:

```powershell
curl.exe -i http://localhost:3000/db-check
```

Expected result:

```text
HTTP/1.1 200 OK
DB connection successful
```

## 9. Database Persistence Test

Create a test table and insert a test record:

```powershell
docker compose exec -T db psql -U appuser -d appdb -c "CREATE TABLE IF NOT EXISTS persistence_test (id SERIAL PRIMARY KEY, message TEXT NOT NULL); INSERT INTO persistence_test (message) VALUES ('Task 1 persistence test');"
```

Read the test record:

```powershell
docker compose exec -T db psql -U appuser -d appdb -c "SELECT * FROM persistence_test;"
```

Expected result:

```text
1 | Task 1 persistence test
```

Stop and remove the containers:

```powershell
docker compose down
```

Start the stack again:

```powershell
docker compose up -d
```

Read the record again:

```powershell
docker compose exec -T db psql -U appuser -d appdb -c "SELECT * FROM persistence_test;"
```

The record remains available after recreating the containers:

```text
1 | Task 1 persistence test
```

This proves that the PostgreSQL volume preserves database data.

## 10. Important Volume Warning

The following command removes the PostgreSQL volume and deletes the database data:

```powershell
docker compose down -v
```

To preserve the database data, use:

```powershell
docker compose down
```

## 11. Stop the Application

```powershell
docker compose down
```

The named PostgreSQL volume remains available.

## 12. Security Notes

- The real `.env` file is not committed to Git.
- Database credentials are provided through environment variables.
- The `.env` file is included in `.gitignore`.
- The `.env` file is excluded from the Docker build context.
- The application container runs with a non-root user.
- The application uses Gunicorn instead of Flask's development server.
```