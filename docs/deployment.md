# Deployment Architecture

## Overview

The TaskManager application uses a Docker-based deployment architecture consisting of an ASP.NET Core Web API, a PostgreSQL database, and an Nginx frontend.

The application is deployed to an Ubuntu Server virtual machine using Docker Compose. GitHub Actions automates the build, image publishing, and deployment process.

## Architecture

The deployment consists of three main services:

### Frontend – Nginx

The Nginx container serves the static frontend files and acts as a reverse proxy for the backend API.

It is responsible for:
- Serving the frontend application.
- Redirecting HTTP traffic to HTTPS.
- Terminating HTTPS connections.
- Forwarding `/api/` requests to the backend API.

The frontend container listens on ports `8080` (HTTP) and `8443` (HTTPS) internally. These are mapped to ports `80` and `443` on the host.

TLS certificates are mounted from the host as a read-only volume and are not stored in the Git repository or Docker image.

### Backend – ASP.NET Core Web API

The backend is an ASP.NET Core Web API running in a Docker container.

It communicates with PostgreSQL through the internal Docker network. The API is published only on the host's loopback interface (`127.0.0.1:5001`).

### Database – PostgreSQL

PostgreSQL runs in a separate Docker container.

Database persistence is provided by an external Docker volume named `taskmanager-db-data`. This allows the database data to survive container recreation and application deployments.

The database port is not published to the host.

## Docker Networking

All three services communicate through an external Docker network named `taskmanager-network`.

The Nginx container reaches the API using Docker's internal DNS and the service name `api`.

The database is accessible to the backend through the hostname `taskmanager-db`.

## CI/CD Pipeline

GitHub Actions automates the application deployment process.

The pipeline performs the following operations:

1. Checks out the repository.
2. Sets up the required .NET SDK.
3. Restores dependencies.
4. Builds the backend application.
5. Builds and runs unit tests.
6. Builds the backend Docker image.
7. Builds the frontend Docker image.
8. Publishes both images to GitHub Container Registry (GHCR).
9. Connects to the deployment server through Tailscale.
10. Establishes