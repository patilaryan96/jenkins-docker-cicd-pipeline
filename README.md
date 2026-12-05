# End-to-End CI/CD Pipeline Using Jenkins, Docker, GitHub & Docker Hub

## Project Overview

This project demonstrates an end-to-end Continuous Integration and Continuous Deployment (CI/CD) pipeline for a Node.js application using Jenkins, Docker, GitHub, and Docker Hub.

The pipeline automates the process of retrieving source code from GitHub, building a Docker image, publishing the image to Docker Hub, and deploying the application inside a Docker container on a local Ubuntu machine.

The project focuses on understanding practical DevOps workflows and implementing automation without requiring cloud infrastructure.

## Architecture

The project follows this workflow:

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Pipeline
    |
    +---- Checkout Source Code
    |
    +---- Build Docker Image
    |
    +---- Docker Hub Authentication
    |
    +---- Push Image to Docker Hub
    |
    +---- Pull Latest Image
    |
    +---- Deploy Docker Container
    |
    v
Ubuntu Docker Engine
    |
    v
Node.js Application
    |
    v
Browser (localhost:3000)
```

### Pipeline Execution Flow

**Continuous Integration (CI)**

1. Checkout – Retrieves the latest source code from the GitHub repository.
2. Build Docker Image – Builds a Docker image using the project Dockerfile.
3. Docker Login – Authenticates with Docker Hub using Jenkins credentials.
4. Push Image – Publishes the Docker image to Docker Hub.

**Continuous Deployment (CD)**

5. Deploy Container – Pulls the latest image, replaces the existing application container if present, and starts the updated container.

## Technologies Used

| Technology | Purpose |
|---|---|
| Ubuntu 22.04 | Local operating system |
| Jenkins | CI/CD automation |
| Docker | Application containerization |
| Docker Hub | Container image registry |
| GitHub | Source code management |
| Node.js | Application runtime |
| Express.js | Web application framework |
| Git | Version control |

## Project Structure

```text
DevopsProject1/
│
├── Jenkinsfile
├── Dockerfile
├── app.js
├── package.json
├── package-lock.json
└── README.md
```

## Application Details

The project uses a simple Node.js application built with Express.js.

The application responds to HTTP requests on port 3000.

Expected browser output:

```text
DevOps CI/CD Project Working
```

## Docker Configuration

The application is containerized using a Dockerfile based on the Node.js Alpine image.

The Docker image is published to Docker Hub:

```text
patilaryan96/nodejs-cicd:latest
```

Docker container details:

| Configuration | Value |
|---|---|
| Image | patilaryan96/nodejs-cicd |
| Tag | latest |
| Container Name | nodejs-app |
| Application Port | 3000 |
| Container Port | 3000 |

## Jenkins Pipeline

The pipeline is defined in a `Jenkinsfile` stored in the root of the GitHub repository.

Jenkins retrieves and executes the pipeline directly from source control using **Pipeline Script from SCM**.

### Jenkins Pipeline Stages

| Stage | Description |
|---|---|
| Checkout | Fetches source code from GitHub |
| Build Docker Image | Creates the application image |
| Docker Login | Authenticates with Docker Hub |
| Push Image | Uploads the image to Docker Hub |
| Deploy Container | Pulls the image and starts the updated container |

Docker Hub authentication is configured through Jenkins credentials using the credentials ID:

```text
dockerhub
```

Sensitive credentials are not stored directly in the Jenkinsfile.

## Deployment Verification

After successful pipeline execution, verify the running container:

```bash
docker ps
```

Check available Docker images:

```bash
docker images
```

Check application logs:

```bash
docker logs nodejs-app
```

Access the deployed application:

```text
http://localhost:3000
```

Expected output:

```text
DevOps CI/CD Project Working
```

## Running the Project

### Prerequisites

- Ubuntu 22.04 LTS
- Java 17
- Jenkins
- Docker Engine
- Git
- GitHub account
- Docker Hub account

### Setup

1. Install Java, Jenkins, Docker, and Git.
2. Configure Jenkins with Docker access.
3. Create a Docker Hub repository named `nodejs-cicd`.
4. Add Docker Hub credentials to Jenkins with ID `dockerhub`.
5. Push the application source code and Jenkinsfile to GitHub.
6. Create a Jenkins Pipeline job.
7. Configure the job to retrieve the Jenkinsfile from GitHub using Pipeline Script from SCM.
8. Execute the pipeline using Build Now.

### Deployment Process

Once the pipeline executes successfully, Jenkins automatically performs the image build, registry upload, image pull, and container deployment stages.

The application becomes accessible through the local browser at port 3000.

**Note:** The current implementation uses a manual Jenkins Build Now trigger. GitHub webhook-based automatic triggering is not configured.

## Architecture Visualization

An interactive HTML architecture visualization is included with this project to demonstrate:

- Complete CI/CD architecture.
- Jenkins pipeline stages.
- Docker image push and pull operations.
- Container deployment workflow.
- Application availability.

The visualization provides an interactive demonstration of the pipeline workflow and is intended as an architecture showcase, not a live Jenkins monitoring integration.

## Key Learning Outcomes

Through this project, I gained practical experience with:

- CI/CD pipeline implementation.
- Jenkins declarative pipelines.
- Pipeline as Code using Jenkinsfile.
- GitHub integration with Jenkins.
- Docker image creation and management.
- Docker Hub authentication and image publishing.
- Automated container deployment.
- Linux administration and service management.
- Container lifecycle management.

## Future Improvements

- Configure GitHub Webhooks for automatic pipeline triggering.
- Add automated application testing.
- Implement image versioning instead of relying only on the latest tag.
- Add deployment health checks.
- Integrate SonarQube for code quality analysis.
- Explore deployment on AWS EC2 and Kubernetes.

## Author

**Aryan Patil**

Computer Engineering | Aspiring DevOps Engineer

GitHub: https://github.com/patilaryan96

Project Repository: GitHub: https://github.com/patilaryan96/jenkins-docker-cicd-pipeline

---

*Built as a hands-on DevOps learning project to understand CI/CD automation, containerization, and application deployment.*
