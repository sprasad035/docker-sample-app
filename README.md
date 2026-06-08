# Docker Hello World (Python Flask)

This is a minimal sample to verify Docker build, run, and compose workflows.

## Prerequisites

- Docker Desktop installed and running
- `docker --version` works in terminal

## Run with Docker (single container)

```bash
docker build -t hello-app:1.0 .
docker run -d --name hello-app -p 5000:5000 hello-app:1.0
```

Open: http://localhost:5000

Expected response:

```text
Hello from Docker!
```

Stop and remove:

```bash
docker stop hello-app
docker rm hello-app
```

## Run with Docker Compose

```bash
docker compose up --build -d
```

Open: http://localhost:5000

Stop:

```bash
docker compose down
```

## Basic deploy flow to another machine/server

1. Install Docker on target server.
2. Copy this folder to the server.
3. Run:

```bash
docker compose up --build -d
```

4. Allow inbound port `5000` on server firewall/security group.
5. Access via `http://<server-ip>:5000`.

## Optional: deploy via Docker Hub image

Build and push from your machine:

```bash
docker build -t <dockerhub-username>/hello-app:1.0 .
docker push <dockerhub-username>/hello-app:1.0
```

Run on server:

```bash
docker run -d --name hello-app -p 5000:5000 <dockerhub-username>/hello-app:1.0
```