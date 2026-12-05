
# Docker Python + PostgreSQL

## Project description

A simple development environment using Docker Compose,
Python 3.12 and PostgreSQL 17.

The project demonstrates how to run Python and PostgreSQL
in separate Docker containers and establish a database connection.

## Technologies

- Python 3.12
- PostgreSQL 17
- Docker
- Docker Compose
- Psycopg 3

## Project structure

```text
docker-python-postgres/
├── app/
│   └── main.py
├── .env.example
├── .gitignore
├── Dockerfile
├── compose.yaml
├── requirements.txt
└── README.md
```

## Requirements

- Docker Desktop
- Docker Compose

## Setup

1. Clone the repository.
2. Navigate to the project directory.
3. Create an environment configuration file:

```bash
cp .env.example .env
```

4. Build and start the containers:

```bash
docker compose up -d --build
```

## Testing the connection

Run the Python script:

```bash
docker compose exec app python app/main.py
```

Expected output:

```text
Successfully connected to PostgreSQL!
PostgreSQL 17...
```

## Useful commands

Check running containers:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs
```

Stop containers:

```bash
docker compose down
```

Start containers again:

```bash
docker compose up -d
```

## Environment variables

Database configuration is stored in the `.env` file.

See `.env.example` for the required variables.

The `.env` file is excluded from Git.
