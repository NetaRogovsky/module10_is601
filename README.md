# Module 10 - Secure User Model with FastAPI, SQLAlchemy, and CI/CD

A FastAPI application with a secure user model using SQLAlchemy and Pydantic,
bcrypt password hashing, JWT authentication, and a full CI/CD pipeline that
runs tests and deploys a Docker image to Docker Hub.

## Features

- SQLAlchemy `User` model with unique constraints on `username` and `email`
- Passwords hashed with bcrypt (never stored in plain text)
- Pydantic schemas for validation and serialization
- Unit and integration tests (integration tests run against a real Postgres database)
- GitHub Actions CI/CD: runs all tests, then builds and pushes a Docker image to Docker Hub

## Running Tests Locally

1. Create and activate a virtual environment:

```bash
   python3 -m venv venv
   source venv/bin/activate
```

2. Install dependencies:

```bash
   pip install -r requirements.txt
   playwright install
```

3. Start a local Postgres database (via Docker Compose):

```bash
   docker-compose up -d
```

4. Set the database URL and run the tests:

```bash
   export DATABASE_URL=postgresql://user:password@localhost:5432/mytestdb
   pytest tests/unit/
   pytest tests/integration/
   pytest tests/e2e/
```

## Docker Hub

The Docker image is automatically built and pushed to Docker Hub by the CI/CD pipeline:

https://hub.docker.com/r/nr598/module10_is601

Pull and run the image:

```bash
docker pull nr598/module10_is601:latest
docker run -p 8000:8000 nr598/module10_is601:latest
```
