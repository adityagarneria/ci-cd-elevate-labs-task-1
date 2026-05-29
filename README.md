# Node.js CI/CD Demo App

A minimal Node.js application demonstrating a fully automated CI/CD pipeline using GitHub Actions and Docker.

## Overview

This repository includes:
- A simple Express.js application with basic routing.
- Automated tests using Jest and Supertest.
- Docker integration for containerizing the application.
- A GitHub Actions workflow for continuous integration and continuous deployment (CI/CD).

## How the Pipeline Works

The pipeline is triggered automatically on every push to the `main` branch. It consists of two stages:

1. **Test Stage**: 
   - Checks out the code.
   - Sets up Node.js 18.
   - Installs dependencies using `npm ci`.
   - Runs the test suite using `npm test`.
   - If tests fail, the pipeline stops here.

2. **Build and Push Stage**:
   - Runs only if the `test` stage passes successfully.
   - Sets up Docker Buildx.
   - Logs into DockerHub using securely stored GitHub Secrets (`DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`).
   - Builds the Docker image based on the `Dockerfile`.
   - Pushes the image to DockerHub tagged as `latest`.

## How to Run Locally with Docker

You can easily build and run the application locally without needing to install Node.js dependencies on your host machine.

### Prerequisites
- Docker installed on your machine.

### Build the Image
```bash
docker build -t nodejs-demo-app .
```

### Run the Container
```bash
docker run -p 3000:3000 nodejs-demo-app
```

The application will be accessible at `http://localhost:3000`. You can also verify the health endpoint at `http://localhost:3000/health`.
