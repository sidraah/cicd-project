# CI/CD Pipeline with GitHub Actions & Docker.

## Overview

This project demonstrates the implementation of a complete Continuous Integration and Continuous Deployment (CI/CD) pipeline using GitHub Actions, Docker, Docker Hub, and Minikube. The application is containerized using Docker, automatically tested and built through GitHub Actions, stored in Docker Hub, and deployed locally using Kubernetes through Minikube.

The project showcases how modern DevOps practices can automate software delivery and deployment processes without relying on cloud infrastructure.

---

## Objectives

* Build and containerize a web application using Docker.
* Automate testing and image creation using GitHub Actions.
* Store Docker images in Docker Hub.
* Deploy the application locally using Kubernetes and Minikube.
* Demonstrate a complete CI/CD workflow from source code to deployment.

---

## Project Architecture

Developer → GitHub Repository → GitHub Actions → Docker Hub → Minikube → Running Application

---

## Technologies Used

* Python Flask
* Git & GitHub
* GitHub Actions
* Docker
* Docker Compose
* Docker Hub
* Kubernetes
* Minikube
* Git Bash
* Visual Studio Code

---

## Project Structure

```text
cicd-project/
│
├── app.py
├── requirements.txt
├── test_app.py
├── Dockerfile
├── docker-compose.yml
├── deployment.yaml
├── service.yaml
│
└── .github/
    └── workflows/
        └── ci-cd.yml
```

---

## Workflow Description

### 1. Application Development

A simple Flask application was developed to demonstrate the deployment pipeline.

### 2. Containerization

The application was packaged into a Docker image using a Dockerfile, ensuring portability and consistency across environments.

### 3. Automated Testing

GitHub Actions automatically executes application tests whenever changes are pushed to the repository.

### 4. Docker Image Build

After successful testing, the CI/CD pipeline builds a Docker image of the application.

### 5. Docker Hub Integration

The generated Docker image is automatically published to Docker Hub for storage and distribution.

### 6. Kubernetes Deployment

The application is deployed to a local Kubernetes cluster managed by Minikube using Deployment and Service configurations.

---

## Features

* Automated CI/CD workflow
* Containerized application deployment
* Docker Hub image publishing
* Local Kubernetes deployment
* Scalable deployment configuration
* Reproducible development environment

---

## Screenshots include:

* Docker Hub Image Repository
  <img width="637" height="443" alt="Screenshot 2026-06-17 160232" src="https://github.com/user-attachments/assets/19daf4ef-6ed5-4db1-bb06-288eb93bb87a" />

* GitHub Actions Workflow Results
<img width="766" height="367" alt="Screenshot 2026-06-17 202420" src="https://github.com/user-attachments/assets/30daa4b8-b3ae-4ecf-afb7-5c8f509f06c7" />
 
* Kubernetes Deployment Configuration
  <img width="465" height="163" alt="Screenshot 2026-06-17 161953" src="https://github.com/user-attachments/assets/daf807ac-fba0-4a3b-9a99-856e8f397c7f" />

* Running Application
  <img width="829" height="199" alt="Screenshot 2026-06-17 162303" src="https://github.com/user-attachments/assets/cc924157-2aa5-4088-996d-7a6e3b62c873" />

* docker image link:https://hub.docker.com/repository/docker/sidraah/flask-cicd/general

---

## Learning Outcomes

Through this project, the following concepts were explored:

* Continuous Integration (CI)
* Continuous Deployment (CD)
* Containerization with Docker
* Workflow Automation with GitHub Actions
* Kubernetes Deployments and Services
* Local Cluster Management with Minikube

---

## Conclusion

This project successfully demonstrates a complete CI/CD pipeline using open-source tools and local infrastructure. By integrating GitHub Actions, Docker, Docker Hub, and Minikube, the application lifecycle from development to deployment becomes automated, efficient, and reliable. The project provides practical experience in DevOps methodologies and modern software deployment practices.
