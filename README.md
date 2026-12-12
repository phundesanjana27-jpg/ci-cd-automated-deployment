# CI/CD Automated Deployment Pipeline

## Overview
An automated deployment pipeline using GitHub Actions, Docker, AWS EC2, and Linux to deploy a Python Flask application.

## Features
- Automated deployment triggered by GitHub push events
- GitHub Actions workflow automation
- Docker image building
- AWS EC2 server deployment
- SSH-based remote server access
- Secure configuration using GitHub Secrets

## Technologies Used
- Git and GitHub
- GitHub Actions
- Docker
- AWS EC2
- Linux (Ubuntu)
- Python
- Flask

## Deployment Workflow
1. Developer pushes code to the GitHub main branch.
2. GitHub Actions triggers the deployment workflow.
3. The workflow connects to AWS EC2 using SSH.
4. Latest application code is pulled from GitHub.
5. Docker builds the application image.
6. The application is deployed on the EC2 server.

## AWS Configuration
The deployment workflow uses these GitHub Secrets:

- EC2_HOST – EC2 public IP address
- EC2_KEY – SSH private key

## Related Project
https://github.com/phundesanjana27-jpg/aws-server-monitor

## Author
Sanjana Phunde

## CI/CD Pipeline Status

- GitHub Actions workflow configured.
- Automatic execution on pushes to the main branch.
- Docker image build tested successfully.
- Two successful workflow runs completed.

## Current Deployment Status

Docker build pipeline: Successful.

AWS EC2 deployment: Pending.

## Future Improvements

- AWS EC2 automated deployment
- Application health checks
- Deployment verification

