# CI/CD Automated Deployment Pipeline

## Overview

A CI pipeline that automates Docker image building for a Python Flask application using GitHub Actions.

The project demonstrates containerization, workflow automation, and CI/CD fundamentals.

## Features

- Automated workflow triggered by GitHub push events.
- GitHub Actions workflow integration.
- Automated Docker image building.
- Python Flask application containerization.
- Linux-based GitHub Actions runner.
- Pull request workflow execution.

## Technologies Used

- Git and GitHub
- GitHub Actions
- Docker
- Python 3.11
- Flask
- psutil
- Linux (Ubuntu)

## CI Pipeline Workflow

1. Developer pushes code to the GitHub main branch.
2. GitHub Actions automatically triggers the workflow.
3. The workflow checks out the repository.
4. Docker builds the application image.
5. GitHub Actions reports whether the build succeeds or fails.

## Application Details

The Flask application displays basic server resource information:

- CPU utilization
- RAM utilization

The application runs on port 5000 inside the Docker container.

## CI Pipeline Status

- GitHub Actions workflow configured.
- Automatic execution on pushes to the main branch.
- Pull request trigger configured.
- Docker image build tested successfully.
- Three successful workflow runs completed.

## Current Project Status

**Completed:**
- Flask application development.
- Dockerfile configuration.
- GitHub Actions CI workflow.
- Successful Docker image builds.

**Pending:**
- AWS EC2 automated deployment.
- SSH-based deployment integration.
- Application health checks.
- Deployment verification.

## Future Improvements

- Implement automated deployment to AWS EC2.
- Add application health checks.
- Integrate deployment verification.
- Improve monitoring and logging.

## Related Project

[Cloud Monitoring & Infrastructure Management System](https://github.com/phundesanjana27-jpg/aws-server-monitor)

## Author

Sanjana Phunde
