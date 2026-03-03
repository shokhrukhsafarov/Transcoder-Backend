# Transcode REST Backend

Go REST API for the transcoder service, built with Gin, PostgreSQL, Redis, RabbitMQ, and gRPC.

## Prerequisites

- Docker and Docker Compose
- Make

## Running locally

Copy the example env file and fill in your values:

```sh
cp .env.dist config/.env
```

Start services:

```sh
make compose_up
```

Stop services:

```sh
make compose_down
```

Swagger UI available at `http://localhost:8000/v1/swagger/index.html` once running.
